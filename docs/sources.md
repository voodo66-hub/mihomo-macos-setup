# 免费节点源清单

实测于 2026-11-23。节点源随时失效，用前先跑一次验证。

## 一、推荐源（按实用性排序）

### 1. freeclashnode —— 首选，每天更新

```
https://freeclashnode.com/uploads/YYYY/MM/YYYYMMDD.yaml
```

- 约 200 个节点：`vless` `ss` `trojan` `vmess`
- 地区偏向：香港、意大利、美国
- **每天一个文件，URL 里的日期要替换成当天**
- 实测今天 / 昨天 / 前天都可下载
- 质量相对整齐，高带宽节点多出自这里

### 2. sanfen —— 数量最大

```
https://ghfast.top/https://raw.githubusercontent.com/mahdibland/V2RayAggregator/master/sub/sub_merge_yaml.yml
```

- 约 4600 个节点：`ss` 1917 / `vmess` 1798 / `trojan` 741
- 地区：美国 1455、新加坡 211、英国 199
- **必须走 `ghfast.top` 镜像**，GitHub 直连超时
- TCP 存活率约 27%（4257 去重后 1166 可达）
- 基数大但质量参差，适合大量筛选

### 3. ripao —— 亚洲节点最密集

```
https://ghfast.top/https://raw.githubusercontent.com/ripaojiedian/freenode/main/clash
```

- 只有约 24 个节点，但地区精准：新加坡 6、日本 5、香港 4、台湾 3
- 要低延迟（视频会议、游戏）优先试这个

### 4. v2cross —— 稳定小源

```
https://ghfast.top/https://raw.githubusercontent.com/mahdibland/V2RayAggregator/master/Eternity.yml
```

- 约 200 个：`ss` 168 / `vmess` 21 / `trojan` 12
- 地区：美国 47、英国 47、意大利 11
- 质量比 sanfen 整齐

### 5. ermao —— 协议最全

```
https://ghfast.top/https://raw.githubusercontent.com/ermaozi/get_subscribe/main/subscribe/clash.yml
```

- 约 426 个：`vless` 121 / `http` 87 / `ss` 82 / `hysteria2` 66
- 唯一含 `hysteria2` 的源，抗封锁能力较强
- ⚠️ 其中 87 个 `http` 类型需要认证，实测带宽全部为 0，**用前要剔除**

## 二、不可用（别浪费时间）

| 源 | 状态 |
|---|---|
| `raw.githubusercontent.com` 直连 | 全部超时（DNS 污染） |
| `aiboboxx/v2rayfree` | 404 |
| `Pawdroid/Free-servers` | 403 |
| `Barabama/FreeNodes` | 404 |
| `oneclickvirt/poornode` | 404 |
| `mfuu/v2ray` | 404 |
| `vpei/free-node` | 404 |
| `Flik6/getNode` | 空文件 |

## 三、GitHub 镜像可用性

```
ghfast.top          641 KB/s   ← 推荐
gh-proxy.com         96 KB/s
ghproxy.net          13 KB/s   太慢
github 直连          超时
ghfile.geekit.top    不通
gitdl.cn             不通
ghproxy.cc           不通
```

## 四、测速踩过的两个坑

### 坑 1：测速源本身会骗人

用 `https://speed.cloudflare.com/__down?bytes=10000000` 测速时，该 URL 后来稳定只返回 **1 字节**的假响应，导致所有节点都被判成 0 带宽。

**可用的测速源：**

```
http://cachefly.cachefly.net/10mb.test     ← 实测稳定 14.69 Mbps
```

其他测过但不稳定的：

| 源 | 实测 |
|---|---|
| `speed.cloudflare.com/__down` | 只回 1 字节 |
| `proof.ovh.net/files/10Mb.dat` | 0.41 Mbps（源本身慢） |
| `speed.hetzner.de/10MB.bin` | 0 字节 |
| `ipv4.download.thinkbroadband.com/10MB.zip` | 0.43 Mbps（源本身慢） |

### 坑 2：mihomo 的 url-test 不测带宽

`url-test` 组即使配置了 10MB 的文件 URL，也**只测首字节延迟就返回**，不会下载完整文件。

证据：history 里记录的延迟是 400-700ms。如果真下载 10MB 只用 0.5 秒，那是 160 Mbps，免费节点做不到。

后果：会出现「延迟 497ms 被选中，实际带宽 0.04 Mbps」的情况，差距 136 倍。

**想按带宽选，只能自己写脚本测**（见 `scripts/`）。

## 五、免费节点的本质限制

同一节点连续测得：

```
第1次:  8.38 Mbps
第2次:  1.95 Mbps
第3次:  0.44 Mbps
```

**波动 20 倍**。这是免费节点按需分配带宽的结果，任何配置策略都无法消除。

实用建议：

- 网页浏览、文档查阅：够用
- YouTube 720p：勉强可用
- 大文件下载、4K 视频：不建议
- 需要稳定带宽：只能付费订阅
## 六、单源失效的教训（2026-12-07）

某天突然 Gmail 打不开，但其他站点正常。排查过程与结论：

