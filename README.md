# arpu · 北京移动资费 / ARPU 查询

静态前端（GitHub Pages）+ 自建后端（云服务器上的 Python 代理，经 Cloudflare 隧道提供 HTTPS）。

## 架构

```
浏览器  https://rdtscx.github.io/arpu/
   │  POST /  {"phone":"13xxxxxxxxx"}        （页面先读同源 current.json 拿地址）
   ▼
Cloudflare 隧道  https://<随机>.trycloudflare.com     ← cloudflared 在服务器上常驻
   │
   ▼
VPS 103.236.93.69（NAT 只映射 49014→22，公网 80/443 不可用，所以走隧道）
   │  proxy.py 监听 127.0.0.1:8787：白名单 CORS + 每 IP 60 次/分钟限流 + 成功结果缓存 30 分钟（过期先回旧值后台刷新）
   ▼
ysmapp.bj.10086.cn   （ACAO 固定为自己的域名、OPTIONS 403，浏览器不能直连）
```

代理存在的唯一原因：上游 `Access-Control-Allow-Origin` 是 `https://ysmapp.bj.10086.cn`，
且 `OPTIONS` 返回 403。

## 两条线路

| 线路 | 走法 | 依赖 |
|---|---|---|
| 主线路 | 页面 → `current.json` 取隧道地址 → cloudflare quick tunnel → VPS `proxy.py` → 上游 | 隧道 + VPS 都活着 |
| 备用线路 | 页面 → `https://arpu.151365.cc/api/query?url=<上游完整URL>` | 备用站在线（自有独立实现，非本站代理） |

- 备用站返回的就是上游原始 JSON，且响应头带 `access-control-allow-origin: *`，
  所以本站可以直接跨域调用，解析逻辑与主线路完全共用（同一个 `parseNative`）。
- 页面「线路」三个胶囊：
  - **自动**（默认）：先主线路，失败自动切备用；两条都失败才落到粘贴解析
  - **主线路**：只走主线路，失败直接报错（排查用）
  - **备用线路**：只走备用线路
- 选择存在 `localStorage.arpu_line_mode`；胶囊上的圆点是实时探测结果
  （主线路打 `?ping=1`，备用线路打空参数接口，返回 400 即在线，不消耗上游）。
- 结果区下方标注本次数据来自哪条线路；「接口原始数据」浮窗显示真实返回 JSON 并可复制。

## 后端部署（在 VPS 上，一次性）

| 组件 | 路径 | 说明 |
|---|---|---|
| 代理服务 | `/opt/arpu/proxy.py` + `arpu-proxy.service` | Python 标准库实现，只监听 127.0.0.1:8787；HTTP/1.1 长连接 |
| 隧道 | `arpu-tunnel.service`（cloudflared） | `cloudflared tunnel --url http://127.0.0.1:8787`，日志在 `/opt/arpu/tunnel.log` |
| 地址同步 | `/opt/arpu/publish.sh` + `arpu-publish.timer` | 开机 15s 后开始，每 20s 一轮；地址变了且 `?ping=1` 通才更新仓库 `current.json` 并 push（deploy key `arpu-publisher`） |
| 看门狗 | `/opt/arpu/watchdog.sh` + `arpu-watchdog.timer` | 开机 60s 后开始，每 2 分钟查一次：代理 ping 不通 → 重启代理；隧道地址访问不通 → 重启隧道 |

四个单元均 `systemctl enable`，**开机自动运行**；`arpu-tunnel` 设了 `StartLimitIntervalSec=0`，
不会因为反复重试被 systemd 熔断。

前端不写死隧道地址：`current.json`（同源优先，再回退 GitHub API 读仓库里的同一文件）取地址，
取不到或查询失败就交给备用线路 `arpu.151365.cc`，两条线路都失败才降级到「粘贴接口返回内容解析」。

### 重启后会发生什么（2026-11-20 实测）

