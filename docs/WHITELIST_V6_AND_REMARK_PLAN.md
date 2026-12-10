# 改进计划：IPv6 非白名单静默 + 转发端口备注

状态：已按本计划实现并随 v2.2.0 发布（2026-12-10）。全套 CI（ShellCheck、Unit、netns、systemd、Docker/WireGuard、Jool 跨族内核、Debian 11/12/13 构建与规则检查）及两台 Debian 13 真实 VPS（含公网双栈 IPv6 与 Jool 跨族）实测均已通过。

审查后修订（2026-12-09）：
- `remark_get` 改为按 `"$键|"`（键加分隔符）匹配，避免目标端口 `80` 误匹配 `8080`、`80-90` 的孤儿备注；明确重复键处理（2.1、2.3）。
- 明确备注不得传给 `info` / `warn` / `error`（内部为 `echo -e`），包括经 `forward_conflict` → `fwd_validate` 的间接路径（2.2）。
- `fwd_append` 变为两次写入后，CLI `add-forward`、`remark-forward`、菜单 15 写入失败时恢复快照（2.3、2.4）。
- netns ping 拦截用例加入 `ping` 前置检查，且只认退出码 1，避免命令出错被误判为"已拦截"（3.2）。
- 小修：`REMARK_FILE` 推导简化为一行；回滚上下文需同时改数组与 `case` 白名单；增加拒绝 UTF-8 C1 控制字符；修正内核函数名描述。

第二轮复核修订（2026-12-09）：
- 校验与裁剪合并为 `remark_normalize`，固定顺序为“先查原始输入 → 只裁 ASCII 空格 → 按字节查长度”；禁止复用会删 `\r`、裁 `\t` / `\n` 的现有 `trim()`（2.2、2.3）。
- `remark_get` 读取时同样规范化，挡住手工写入的纯空格备注（2.3）。
- 导入：过滤后 0 条有效时删除备注文件而不是写空文件；备份中的重复键只保留第一条（2.3）。
- 定死 `forward_conflict` 带备注、`fwd_validate` 改用 `printf '%s'` 输出（2.2）；netns 清邻居表改为按网卡清两侧（3.2）。

本计划融合现有两份草案的优点，并补齐核查发现的 nftables 语法、测试隔离与导入导出边界问题。目标为两项改进：

1. 白名单启用时，非白名单 IPv6 地址像 IPv4 一样得不到任何响应。
2. 添加转发端口时支持填写备注，已添加的转发端口支持补充、修改与清除备注。

---

## 一、IPv6 非白名单静默

### 1.1 现状与根因

白名单启用时，`build_ruleset()` 生成的 `input` 链（`nft.sh` 第 1522–1531 行）：

```nft
ct state established,related accept
ct state invalid drop
iif "lo" accept
meta l4proto icmpv6 accept                  # 无条件放行任意来源的全部 ICMPv6
ip6 saddr fe80::/10 udp dport 546 accept
ip saddr @allowed_ips accept
ip6 saddr @allowed_ips_v6 accept
```

- **TCP / UDP（本机端口与转发端口）**：非白名单 IPv6 在 `input`（`policy drop`）、`forward`（`ct status dnat drop`）及跨族 `xguards`（`oifname "$link" counter drop`）中均已静默丢弃。
- **与 IPv4 的差异根因**：IPv4 没有全局 ICMP 放行规则，非白名单 `ping` 直接命中 `policy drop` 无响应；而 IPv6 第 4 行无条件放行了所有 ICMPv6（包括 `echo-request`），导致公网任意非白名单 IPv6 都能 `ping6` 收到回复，并能触达其他未请求的 ICMPv6 类型。

### 1.2 修改方案

仅将第 4 行 `meta l4proto icmpv6 accept` 替换为两条最小化本链路规则，**不改动其余规则顺序**：

```nft
ct state established,related accept
ct state invalid drop
iif "lo" accept
icmpv6 type { nd-router-solicit, nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert } ip6 hoplimit 255 accept
ip6 saddr fe80::/10 ip6 hoplimit 1 icmpv6 type mld-listener-query accept
ip6 saddr fe80::/10 udp dport 546 accept
ip saddr @allowed_ips accept
ip6 saddr @allowed_ips_v6 accept
```

**逐项依据（已核对 Linux 内核与 nftables 行为）**：

