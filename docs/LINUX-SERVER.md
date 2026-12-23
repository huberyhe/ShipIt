# Linux Server 使用与验证

ShipIt 保留 Electron 宿主模式，并提供独立服务供桌面远程客户端及CLI/MCP连接；业务共用唯一 Runtime。暂不提供浏览器入口。首版是单操作者信任域，不提供多人 RBAC 或 shell 沙箱。

## 推荐交付：deb 安装包

Linux Server 使用独立的 shipit-server deb，与 Electron 桌面安装包分开。包内置 Node 运行时、生产依赖及远程 API，目标机不需要安装 Node/npm；系统依赖由 apt 处理。首版 amd64，包在当前 Linux x64 构建。

~~~sh
sudo apt install ./shipit-server-v1.4.1-build*-x64.deb
shipit-server help
# /srv/projects须事先存在且当前用户可读；替换为实际项目目录
# init 会一并：自签证书（SAN 含本机局域网 IPv4）+ 统一 HTTPS 入口（默认 4517）+ 自动生成访问密钥并加密保存
shipit-server init --allowed-root /srv/projects --bind lan
shipit-server check
systemctl --user daemon-reload
systemctl --user enable --now shipit-server.service
systemctl --user status shipit-server.service --no-pager
shipit-server export-connection
~~~

将导出的连接串导入桌面的「添加服务器」，或在 CLI 中通过 `shipit profile add dev` 保存后执行 `shipit --profile dev status`。如需查看启动日志，运行 `journalctl --user -u shipit-server.service -f`。

### 服务账户与数据目录

程序通过apt安装到系统，服务以当前用户运行，直接使用用户已有的项目、Git和SSH权限，无需专门给shipit账户授权。安装包不创建服务账户、不初始化配置、不启动用户实例。配置默认位于 $XDG_CONFIG_HOME/shipit，未设置时为 ~/.config/shipit；支持SHIPIT_HOME。以下示例使用默认目录；自定义时初始化、配置和用户服务必须使用同一个目录。Shell中的SHIPIT_HOME/XDG_CONFIG_HOME不会自动传给用户服务；用 systemctl --user edit shipit-server 添加 [Service] 下的 Environment=SHIPIT_HOME=/绝对路径，随后 daemon-reload 并重启。

### 升级、卸载与常驻

升级前执行 systemctl --user stop shipit-server，再 sudo apt install ./新版.deb，然后 systemctl --user daemon-reload 和 systemctl --user start shipit-server。卸载前执行 systemctl --user disable --now shipit-server；remove/purge保留用户配置。安装脚本不跨用户停止或重启实例。无systemd的WSL可直接 shipit-server serve 前台启动。注销后仍需常驻时，可由管理员执行 sudo loginctl enable-linger "$USER"；WSL实例退出后服务也会停止。

### 构建 deb

构建安装包：npm run package:server:deb。构建期需 Linux x64、dpkg-deb（dpkg）、objdump（binutils）、Node>=22、Node许可证及npm访问生产依赖；输出 release/shipit-server-v<版本>-build<构建号>-x64.deb，文件名与 exe 产物同一套片段（构建号取 BUILD_NUMBER，未设置时用本地时间戳 YYYYMMDDHHmm）。Node许可证必须随运行时打包；使用其他运行时时通过 SHIPIT_NODE_BINARY/SHIPIT_NODE_LICENSE 显式指定。本地构建不会自动安装、升级或启动系统服务。

## 命令帮助与输出

直接运行 `shipit-server`、`shipit-server -h` 或 `shipit-server --help` 查看命令列表。每条命令的帮助包含用途、参数和示例，查看帮助不会启动服务或改动配置。

~~~sh
shipit-server init --help
shipit-server help serve
shipit-server export-connection -h
shipit-server help secret set
shipit-server secret rotate --help
~~~