```
18:27:23  reboot
18:28:25  cloudflared 重新连接拿到新地址，publish 已把它写进 current.json
18:29:xx  GitHub Pages 重新部署完成
          → 页面无需任何人工操作，直接可查（旧地址的白名单也仍可用）
```

quick tunnel 的域名重启后会变，所以不要把它当成固定域名写死在使用方；
要做完全固定的域名，需要域名接入 Cloudflare 后改用 named tunnel（或在能占用 80/443 的主机上直接签证书）。

## 查询流程

1. 页面加载后空闲时预取 `current.json` 并 ping 一次隧道，预热 TLS/HTTP2 连接；
   输满 11 位时直接复用。配置超过 700ms 未返回则先用上次成功的地址开跑，不把配置往返算进等待
2. `POST {phone}` 到代理；旧代理不支持 POST 时退回 `GET ?phone=`
3. 拿到数据后渲染账单；30 分钟内的同号码命中浏览器本地缓存（后端缓存 10 分钟，回源慢时靠本地缓存兑底）
4. 结果区只显示解析后的账单，原始响应（含失败原因）只在左下角「接口原始数据」浮窗

## 查询耗时构成（2026-11-21 实测）

| 环节 | 改前 | 改后 |
|---|---|---|
| 读取 `current.json`（GitHub Pages） | 0.3~2.5s | 加载即预取，查询不再等 |
| Cloudflare quick tunnel 建连（TLS/HTTP2） | 每次查询重建 1~5s | 代理改 `HTTP/1.1` keep-alive + 页面 `preconnect`，复用连接 |
| 代理命中缓存 | 0.9~3.5s | 0.4~0.7s |
| 代理未命中、回源 10086 | 2.9~13s，偶发 502 | 0.5~1.1s（服务器侧直连实测） |

页面端实测：同一号码首次查询 5.3s → 2.1~2.4s，重复查询 0.1s（本地缓存 30 分钟）。

关键修正：`proxy.py` 原先用 `BaseHTTPRequestHandler` 默认的 **HTTP/1.0**，响应不带 keep-alive，
每个请求都关连接——浏览器每次查询都要重新做一次 TLS 握手（实测 1.5~5s），这是「查询慢」的主因。
现改为 `protocol_version = 'HTTP/1.1'` + 显式 `Content-Length`。

上游偶尔返回 `errorCode:"error"`、`errorMsg:"查询用户信息失败"` 但 `entity` 里数据完整，
前端按 `entity` 解析，不看 `errorCode`。

## 排错

| 现象 | 处理 |
|---|---|
| 查询失败，浮窗里是「请求超时 / Failed to fetch」 | `curl -s https://<隧道地址>/?ping=1` 看隧道和代理是否在线；`systemctl status arpu-proxy arpu-tunnel` |
| 隧道地址变了但页面还在用旧地址 | `systemctl status arpu-publish.timer`；手动 `systemctl start arpu-publish.service` |
| 浏览器报 CORS | 代理只放行 `https://rdtscx.github.io`；换了站点域名要改 `proxy.py` 的 `ALLOWED_ORIGINS` |
| 显示「无记录」 | 上游返回的 `entity` 里没有 `arpu_1..6`，表示该号码确实没有可查档位 |
| 请求过于频繁 | 代理每 IP 每分钟 60 次 |
| 主线路不通（隧道挂了 / VPS 重启中） | 页面自动走备用线路，无需操作；线路胶囊上的主线路圆点会变红 |
| 备用线路也不通 | `curl -s 'https://arpu.151365.cc/api/query?url='` 应返回 400 `缺少 url 参数`，返回 5xx/超时说明备用站异常 |

## 备注

- 手机号只在代理内存里做缓存键（SHA-256），不写日志；前端缓存键是号码哈希。
- 2026-11-20 已移除此前的所有中转方案（PHP 代理 `_proxy.php`、Cloudflare Worker、
  `test.cors.workers.dev`、Jina）以及自动检测（状态灯 / 每分钟 ping / 整点轮询），
  只保留这台服务器。