| 报文类型 | 处理策略 | 依据 |
|---|---|---|
| 邻居发现 RS / RA / NS / NA（133–136） | 放行，强制 `ip6 hoplimit 255` | IPv6 地址解析、SLAAC、DAD、NUD 的基础协议。RFC 4861 与 Linux 内核 `ndisc.c` 均要求 `hoplimit == 255`；经过任何 1 跳路由器的公网包都会递减至 `<= 254`，公网无法触发。不限源地址以兼容 DAD（源 `::`）与 NUD（全局源地址）。不放行 `nd-redirect`（137）。 |
| MLD 查询 `mld-listener-query`（130） | 放行，强制 `ip6 saddr fe80::/10` + `ip6 hoplimit 1` | 机房二层交换机开启 MLD Snooping 时，主机必须回应 MLD 查询以维持 Solicited-Node 组播表项，否则几分钟后邻居发现中断。核对 Linux `net/ipv6/mcast.c`：按 RFC 3810 §6.2，内核会直接丢弃源地址非 `IPV6_ADDR_LINKLOCAL`（包括 `::`）、`hop_limit != 1` 或缺少 Router Alert 选项的查询（5.13 之前的内核如 Debian 11 的 5.10 在 `igmp6_event_query()` 中检查，5.13 起移到 `__mld_query_work()`），故仅需放行 `fe80::/10` + `hoplimit 1`，无需多余的 `::` 规则。 |
| ICMPv6 错误报文（1–4：不可达 / PTB / 超时 / 参数错误） | 不单独全局放行，交由 `ct state established,related accept` | 本机出站连接及同族/跨族转发连接对应的 PTB、不可达、超时均会被 `nf_conntrack` 标为 `related`，与 IPv4 机制完全一致；同时避免无关联伪造 PTB/错误包绕过过滤。 |
| `echo-request`（128）、节点信息查询、其他未请求 ICMPv6 | 非白名单静默丢弃；白名单命中 `ip6 saddr @allowed_ips_v6 accept` | 实现非白名单 IPv6 静默无响应，白名单内仍可正常 `ping6`。 |
| 为什么保留原位置（在 `ct state invalid drop` 之后） | 保持原顺序，最小改动 | 核对 Linux `net/netfilter/nf_conntrack_proto_icmpv6.c` 的 `noct_valid_new`，合法的 RS/RA/NS/NA 和 MLD 均被标记为 `IP_CT_UNTRACKED` 而非 `INVALID`；而校验和损坏的异常 NDP/MLD 会被标为 `INVALID` 并提前拦截，保留原顺序反而更严谨。 |
| 为什么直接写 `icmpv6 type ...` 而不额外叠加 `meta l4proto icmpv6` | 避免 `inet` 表冗余协议声明 | 在 nftables 中，`icmpv6 type` 会自动注入隐式 `meta l4proto ipv6-icmp` 依赖，内核侧由 `nft_set_pktinfo_ipv6` 调用 `ipv6_find_hdr()` 定位传输层头，可穿透 Hop-by-Hop Router Alert 等扩展头（绝不是 `ip6 nexthdr`），且与 `nft list ruleset` 规范输出一致，兼容 Debian 11（nftables 0.9.8）至 Debian 13 / Ubuntu / Rocky。 |

白名单关闭（`whitelist off`）时 `input` 仍为 `policy accept` 且无拦截规则，行为不变。

### 1.3 需求一副作用评估

| 场景 | 影响评估 |
|---|---|
| 公网非白名单 IPv6 `ping6` / TCP / UDP / 转发端口 / `traceroute6` 末跳 | 全部静默丢弃、无响应，与 IPv4 行为一致（预期目标）。 |
| 依赖 `ping6` 的外部监控探活（云商监控、UptimeRobot、哪吒探针等） | 若探测 IP 不在白名单内，将显示 IPv6 超时离线；需把探测 IP 加入白名单（与 IPv4 现状一致，将在 README 常见问题中写明）。 |
| 上游网关邻居发现、SLAAC RA、DHCPv6、机房 MLD Snooping | 不受影响。 |
| 同二层网段（同 VLAN）邻居发来的 NS | 仍会回应 NA，等价于 IPv4 无法在三层禁止同二层网段的 ARP；任何跨路由器的公网 IP 均无法触发。 |
| 本机出站 IPv6（`apt`、`curl`、`ping6`、WireGuard）与跨族低 MTU（1280）PTB | 走 `established,related` 或 `forward` 链，不受影响。仅对极少数手工配置 `NOTRACK` 绕过 conntrack 的无状态协议会丢失非关联 PTB（与 IPv4 一致）。 |
| 升级生效与防失联 | 替换脚本后需执行 `apply`（或菜单 `8`）生效，并受 60 秒确认超时自动回滚保护。 |

---

## 二、转发端口备注功能

### 2.1 存储方案：独立的备注文件

采用独立的备注文件 `/etc/port_forward_nft.remarks`，**不修改 `/etc/port_forward_nft.conf` 的现有 3/4 字段格式**。