| 命令 | 用途 | 运行条件 |
| --- | --- | --- |
| `init --allowed-root PATH` | 初始化，允许根可重复，默认仅本机 4517 | 停服 |
| `check` | 只读检查配置、授权根和目标 | 随时 |
| `serve` | 前台启动，Ctrl+C 停止 | 同一数据目录只能运行一个实例 |
| `export-connection` | 直接打印连接串，不创建文件 | 服务就绪后 |
| `configure --from FILE` | 校验并导入完整配置，备份原文件 | 停服 |
| `secret rotate` / `secret set --from FILE` | 随机轮换或指定密钥 | 停服 |
| `token rotate` | 兼容旧脚本，旧模式只轮换自动化令牌 | 停服 |
| `migrate` | 手动合并旧入口 | 停服，常规升级无需执行 |

命令默认输出中文文本。脚本用 `--json` 获取 JSON，例如 `shipit-server check --json`。普通结果写入 stdout，错误和 `serve` 就绪信息写入 stderr。`export-connection --json` 仅返回脱敏摘要。要打印含凭据的兼容 JSON，请单独使用 `export-connection --format json`。

## 高级配置与路径授权

【高级】需要改目标/注册项目/白名单/证书/端口等全量配置时：停服后复制 init 生成的完整 deploy-config.json 为权限 0600 的输入文件，修改后用 `configure --from FILE` 导入（带严格校验与自动备份）。日常只改访问密钥用 `secret rotate` / `secret set`，不经过 configure。输入文件权限必须为 0600（POSIX 下检查 mode，其他用户不可读写），建议归当前用户所有，可用 cp -p 创建副本后编辑。导入前校验，原配置保存为 0600 备份；不要用命令参数传密码。

在完整配置中合并以下片段，保留 init 产生的 server 块，路径均替换为实际绝对路径，目录需预先存在；JSON不展开$HOME或~：

~~~json
{
  "deploymentTargets": [{
    "id": "staging-local", "name": "本地验证", "protocol": "local",
    "host": "/srv/releases", "port": 0, "username": "",
    "mappings": [{"id": "dist", "localPrefix": "dist/", "remotePath": "/app"}]
  }],
  "registeredProjects": [{"path": "/srv/projects/app", "name": "app"}],
  "serverPolicy": {
    "credentialRoots": ["/home/你的用户名/.ssh"],
    "scriptRoots": ["/srv/projects"],
    "localTargetRoots": ["/srv/releases"]
  }
}
~~~

`registeredProjects` 是项目发现列表：加载期只做词法与授权校验（绝对路径且位于 `allowedRoots` 内，不要求目录当前存在）。**目录缺失不会阻止 `serve` 启动**；`shipit-server check` 会提示失效条目（`--json` 输出 `invalidProjects`），`projects list` 自动过滤失效条目；它们仍列在 `/projects/recent`，可在界面「移除最近项目」或调用 `/projects/unregister` 清理（该接口不要求目录存在）。**越界条目**（不在当前 `allowedRoots` 内）会在加载期被拒绝，缩小白名单前需先移除该注册项。

localTargetRoots 默认空，表示禁止 local 发布。**私钥与上传前/后脚本都以“服务运行者家目录”为默认范围**：家目录下任意位置可直接选用（无需配置），`credentialRoots` / `scriptRoots` 只用于给家目录之外的目录额外授权；仍按 realpath 判定，家目录内指向外部的符号链接会被拆穿并拒绝。设置页里选密钥/选脚本的面板**直接在家目录下展开**（列出文件与目录，**包括 `.ssh` 这类隐藏项**）；只有“打开项目”才受 allowedRoots 白名单限制，且选目录时不列隐藏项（避免 `.git`/`.cache` 刷屏）。上传前后相对脚本按显式项目根读取，命令在部署目标执行。登录者可执行配置命令，路径白名单不是命令沙箱。

~~~sh
shipit-server configure --from "${SHIPIT_HOME:-${XDG_CONFIG_HOME:-$HOME/.config}/shipit}/input.json"
systemctl --user start shipit-server
# 不指定 --host 时按监听范围和网卡推导主机
shipit-server export-connection --host server.example
~~~