### 现象

```
mail.google.com       301   ← 能通
accounts.google.com   000   ← 登录必需，超时
```

Gmail 页面加载和登录是两条不同链路。`mail.google.com` 能开不代表能登录，
登录必须过 `accounts.google.com`。

### 根因

节点池全部来自单一源（yoyapai），该源全线失效：

```
内核日志:
[TCP] dial 🚀 节点选择 (match GeoSite/google) --> www.google.com:443
      error: 202.50.253.72:19999 connect error:
      dial tcp 202.50.253.72:19999: i/o timeout
```

15 个节点中 14 个直接 i/o timeout，唯一还有响应的切换后也立刻失效。

**不是配置问题，是节点源整体挂了。**

### 修复

换用 5 个源合并，节点数 15 → 215，并且把「Gmail 双域名都能通」的节点
排在最前面，让 select 组默认优先选到。

### 学到的三件事

**1. 单源必然有全线失效的风险**

至少配 3 个源。任一源挂掉不影响整体。

**2. 验证要测完整链路，不是单点**

Gmail 必须同时验证：

```
mail.google.com      页面加载
accounts.google.com  登录鉴权
apis.google.com      接口调用
ssl.gstatic.com      静态资源（用真实资源路径，根路径 404 是正常的）
```

**3. 判定条件要符合真实语义**

排查时踩过的误判：

| 误判 | 真相 |
|---|---|
| `301`/`302` 当失败 | 重定向是正常的，应接受 2xx/3xx |
| `generate_204` 返回 204 当失败 | 204 才是正常响应 |
| `ssl.gstatic.com` 根路径 404 当故障 | 根路径本来就没内容，要用真实资源路径 |
| `accounts.google.com` 只回 365 字节当劫持 | 实际是 `Moved Temporarily` 登录跳转页，看内容里有没有 `ServiceLogin` |

### 快速排查顺序

```
1. proxy-check     节点还活着吗
2. 看内核日志      有没有 i/o timeout
3. 测完整链路      别只测一个域名
4. 换源            存活太少就从本文件挑新源
5. proxy-fast      有新节点后按带宽挑最快的
```

## 五、2026-12-22 实测替换源（当前生效）

11-23 的源到 12-22 已衰减到 0/215 可用。实测替换后的新源：

### 1. nodesradar —— 每天实测，可用率最高

```
https://leidahub.top/clash.yaml
```

- 约 500 个节点：`vmess` `ss` `vless`
- 每 6 小时实测一次（北京时间 6:17/12:17/18:17/0:17），按通过率排序
- 12-22 实测：合并后 20/377 可用，质量明显好于旧源

### 2. free-proxy-airport —— GitHub Actions 自愈

```
https://sunmiao4458.github.io/free-proxy-airport/clash.yaml
```

- 约 67 个节点：`ss` `vless` `vmess` `trojan` `hysteria`
- Actions 每 30 分钟聚合 + 真实测速 + 健康评分分组
- 与 nodesradar 合并去重后 376 个

### 一键刷新

```bash
./scripts/refresh-nodes           # 拉源 → 合并去重 → 验证 → 备份 → 替换 → 重启
./scripts/refresh-nodes --check  # 只看当前存活率
./scripts/refresh-nodes --dry-run # 只生成新配置不动现有的
```

脚本保留现有 rules / geodata / proxy-groups 结构，只换节点池；替换前 `mihomo -t` 验证、备份旧配置。

## 六、2026-12-29 源质量实测与最终组合

全量 TCP 实测（80 并发 / 3s 超时）+ GitHub API 活跃度核对，结论：

| 源 | 节点 | TCP 存活 | 更新 | 定位 |
|---|---|---|---|---|
| leidahub.top（旧主源） | 500 | **0/500** | 6h | 降为补充，78% 是 ss |
| MetaFetch | 232 | 69/227 (30.4%) | **每小时整点**（Workers） | 主力 |
| lemonnova | 83 | — | 每天多轮复核 | **唯一硬带宽门槛**（三轮中位数 ≥0.5MB/s、亚洲高速 ≥2MB/s），节点名标 MB/s |
| free-proxy-airport | 61 | 26/61 (42.6%) | ~8-12h | 主力小池 |

**实测收益**：旧池 4/515 可用 → 新组合 64/320（20%）；
proxy-stable 选出「爱沙尼亚 3-6MB/s」两次测速 16.49/23.34 Mbps，
Google 200 (1.35s)、YouTube 200 (1.68s)。

**关键约束**：
- `raw.githubusercontent.com` 本机 DNS 污染为 0.0.0.0，只能用 CDN /
  GitHub Pages（jsDelivr / lemonnova.github.io / sunmiao4458.github.io）
- Au1rxx 虽验证最严（双轮 HTTP 转发），但 12-28 后停更且实测 1% TCP，弃用
- 免费节点国内可达性结构性稀缺：LeilaoMi 用 86 源 76784 节点最终只有 9 条
  国内可达；收益来自「预筛小池 + 高频 url-test」而非堆数量