- **路径推导（确保测试环境零宿主污染）**：
  ```bash
  # 紧跟在 FORWARD_FILE 定义（nft.sh 第 23–26 行）之后
  REMARK_FILE="${NFT_SH_REMARK_FILE:-${FORWARD_FILE%.conf}.remarks}"
  ```
  - 生产默认：`/etc/port_forward_nft.conf` 去掉 `.conf` 后缀再加 `.remarks`，即 `/etc/port_forward_nft.remarks`，无需单独写死默认路径的分支。
  - 转发文件不以 `.conf` 结尾时（如测试里的 `$WORK/forward`）得到 `$WORK/forward.remarks`，同样在同目录。
  - 现有 6 个测试脚本仅覆盖 `NFT_SH_FORWARD_FILE` 而未设置 `NFT_SH_REMARK_FILE` 时，自动落入测试临时目录，绝不读写宿主机 `/etc/port_forward_nft.remarks`。
  - 仅在至少存在 1 条有效备注时创建文件；清空最后一条备注时删除文件，保持目录整洁。

- **文件格式**（每行 5 段 `|` 分隔，前 4 段为规范化后的完整转发键，第 5 段为备注）：
  ```text
  ipv4|10000-10010|203.0.113.10|20000-20010|香港节点 Web
  ipv6|8443|2001:db8::10|443|备用入口
  ```
  - 同入口族本地端口段不允许重叠，故前 4 段组成的键全局唯一。
  - 键包含目标 IP 和目标端口，防止旧版或手工删除 8080 后新建指向其他目标的 8080 时错误继承旧备注。
  - 文件被手工编辑出现重复键时：读取以**第一条合法行**为准；`remark_set` 重写文件时同键只保留新值一条，顺带去重。
  - 第 5 段（备注）中不会出现 `|`（校验拒绝），因此合法行恰好 5 段；备注部分含 `|` 或控制字符的行视为坏行，读取时跳过、重写时丢弃。

- **选择独立文件而非在 `/etc/port_forward_nft.conf` 新增第 5 字段的原因**：
  1. **零侵入核心链路**：不改动 `parse_forward_line()`、`list_forwards()`、13 处 `while read` 调用点、`build_ruleset()` 和 `translation_current()`，避免引入地址族解析或跨族检测回归风险。
  2. **降级与旧版导入完全安全**：退回 v2.1.0 / v2.0.0 或把新备份导入旧版脚本时，旧版直接忽略备注文件，**不会因为第 5 字段拒绝解析而丢转发**。
  3. **修改备注天然不触发 Jool 重建**：`/etc/port_forward_nft.conf` 字节不变，`translation_current()` 的 `cmp -s` 始终通过，不会误报状态不一致或重建 Jool 中断跨族连接。

### 2.2 备注校验与展示安全

- **处理顺序（固定，不可调换）**：① 对**原始输入**检查 `|` 与控制字符 → ② 只裁掉首尾 **ASCII 空格**（`0x20`）→ ③ 在 `LC_ALL=C` 下检查长度 ≤ 128 字节。裁剪后为空表示无备注。
  - **不能复用现有的 `trim()`**（`nft.sh` 第 74 行）：它会删掉字符串中**所有** `\r`，并裁掉首尾的 `\t`、`\n` 等 `[:space:]` 字符。若先调用它再检查，`foo\rbar` 会变成 `foobar`、`\tfoo` 和 `foo\n` 会变成 `foo`，本该拒绝的输入被悄悄放行（已在 bash 下实测）。
  - 菜单读取备注用 `IFS= read -r`，不让 `read` 预先吞掉首尾的空格和制表符，保证菜单与命令行对同一输入的判定一致。
- **允许**：中文 / UTF-8 文本、英文、数字、空格及常见符号（如 `#`、`-`、`_`、`(`、`)`、`/`、`:`、`@` 等）。
- **拒绝**：
  - `|`（字段分隔符）
  - 换行 `\n`、回车 `\r`、制表符 `\t` 及所有 ASCII 控制字符（`0x01–0x1f`、`0x7f`，包含 `\033` ANSI 转义符）
  - UTF-8 编码的 C1 控制字符 U+0080–U+009F（字节序列 `C2 80`–`C2 9F`）：部分终端把 U+009B 当作 CSI（等同 `ESC [`）解释，同样可构造转义序列。正常中文、全角符号与 emoji 都不落在此区间，不影响正常输入。
  - 字节长度超过 **128 字节**（按 `LC_ALL=C` 统计，约 42 个汉字，跨 locale 一致）；超长直接报错拒绝，不做截断以免截断半个多字节汉字。