标准输出只含连接串，不再支持 `--output`。连接串包含明文密钥，请勿写入日志、工单或截图。自动化端点使用自签证书固定指纹，更换证书/token需重新配对。GET /status 需要鉴权，CLI/MCP 显式项目路径必填。离线配置写命令在运行中拒绝执行。

## CLI / MCP 接入

服务端deb只安装 shipit-server，客户端另用项目构建的 dist-cli 或 npm 包 @huberyhe/shipit-mcp；CLI执行环境需Node20+，这不影响服务端内置Node。以下示例在客户端运行；项目绝对路径始终属于服务器。

同机CLI使用相同用户读取默认目录中的发现文件，不要给server.json开放全局读权限：

~~~sh
/usr/lib/shipit-server/runtime/node /绝对路径/dist-cli/index.js status
~~~

运行中的独立服务执行 `shipit-server export-connection` 后，将打印的连接串安全传给客户端。桌面“添加服务器”、CLI 和 MCP 共用 `shipit://主机[:端口]?key=访问密钥&fp=证书指纹`。端口默认 4517，指纹为完整 SHA-256 的 43 字符 Base64URL。多网卡时用 `--host` 指定可达地址。需要旧版 JSON 时使用 `--format json`。

服务端配置在 `server.secret_enc` 保存密文，使用数据目录中的 `secret.key` 解密。运行时发现文件 `server.json`、终端打印的连接串与 CLI profile 均包含明文凭据，仅授权给使用者。桌面以会话和 CSRF 使用工作区 API，CLI/MCP 通过访问密钥调用自动化 API。持有密钥即可使用两类能力，按单操作者信任域分发。客户端可从文件或交互输入保存配置。

~~~sh
shipit profile add staging  # 按提示粘贴连接串
shipit profile list
npx @huberyhe/shipit-mcp --profile staging status
npx @huberyhe/shipit-mcp --profile staging projects list
npx @huberyhe/shipit-mcp --profile staging plan --project /srv/projects/app --target 目标名 --files dist/app.js
npx @huberyhe/shipit-mcp --profile staging deploy --project /srv/projects/app --target 目标名 --files dist/app.js --wait
npx @huberyhe/shipit-mcp --profile staging mcp
~~~

客户端设置SHIPIT_HOME时profile改从该目录/profiles读取。不要让普通客户端把SHIPIT_HOME指向无读取权限的服务数据目录。MCP宿主配置使用command=npx、args=["@huberyhe/shipit-mcp","--profile","staging","mcp"]，profile文件放在运行宿主账户的用户目录。详情见[CLI文档](CLI-README.md)。

standalone即使回环也强制allowedRoots；projects list来自registeredProjects而非桌面窗口。会话 Cookie 仅用于工作区接口。

## 统一入口与旧版本迁移

新部署只需开放 `server.port`。默认自动生成证书，使用已有证书时同时设置 `server.tlsCert` 和 `server.tlsKey` 的绝对路径。自签证书 SAN 覆盖 `localhost`、`127.0.0.1`、`::1` 与本机全部非回环 IPv4；复用磁盘旧证书前会校验密钥配对与 SAN 覆盖当前所需主机，不覆盖（旧证书不含局域网 IP 或本机局域网 IP 变化）会自动重签——**指纹随之变化，需重新导出并分发连接串**。停服后可执行 `shipit-server secret rotate`，或 `shipit-server secret set --from FILE`（文件权限 0600，至少 24 个可打印 ASCII 字符，不含空格）。重启后重新导出并更新所有客户端。`token rotate` 在统一模式也会轮换同一把密钥。

**升级前请预留客户端重新配对时间。** 旧版同时启用桌面 HTTPS 与自动化入口、两个 `bind` 相同且未使用 `proxyHttp` 时，首次 `serve`（包括 systemd 启动）自动迁移。服务持锁校验，先在配置旁创建 `.backup-<时间戳>` 备份，再原子替换配置。启动报错时尝试还原备份。备份含旧凭据，请妥善保管。