- 控制字符检查同样在 `LC_ALL=C` 下按字节做 glob 匹配，不依赖当前 locale 对多字节字符的判断。具体实现见 2.3 `remark_normalize`。
- **不写入 nftables 内核 `comment`**：nft 规则维持 `comment "nft.sh <端口>"`，`print-rules` 输出与有无备注无关，避免触发内核 comment 128 字节限制、引号转义问题及改备注被迫重载防火墙。
- **防终端转义注入**：
  - 读取时在 `remark_get()` 中同样校验合法性（过滤手工写入的含控制字符坏行）；
  - 所有打印备注的位置（`show_forwards`、`fwd_confirm_and_apply`、`fwd_append`、`fwd_remove_index`、`forward_conflict`、修改备注回显）一律使用 `printf '%s'` 输出备注原文，禁止经由 `echo -e` 解释其中的字面量 `\n`、`\033`、`\c`。
  - **备注文本不得作为参数传给 `info` / `warn` / `error`**：这三个函数内部是 `echo -e "$*"`（`nft.sh` 第 69–71 行），会解释反斜杠转义。带颜色的固定前缀可以继续用它们或 `echo -e`，备注部分单独 `printf '%s\n'` 输出，例如：
    ```bash
    printf '%b' "${GREEN}已添加转发: 本地:${lspec} → ${tip}:${tspec}"
    [ -n "$remark" ] && printf '  # %s' "$remark"
    printf '%b\n' "${NC}"
    ```
  - **间接路径也要改（已定）**：`forward_conflict()` 的输出**带上已有转发的备注**（格式同列表：`本地 8080 → 1.2.3.4:80  # 备注`，无备注时不带 `#`），方便看出是和哪条冲突。它只有 `fwd_validate()` 一个调用方（第 2314 行），而后者现在是把结果拼进 `error "错误: 本地端口与已有转发重叠: $conflict"`（第 2315 行），这一处改为：
    ```bash
    printf '%b' "${RED}错误: 本地端口与已有转发重叠: "
    printf '%s' "$conflict"
    printf '%b\n' "${NC}"
    ```
    与 3.1 “端口冲突报错原样输出”的测试一致。实施后检查所有 `info` / `warn` / `error` / `echo -e` 调用，确认参数中不含 `$remark`、`$FWD_REMARK`、`$conflict` 或其他可能携带备注的变量。

### 2.3 核心函数与现有流程接入

**新增辅助函数**（位于“配置文件读取”小节）：
- `remark_normalize <原始文本>`：按 2.2 的顺序**规范化 + 校验**合为一个函数。成功返回 0，结果放在全局变量 `REMARK_VALUE`（空串表示无备注）；失败返回 1，原因放在 `REMARK_ERROR`。命令行、菜单 4 / 5 / 15、导入、`remark_get` 全部调用它，不再单独写校验或 trim。
  - 结果用全局变量返回而不是 `$(...)`：显示转发列表时每条都要调用，避免每条多开一个子 shell。
  - `REMARK_ERROR` 只放固定文案、不拼入备注原文，调用方可以安全地 `error "$REMARK_ERROR"`。
  - 参考实现（已在 bash 的 `C.UTF-8` 与 `en_US.UTF-8` 下实测：`foo\rbar`、`\tfoo`、`foo\n`、`|`、原始 `ESC`、U+009B 被拒；首尾空格被裁、纯空格得到空串；字面 `\033`、`\c`、emoji、U+00A0 放行；42 个汉字通过、43 个拒绝；函数返回后调用方的 locale 不受影响）：
    ```bash
    remark_normalize() {
        local LC_ALL=C s="$1"
        REMARK_VALUE="" REMARK_ERROR=""
        case "$s" in
            *'|'*) REMARK_ERROR="备注不能包含 |"; return 1 ;;
        esac
        if [[ $s == *[$'\x01'-$'\x1f'$'\x7f']* || $s == *$'\xc2'[$'\x80'-$'\x9f']* ]]; then
            REMARK_ERROR="备注不能包含换行、制表符或其他控制字符"; return 1
        fi
        s="${s#"${s%%[! ]*}"}"          # 只裁首尾 ASCII 空格
        s="${s%"${s##*[! ]}"}"
        if [ "${#s}" -gt 128 ]; then    # LC_ALL=C 下 ${#s} 是字节数
            REMARK_ERROR="备注过长（最多 128 字节，约 42 个汉字）"; return 1
        fi
        REMARK_VALUE="$s"
    }
    ```
- `remark_key <ls> <le> <tip> <ts> <te> <family>`：生成规范化键 `family|lspec|tip|tspec`。
- `remark_get <键> [文件]`：按 **`"$键|"`（键加分隔符）** 做纯字符串前缀匹配，剩余部分经 `remark_normalize` 规范化后，非空才输出；文件不存在或不可读时静默返回空（供非 root `print-plan` 使用）。
  - **不能只比较 `${line:0:${#k}} = "$k"`**：键的最后一段是目标端口，后面没有分隔符。当前规则的键为 `ipv4|80|1.2.3.4|80` 时，孤儿行 `ipv4|80|1.2.3.4|8080|旧备注` 或 `ipv4|80|1.2.3.4|80-90|旧备注` 都能通过这种前缀比较，旧备注会错误显示到当前规则上。把分隔符一起比较即可排除。
  - 推荐写法（无正则 / 通配符问题；已在 bash 下验证上述孤儿行、末尾多一个 `|` 的坏行、含原始 `ESC` 的坏行、纯空格行、首尾多敲空格、无结尾换行、重复键、IPv6 键均按预期处理）：
    ```bash
    remark_get() {
        local key="$1" file="${2:-$REMARK_FILE}" line
        [ -r "$file" ] || return 0
        while IFS= read -r line || [ -n "$line" ]; do
            [ "${line:0:${#key}+1}" = "$key|" ] || continue
            remark_normalize "${line:${#key}+1}" || continue   # 含 | 或控制字符的坏行
            [ -n "$REMARK_VALUE" ] || continue                 # 纯空格行
            printf '%s' "$REMARK_VALUE"
            return 0                                           # 重复键取第一条合法非空行
        done < "$file"
    }
    ```
  - 不要改用 `IFS='|' read -r f l t p remark extra` 拆段：bash 会吞掉行尾单个 `|`，`...|80|备注|` 这种坏行会被当成合法备注读出。
  - 读取时同样经过 `remark_normalize`：手工写入的纯空格行（如 `ipv4|80|1.2.3.4|80|   `）不会显示成一个空白的 `#`，手工编辑多敲的首尾空格也会被裁掉。
- `remark_set <键> <备注>`：设置或清除备注（空备注即删除该键）；若文件不存在且本次为清除操作则直接返回不建空文件；按与 `remark_get` 相同的 `"$键|"` 前缀规则删除该键的**全部**旧行（去重），非空时追加一条新行；写入时顺带清理已对应不到当前 `list_forwards` 任何条目的孤儿键、`remark_normalize` 不通过的坏行和纯空格行，其他键也只保留第一条合法非空行并写入规范化后的值（与 `remark_get` 的读取结果一致）；先写临时文件再 `cat` 回原文件（保留已有文件权限与 inode），若结果为空则 `rm -f "$REMARK_FILE"`。任一步写入失败返回非 0，由调用方恢复快照（见下文 `fwd_append` 与 CLI 部分）。

**接入现有流程**：

| 位置 | 改动说明 |
|---|---|
| 全局变量 & 上下文 | 新增 `REMARK_FILE`、`FWD_REMARK=""`；`fwd_validate()` 开头必须重置 `FWD_REMARK=""`，接收可选第 5 参数并校验。`REMARK_FILE` 加入回滚上下文**必须同时改两处**：`ROLLBACK_CONTEXT_KEYS` 数组（第 41–44 行）与 `load_rollback_context()` 的 `case` 白名单（第 1709 行），否则加载时会因未知键或键数量与数组不符直接失败、回滚守护无法读取上下文。说明：回滚恢复文件靠快照里记录的绝对路径（`cfg.N.path`），并不依赖这个变量；加入上下文是为了让回滚守护进程里的 `REMARK_FILE` 与发起操作时一致，属于一致性加固。 |
| `fwd_append()` | 先向 `$FORWARD_FILE` 追加转发行，再调用 `remark_set` 写入备注（无备注时也清除同键旧残留）；任一步失败返回非 0；成功提示按 2.2 安全打印备注。由于 `fwd_append` 变成两次写入，**所有调用方都必须在失败时 `restore_config_files "$SNAPSHOT_DIR"`**，否则会留下已写入但未生效的转发行：菜单路径 `fwd_confirm_and_apply()` 已有恢复（第 2406 行）；CLI 路径 `run_cli add-forward` 当前是 `fwd_append && apply_all_rules`（第 2958 行），`fwd_append` 失败时不恢复，需要补上（见 2.4 命令行）。`apply_all_rules` 自身失败时已在内部恢复，无需重复。 |
| `fwd_remove_index()` | 删除转发行前解析该行获取键及旧备注，删除后同步 `remark_set "$key" ""`，成功提示按 2.2 安全显示旧备注。此处清备注失败只 `warn`、不让删除失败：残留的孤儿行对不上任何转发，不会显示；日后重建同一条转发时 `fwd_append` 会先清掉同键残留。 |
| `clear_all_rules()` 选项 2、3 | 清空转发或清除全部时同步 `rm -f -- "$REMARK_FILE"`。 |
| `begin_action()` 快照 | 将 `"$REMARK_FILE"` **追加在文件列表末尾**（不改变 `cfg.1` 白名单、`cfg.3` 开关等既有快照编号）；添加失败、`apply` 失败或确认超时回滚时自动恢复备注文件。 |
| `export_config()` | `$REMARK_FILE` 存在时一并加入备份包。 |
| `import_config()` | ① 备份含 `REMARK_FILE`：逐行用 `remark_normalize` 规范化，仅保留能匹配导入后有效转发（若备份未含 `FORWARD_FILE` 则匹配当前转发）的非空条目；同键重复时**只保留第一条合法行**（与 `remark_get` 读取语义、白名单导入的 `awk '!seen[$0]++'` 去重一致），结果写入 `$tmpd/remark.valid`，并提示跳过的无效 / 重复备注数；② 备份含 `FORWARD_FILE` 但不含 `REMARK_FILE`（旧版备份或无备注备份）：生成一个空的 `$tmpd/remark.valid`，表示导入后应无备注；③ 备份仅含白名单等不含 `FORWARD_FILE` 与 `REMARK_FILE`：不生成 `remark.valid`，不动现有 `$REMARK_FILE`。<br>**落盘**：现有写入循环（第 2637–2651 行）对每个 `.valid` 统一 `cat > "$target"`，备注要单独处理——`remark.valid` 非空才 `cat` 写入，为空则 `rm -f -- "$REMARK_FILE"`，不留 0 字节空文件，保持“无备注不留文件”。这样 ① 过滤后 0 条有效和 ② 走同一条路径。`rm` 或 `cat` 失败时与其他文件一样 `restore_config_files "$SNAPSHOT_DIR"` 并取消导入；后续 `apply` 失败由快照恢复。 |
| `init_files()` | 不主动创建 `$REMARK_FILE`。 |