迁移保留 `server.bind`、`server.port`、项目、目标与授权目录，移除独立 `remoteApi`，使用 `server` 的证书配置或默认自签证书。**原桌面地址和旧凭据失效**。服务就绪后运行 `shipit-server export-connection`，更新桌面、CLI 和 MCP。以后重启不会重复迁移或更换密钥。

要暂缓迁移，首次启动时用 `shipit-server serve --no-migrate`，只影响本次启动，不能撤销已完成的迁移。旧桌面入口未启用、两个 `bind` 不同或启用 `proxyHttp` 时默认继续使用原配置，旧格式仅导出 JSON。核对防火墙、反向代理与授权范围后，可按以下步骤手动合并。

~~~sh
systemctl --user stop shipit-server
shipit-server migrate
shipit-server check
systemctl --user start shipit-server
shipit-server export-connection
~~~

## 发布与断线恢复

桌面预览后提交源路径、确认文件集合及目标签名，服务端重算；目标或集合改变会拒绝。接纳立即返回deploymentId，同一会话/Tab/requestId重复提交返回同一任务；查询和取消检查服务器会话归属，clientId不是凭据。

事件流发送进度与终态，重连补本Tab快照；刷新不重发部署。提交响应丢失时先刷新查询已接纳任务，不直接重新上传。会话过期需重登；服务重启清空内存队列/部署记录，已完成历史保留，未知结果需核实目标。实例最多保留500条远程接纳记录（排队、执行中与终态合计），达到上限拒绝新任务（`QUEUE_FULL`，HTTP 503，不静默淘汰旧记录）；终态记录保留10分钟后回收，此后同一会话/请求键的重放被明确拒绝（`REQUEST_EXPIRED`，HTTP 410），不会再次执行；若接纳记录已被回收但统一队列仍保留相同幂等键任务（`accepted: existing`），同样返回 `REQUEST_EXPIRED`（HTTP 410），不会新建永远停在 queued 的记录。过期墓碑上限 2000 条（FIFO 淘汰；已知风险：极早的 requestId 在队列幂等项（最多 50 条）也被淘汰后可能被视为新请求）。受控停服重启清理全部内存记录。

## 运维和验证

deb安装的systemd单元来自 deploy/linux/debian/shipit-server.service；deploy/linux/shipit.service 只供目录分发参考，不能用于deb。先以当前用户执行init/configure，再启动serve。服务直接访问主机文件系统，项目、私钥和local目标的访问取决于当前用户权限及应用授权配置，无需容器卷映射。当前暂不提供Docker部署。

SIGTERM默认30秒总预算，超时取消pending及活跃传输；systemd预算45秒。死owner锁可恢复，活锁不可抢占。Windows原生窗口/托盘及信号需Windows复验，真实FTP/SFTP目标须明确授权。

## 开发者目录分发与构建

需要 Node 22/24 和 git。先 npm ci，再 npm run package:server。在 dist-server/package 内 npm ci --omit=dev --ignore-scripts。分发目录包含入口、生产清单/锁；不包含浏览器页面。Windows/Linux 应各用对应平台依赖，不互相覆盖 node_modules。

以服务账户执行：

~~~sh
node /opt/shipit/index.js init --data-dir /var/lib/shipit --allowed-root /srv/projects --bind local --port 4517
node /opt/shipit/index.js check --data-dir /var/lib/shipit
node /opt/shipit/index.js serve --data-dir /var/lib/shipit
~~~

init 保留已有配置与 token。目录优先级是 --data-dir、SHIPIT_HOME、平台默认；--config 只覆盖配置文件。数据目录不能在 allowedRoots 内；多实例必须隔离数据、配置、凭据和可写目标。


该附录要求系统Node和手工安装依赖，目录为/opt/shipit与/var/lib/shipit；不能照抄替换deb的/usr/lib/shipit-server与$HOME/.config/shipit。

## 排障与验收边界