### 2.4 交互菜单、CLI 与展示

**展示样式**（`show_forwards()` 覆盖 `status`、菜单 6 / 9 / 15、`print-plan`）：
```text
[1] [TCP+UDP/nft] ipv4 本地:8080 → 1.2.3.4:80  # 香港节点 Web
[2] [TCP+UDP/Jool] ipv6 本地:11000 → 203.0.113.10:8080
```
（无备注时不显示 `# ...`。）

**交互菜单**：
- 菜单 `4. 添加单端口转发`、`5. 添加端口段转发`：输入本地端口后新增可选提示 `备注 (可选，直接回车跳过): `；确认页（`fwd_confirm_and_apply`）同时展示入站地址族与备注。
- 在 `【端口转发】` 分组末尾新增 **`15. 修改转发备注`**，保持 `0–14` 编号完全不变（不破坏老用户习惯及脚本/文档内“菜单 7/8/10/11/13/14”的引用），提示更新为 `选择 [0-15]: `，并将 `15` 加入 `main_menu` 的 `begin_action` 加锁分支：
  1. 展示当前全部转发（带序号及现有备注）；无转发时提示并返回。
  2. 输入序号（`0` 取消）。
  3. 展示所选规则及当前备注，提示输入新备注。
  4. 直接回车留空时：原无备注则提示“备注未修改”；原有备注则二次确认 `确认清除备注? [y/N]: `（防误按回车误删，且不占用保留字）。
  5. 校验通过后仅更新 `$REMARK_FILE`，**不调用 `apply_all_rules`**（零断流、不触发 60 秒确认）。
  6. `remark_set` 写入失败时 `restore_config_files "$SNAPSHOT_DIR"` 恢复原备注文件并报错返回。

**命令行**：
```bash
nft.sh add-forward [--listen-family ipv4|ipv6] [--remark <备注>] <本地端口> <目标IP> <目标端口>
nft.sh remark-forward [--listen-family ipv4|ipv6] <本地端口> <备注>
nft.sh remark-forward [--listen-family ipv4|ipv6] --clear <本地端口>
```
- `add-forward`：`--listen-family` 与 `--remark` 顺序任意，均可放在位置参数前或后，不带时与现有调用 100% 兼容；支持 `--` 结束选项解析。
  - 失败恢复：现在第 2958 行的 `fwd_append && apply_all_rules` 改为
    ```bash
    if fwd_append; then
        apply_all_rules; rc=$?          # apply 失败时内部已恢复快照
    else
        restore_config_files "$SNAPSHOT_DIR"; rc=1
    fi
    ```
    避免备注写入失败时，转发行已追加进 `$FORWARD_FILE` 却未应用、也未回退。
- `remark-forward`：
  - 支持 `--listen-family`、`--clear` 与 `--`；拒绝 `--clear` 与 `<备注>` 同时传入（返回退出码 2）；
  - 传入空字符串 `""` 等价于 `--clear`；
  - 复用 `fwd_index_by_local()`，并区分“端口未找到”与“双族同端口需指定 `--listen-family`”，避免重复矛盾报错；
  - 包裹在 `begin_action` / `end_action` 中（拿并发锁、遇待确认回滚时拒绝），只更新备注文件，不重载规则；`remark_set` 失败时 `restore_config_files "$SNAPSHOT_DIR"` 并返回 1。

### 2.5 需求二副作用评估

| 场景 | 影响评估 |
|---|---|
| 现有配置、旧版备份 | **无副作用**，`/etc/port_forward_nft.conf` 格式零改动。 |
| 降级回退到 v2.1.0 / v2.0.0 或新备份导入旧版 | **无副作用**：旧版忽略备注文件，所有转发规则照常生效；再次升级后未变动的规则备注自动恢复显示。 |
| 修改已有转发备注对线上流量的影响 | **无副作用**：不重载 nftables、不触发 Jool 重建、不触发 60 秒确认回滚，零断流。 |
| 存在待确认回滚任务时修改备注 | `begin_action` 按既有事务锁机制拒绝并提示稍后重试，与所有配置修改一致。 |
| 手工直接编辑 `/etc/port_forward_nft.conf` 修改目标 IP 或端口 | 原键失配，旧备注自动隐藏，并在下次写备注时清理（将在 README 说明）。 |
| 原生 `nft list table inet unified` 查看 | 仍只显示 `comment "nft.sh <端口>"`；完整备注在 `nft.sh status` 与菜单中查看。 |
| 外部自动化脚本 | 旧 CLI 参数 100% 兼容；仅对通过管道向交互菜单 `4`/`5` 灌入固定行输入的脚本多出一步可选备注回车。 |
| 新增持久化文件 | 仅在设置备注后创建 `/etc/port_forward_nft.remarks`，将在 README“会改动的文件”与“卸载”章节补全。 |

---

## 三、测试与验证计划

### 3.1 `tests/unit_test.sh`（纯 bash，本地 Windows Git Bash / Linux 可直接运行）
- **ICMPv6**：
  - 替换原第 295 行 `meta l4proto icmpv6 accept` 断言；
  - 断言存在 NDP 规则（`nd-router-solicit`、`nd-router-advert`、`nd-neighbor-solicit`、`nd-neighbor-advert` + `ip6 hoplimit 255`）与 MLD 查询规则（`mld-listener-query` + `fe80::/10` + `ip6 hoplimit 1`）；
  - 断言不存在无条件 `meta l4proto icmpv6 accept`、不存在 `echo-request` 放行、不存在 `ip6 nexthdr`；
  - 断言白名单关闭时 `input` 仍为 `policy accept`。
- **转发备注**：
  - `remark_normalize`：放行中文/空格/`#`/标点/emoji，拒绝 `|`、`\n`、`\r`、`\t`、原始 `\033`、C1 控制字符（如 U+009B，字节 `C2 9B`）、超过 128 字节（含多字节中文边界：42 个汉字通过、43 个拒绝）；空串合法；
  - 校验顺序：`foo\rbar`、`\tfoo`、`foo\n` 必须被**拒绝**，不能因先裁剪而放行；`'  香港 Web  '` 得到 `'香港 Web'`；纯空格得到空串；
  - 菜单与命令行一致：同一输入（如首尾带制表符）经菜单 4 / 15 与经 `--remark` / `remark-forward` 的判定结果相同；
  - `remark_get` 键边界：备注文件中只有 `ipv4|80|1.2.3.4|8080|x`、`ipv4|80|1.2.3.4|80-90|y` 时，键 `ipv4|80|1.2.3.4|80` 返回空；末尾多一个 `|` 的坏行被跳过；纯空格行返回空（不显示空白 `#`）；首尾多空格的手工行返回裁剪后的值；重复键返回第一条合法非空行；`remark_set` 后同键只剩一行；
  - 导入边界：备份含备注文件但过滤后 0 条有效时，导入后 `$REMARK_FILE` **不存在**（不是 0 字节文件）；备份备注文件含重复键时只导入第一条合法行；
  - 回滚上下文：`REMARK_FILE` 加入后，现有 `save_rollback_context` / `load_rollback_context` 往返测试仍通过，加载后 `REMARK_FILE` 与保存前一致；
  - `REMARK_FILE` 路径推导：仅覆盖 `NFT_SH_FORWARD_FILE` 时自动隔离到同目录 `.remarks`，不触碰 `/etc/port_forward_nft.remarks`；
  - 带备注添加后，`$FORWARD_FILE` 与 `build_ruleset` 输出同无备注添加逐字节一致；
  - 删除转发同步删备注；清空最后一条备注自动移除备注文件；同族同端口改目标后不继承旧备注；
  - 连续两次 `fwd_validate`（第一次有备注、第二次无备注）确认 `FWD_REMARK` 不残留；
  - CLI `add-forward --remark`（前置/后置选项、带空格中文）、`remark-forward`（增/改/空串清/`--clear`/双族冲突报错/`--clear` 与备注同时传入报错）；
  - 导出导入往返保留备注；含非法备注行的备份跳过坏行；导入含 `FORWARD_FILE` 且无备注的备份清除旧备注；导入仅含白名单的备份保留现有备注；
  - 添加转发后 `apply` 失败，快照恢复原备注文件（含原本不存在时删回）；
  - CLI `add-forward --remark` 时备注写入失败（把 `NFT_SH_REMARK_FILE` 指向父路径是普通文件的位置，如 `$WORK/notadir/remarks`，其中 `$WORK/notadir` 是文件；这样以 root 运行或在 Windows Git Bash 下也必然写失败，不依赖目录权限）：命令返回非 0，`$FORWARD_FILE` 与执行前逐字节一致；
  - 终端安全：包含字面 `\n`、`\033`、`\c` 的备注经 `show_forwards`、添加 / 删除成功提示、端口冲突报错原样输出不被解释（`\c` 不会截断后续输出）；手工写入原始 `0x1b` 控制字节的行在 `remark_get` 被过滤。