| 现象 | 检查 |
| --- | --- |
| service未启动 | 是否已init；查看journal --user、配置权限和项目目录对当前用户的可遍历权限 |
| active但CLI暂时不可用 | 等待ready；检查端口冲突及server.json，禁止用启动命令返回代替就绪判断 |
| Host 不匹配（403） | 统一入口只要求 Host 头存在，CSRF 边界靠 `Origin === https://<Host>` + `__Host-` SameSite=Strict Cookie + 客户端固定指纹；只有旧双端口（`remoteApi.externalOrigin`）才按该 origin 的主机名精确比对 Host。反向代理需保持 Host 与 Origin 一致；不支持 URL 子路径托管 |
| 桌面证书拒绝 / 指纹变化 | 检查服务器列表里保存的证书 SHA256 指纹（退出对应桌面后在服务器列表编辑），不要关闭指纹校验。自签证书 SAN 覆盖 `localhost`/`127.0.0.1`/`::1` 与本机全部非回环 IPv4：旧证书缺 SAN 或本机局域网 IP 变化会自动重签（指纹变化），客户端需重新取得连接串；旧双端口 TLS 拒启文案会给出期望主机、证书路径与重新签发步骤 |
| 注册项目失效 | `registeredProjects` 中目录缺失不会阻止启动：`shipit-server check` 列出失效条目（`--json` 的 `invalidProjects`），`projects list` 过滤，`/projects/recent` 仍列出并可用 `/projects/unregister` 或界面「移除最近项目」清理；越界条目在加载期拒绝，缩小白名单前先移除 |
| 登录返回 429 `RATE_LIMITED` | 鉴权失败限流（按来源 10 次/分 + 全局 60 次/分）或 Web 会话数达上限 100（判上限前先清过期会话）；按提示秒数等待后重试 |
| `PROXY_FAILED` | SFTP 代理不可用：后端进程读取 `ALL_PROXY` → `PROXY_SFTP` → `HTTPS_PROXY`（`NO_PROXY` 排除，回环直连）；独立 Server 在 systemd 用户单元用 `Environment=` 设置代理变量 |
| PROJECT_OUT_OF_SCOPE | standalone始终限域；同时检查privateKey/script/localTarget各自授权根和真实链接路径 |
| 锁占用 | 先确认是否活实例；死owner可恢复，空目录宽限30秒；不要删除活锁 |
| 版本/指纹失配 | 使用正确profile和自动化端点，核实服务版本和证书后重新安全分发连接串 |

真实 FTP/SFTP 目标需另行授权。

**安全边界**：持有 Web 访问密钥的人可以对**服务端可达的网络**发起连接尝试（`POST /api/test-connection/draft`、部署到任意已配置目标），也可以在 `allowedRoots` 内读取文件。密钥等同于该服务账号的操作权限，不要分发给不该有这份权限的人；需要隔离时用独立的 Linux 用户 + 受限 `allowedRoots` 部署多实例。

尚未覆盖：打包态（exe/deb）界面与高 DPI。

日常回归不必手工重跑上面那一轮：`npm run audit:remote`（`scripts/remote-ui-audit.mjs`）会自建临时项目 + 独立服务 + 自签证书，拉起远程客户端（`--remote`，从列表添加服务器）并检查连接即登录、服务器目录选择、只读状态栏、设置两分区（只读「远程管理」带遮罩说明）、队列诚实性与证书指纹错误文案；报告写 `.audit/remote-ui-report.md`，退出码 0/1/2。

如果 WSL 启用了 `wsl-capture-crash`，请在 Windows 原生终端运行 `npm run audit:ui` 和 `npm run audit:remote`。两套脚本都会在启动 Electron 前检查 WSL 崩溃捕获设置，避免 Linux Electron 的转储占满 Windows C 盘。

Server 提供远程 API、会话鉴权和 HTTP 事件流。当前桌面通过 `POST /api/stream` 订阅 NDJSON 事件，旧版桌面仍可使用 `GET /events` 的 SSE。远程桌面在会话仍在线时会独立重连事件流，收到超过 NDJSON 帧上限的响应后，当前窗口改用 SSE 恢复订阅。deb 不携带页面，旧双端口配置仍支持 `remoteApi`。桌面加载本机界面，不通过浏览器访问该端点。