### 3.2 `tests/netns_test.sh`（真实内核隔离网络命名空间）
- **防止 ping 拦截用例误判通过**：
  - 前置命令检查（第 320 行 `for cmd in nft ip python3`）加入 `ping`，缺失时直接退出，而不是让拦截用例因命令不存在而"无回复"。
  - 先跑白名单 IPv6 `ping -6` 成功用例，确认本机 `ping` 支持 `-6 -I <源地址>` 且网络正常，再跑拦截用例。
  - 拦截用例只在 `ping` 退出码**恰好为 1**（发出了请求但没收到回复）时算通过；退出码 2 或其他（参数不支持、地址错误等）一律判失败。参考写法：
    ```bash
    ip netns exec "$CLI" ping -6 -c 2 -W 1 -I 2001:db8:1::3 2001:db8:1::1 >/dev/null 2>&1
    rc=$?
    if [ "$rc" -eq 1 ]; then pass "IPv6 非白名单 ping 无回复"; else fail "IPv6 非白名单 ping 应无回复（退出码 1），实际退出码 $rc"; fi
    ```
- 白名单启用时：白名单 IPv6（`2001:db8:1::2`）`ping -6` 成功，非白名单 IPv6（`2001:db8:1::3`）`ping -6` 无回复；
- 中继本机主动 `ping -6` 非白名单客户端成功（验证 `established,related`）；
- 两侧清空邻居表后，白名单 IPv6 TCP 仍可连通（验证 NDP 邻居发现重解析正常）。显式指定网卡，只清测试用的那条链路：
  ```bash
  ip -n "$CLI"   -6 neigh flush dev "$C_LINK"
  ip -n "$RELAY" -6 neigh flush dev "$R0_LINK"   # 中继连客户端的一侧，见 netns_test.sh 第 193 行
  ```
  中继一侧是关键：清空后中继重新解析客户端地址，必须靠 `input` 链放行客户端回来的 NA（`hoplimit 255`）才能连通，这正是新 NDP 规则要验证的。（`flush all` 本身也可用，iproute2 把 `all` 当作全零前缀解析；改写 `dev` 是为了范围更精确，不是兼容性问题。）
- 关闭白名单后 `2001:db8:1::3` 可 `ping -6` 通，重新启用后再次静默拦截；
- CLI `add-forward --remark` 与 `remark-forward` 后 `status` 正确展示/更新/清除备注。

### 3.3 `tests/kernel_netns_test.sh`（跨族 Jool 真实内核测试）
- 对跨族转发执行 `remark-forward` 设置/修改/清除备注后，`translation_current` 保持返回成功且不触发实例重建；
- 既有 MTU 1280 跨族 TCP/UDP 测试继续验证 ICMPv6 PTB 经 `established,related` 正常工作。

### 3.4 静态与跨发行版校验
- `bash tests/unit_test.sh`
- `shellcheck -S warning nft.sh tests/*.sh scripts/*.sh`
- `bash -n nft.sh` 及 LF 换行符检查（确保无 CRLF）
- CI 自动运行 `tests/netns_test.sh`、`tests/kernel_netns_test.sh` 与 `tests/debian_build_test.sh`（Debian 11/12/13 原生 `nft --check`）。

---

## 四、文档更新与实施顺序

### 文档更新（`README.md`）
- 功能与常见问题：补充白名单启用时非白名单 IPv6 静默不响应 `ping6`，以及外部 IPv6 探活需加白名单的说明。
- 命令行用法与菜单：补充 `--remark`、`remark-forward` 与菜单 `15`。
- “会改动的文件”表与卸载命令：补充 `/etc/port_forward_nft.remarks` 及手工修改转发目标导致备注失配说明。

### 实施步骤
1. 修改 `nft.sh` 的 ICMPv6 规则并更新 `tests/unit_test.sh` 对应断言。
2. 在 `nft.sh` 实现备注辅助函数、路径隔离、快照/上下文、增删清及导入导出接入。
3. 补齐菜单 `4` / `5` / `15`、CLI `add-forward --remark` / `remark-forward` 及安全展示。
4. 补齐 `tests/unit_test.sh`、`tests/netns_test.sh`、`tests/kernel_netns_test.sh` 与 `README.md`。
5. 运行单元测试、语法/LF 检查及 ShellCheck。

### 本次不包含
- 版本号递增（`2.1.0` → `2.2.0`）与发布包打包，待实测通过后统一处理。
