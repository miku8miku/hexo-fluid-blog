---
title: 本地纯算x5sec学习
date: 2026-12-14 11:24:00
index_img: https://r2.miku2024.top/r2/2026/12/04cd7bbcac69d62749f8edcf7276b1f9.webp
categories:
  - 逆向分析
  - Python 开发
tags:
  - 逆向
  - Python
  - 字节码
  - 加密分析
  - 学习记录
math: false
mermaid: false
password: wkb2123489
message: 加密文章，请输入密码后回车阅读
---
# ele x5sec 滑块风控

> 版本：2026-12-14　｜　适用：waimai-guide.ele.me 的 mtop 接口（幸运星 / 果园 / 任务体系）
> 所有内容来自本机实测（青龙容器 qinglong + 本地 xsign + 1688-punish-slider-v1 purecalc），不含推测的部分都已标注「未验证」。

---

## 目录

1. x5sec 是什么，为什么会撞上它
2. 触发与恢复的完整时序
3. punish 页与 window._config_ 逐字段解析
4. bx-pp 的生成（wasm 纯算，已闭环）
5. Fireye n 的生成（四段环境 + 模板）
6. slidedata / p / slide 请求的组装
7. 状态码语义与验收口径
8. 我们实测过的失败矩阵（含根因分析）
9. 从零复刻的操作步骤
10. 为什么本地纯算只偶尔成功 —— 已知的四个缺口
11. 工程落地：写进 lucky.py 的现成实现
12. 附：环境搭建与常用命令
13. 附：术语表

---

## 1. x5sec 是什么，为什么会撞上它

### 1.1 一句话定义

**x5sec 是阿里 baxia（霸下）风控体系在判定「这个请求可疑」后，逼你去过一道滑块验证，通过后以 `Set-Cookie: x5sec=<250字节>` 下发的通行证。** 它是**会话级 + 账号级 + 设备级**的三重绑定，不是一次性的请求签名。

### 1.2 触发时的现象

任何 mtop 接口（如 `mtop.ele.biz.growth.task.core.querytask`）的响应会变成：

```json
{
  "ret": ["FAIL_SYS_USER_VALIDATE", "RGV587_ERROR::SM::哎哟喂,被挤爆啦,请稍后重试"],
  "data": {
    "url": "https://waimai-guide.ele.me:443//h5/mtop.ele.biz.growth.task.core.querytask/1.0/5.0/_____tmd_____/punish?x5secdata=xgc75..."
  }
}
```

- `FAIL_SYS_USER_VALIDATE` = 「先去人机验证」
- `RGV587_ERROR` = 风控模块编号
- `data.url` = 本次挑战的 punish 页地址（**一次性的，重复 GET 会失效**）

### 1.3 关键特征（实测确认）

| 特征 | 结论 | 依据 |
|---|---|---|
| 绑定范围 | 会话级，换 CK 即失效 | 同一 x5sec 拿去另一个账号 → 立刻再拦 |
| 有效期 | 约数小时（我们按 6 小时缓存） | `lucky_x5sec.json` 里 9.3 小时前的缓存已失效 |
| 与 Cookie 的关系 | 追加到 Cookie 里即可，不需要替换 | `cookie + "; x5sec=" + val` 实测生效 |
| 与账号健康的关系 | 健康账号根本不触发 | 同一批账号里有的从不被拦 |
| 与 IP 的关系 | **疑似同一出口 IP 有过密窗口限制** | 见第 8 章与 1688 仓库 MIHOMO_IP_SWITCH_VALIDATION.md |

---

## 2. 触发与恢复的完整时序

```
① 业务请求（如 querytask）
   ↓ 响应 FAIL_SYS_USER_VALIDATE + data.url（punish 链接）
② GET punish 页
   ↓ 返回 ~85KB HTML，内含 window._config_（注意：是 JS 对象字面量，不是 JSON）
③ 解析 _config_：拿到 pp / SECDATA / NCAPPKEY / NCTOKENSTR / HOST / PATH / nonce
   ↓
④ 用 program-0.0.4.wasm 签 pp → bx-pp（424 字符 hex）
   ↓
⑤ 用四段环境模版生成 Fireye n（约 1600 字符）
   ↓
⑥ 组装 slidedata = {a,t,n,p,scene,asyn,lang,v}
   ↓
⑦ GET {HOST}{PATH}/_____tmd_____/slide?slidedata=...&x5secdata=...&ts=...&fireyeVersion=...&pageVersion=...&v=...
   ↓ 响应 code=0 + Set-Cookie: bx-x5sec → 解出 x5sec
⑧ 把 x5sec 追加进 Cookie，重发 ① 的请求 → SUCCESS
```

**陷阱提醒**：punish URL 里常带 `:443//h5/` 这种双斜杠，要 `replace(":443/", "/")` 后再请求，否则可能拿到 302 到别处。

---

## 3. punish 页与 window._config_ 逐字段解析

### 3.1 提取方法（关键难点）

`_config_` **不是合法 JSON**，直接 `json.loads` 必炸，原因：

1. 值是 JS 对象字面量：`{renderTo:"#nocaptcha", NCTOKENSTR:"...", ...}`，键没有引号
2. 里面含 `window.location.host` / `window.location.path` 这种运行时表达式
3. 字符串内可能有裸换行

**可用做法（我们实测的）**：先定位 `window._config_ = `，然后用 `json.JSONDecoder().raw_decode()` 尝试；如果失败，做花括号配对提取 → 把 `window.location.*` 替换成空串 → 字符串内的控制字符换成空格 → 去掉尾逗号 → 再 `json.loads`。

### 3.2 实测字段全表（饿了么 querytask 的 pun 页）

```python
CONFIG_KEYS = ['renderTo','NCTOKENSTR','action','HOST','PATH','FORMACTIOIN','BXSTEP',
               'SECDATA','NCAPPKEY','isUpgrade','customImage','logo','logoLink',
               'copyright','noCaptchaCallback','language','languageConfig','url',
               'languageConfigJson','noCaptchaLanguage','js','css','crossSite',
               'qrcode','pp','captchaConfigInfo','downGradeHttp','nonce','waitFR']
```

| 字段 | 实测值 | 说明 |
|---|---|---|
| `action` | `"captcha"` | **必须是 captcha 才能解**；`denyfromx5` 是空壳（3KB，`#nocaptcha`）解不了 |
| `HOST` | `waimai-guide.ele.me:443` | 去掉 `:443` 拼 https |
| `PATH` | `/h5/mtop.ele.biz.growth.task.core.querytask/1.0/5.0` | slide 请求的路径前缀 |
| `NCTOKENSTR` | 32 字符 hex，如 `b50d1cd4f9eaf5b3a711e303bfea0abe` | **本次挑战的随机密钥**，pp 签名和 n 生成都要用 |
| `NCAPPKEY` | `X82Y__66864af363c29224f89cb4cada80c720` | 前缀 `X82Y__` 是 baxia 通用标识 |
| `SECDATA` | 217 字符 | slide query 必须原样带 |
| `nonce` | `0e473074f301b974` | 即 `p` 里的 `ncSessionID` |
| `pp` | 8 个键，见下 | 签名输入 |
| `js` | 指向 `o2o-fe/res/1.2.58/baxia/20210525/ele.js` | 这是**入口桩**，真正 SDK 是 wasm+nc.js |
| `BXSTEP` | `100` | 滑块步数 |

### 3.3 pp 的结构（与 1688 完全同构）

```json
{"enc": "<96 字符 hex>", "f": "md5", "i": 0, "k": "qweasdzxcg",
 "l": 0, "mt": 3000, "q": "a", "t": "1797217535837"}
```

**和 1688 的 pp 的 7 个键完全相同**（`enc/f/i/k/l/mt/q/t`，`k` 都是 `qweasdzxcg`）—— 这是证明「同一套阿里 baxia 体系」最硬的证据，也是为什么能直接借 1688 的 wasm 来签。

---

## 4. bx-pp 的生成（wasm 纯算，已闭环）

### 4.1 原理

`bx-pp` 是放进请求头的签名串，**纯 hex 编码**，解码后形如：

```
xb:<32 hex 密钥>:0|0|a|<毫秒时间戳>|md5|qweasdzxcg|1|1||<12字符随机>|0:<同上>:0:<96字符 enc>:0
```

实测样本（饿了么）：

```
xb:5e44533d6d1e21a0aebac4fd18d5b496:0|0|a|1797217535837|md5|qweasdzxcg|1|1||OYNZfaJKIlAgfThj|0:OYNZfaJKIlAgfThj:0:b304c90f...:0
```

### 4.2 本地算法

用 `program-0.0.4.wasm`（21040 字节，sha256 前缀 `0f9ce15381dd3674`）里的导出函数 `j`：

```python
exports["j"](store, l, i, q, t, f, k, enc, extra_a, extra_i, extra_r, mt)
# extra 默认 ("1", "1", "")  —— 实测 0/1/2/3 均为 424 长度
```

- 耗时约 **2 ms**，不需要 Node/浏览器/jsdom
- 结果 424 字符（**无 et 尾段**）；若追加尾段会变成 572 字符（可选，服务端接受不带尾段的）

### 4.3 调用方式

```python
from purecalc.pp_sign import sign_pp
r = sign_pp(cfg["pp"], appkey=cfg["NCAPPKEY"], token=cfg["NCTOKENSTR"])
print(r.value)          # 424 字符 hex
print(r.source)         # "wasm:program-0.0.4.wasm"
print(r.elapsed_ms)     # ~2.0
```

---

## 5. Fireye n 的生成（四段环境 + 模板）

### 5.1 结构

`n` 就是 `slidedata.n`，约 1600 字符，以 `234!` 开头。它是**四段环境明文**经「块变换 + 算术编码 + checksum」打包后的产物：

```
12B header + 4 × (varint body_len + 2B checksum + payload)

source0 = B1 事件段（浏览器事件的采样记录）
source1 = 运行向量（动态字节）
source2 = 错误栈
source3 = 画像段（可打印字段，含 URL/设备信息）
```

实测四段长度：**146 / 231 / 109 / 878**（zero-env 路径）或 **145 / 231 / 109 / 870**（canonical 路径）。

### 5.2 生成方式（我们实际用的）

没有从零生成，而是**用模板改字段**：

```python
from purecalc.env_snapshot import FYEnvSnapshot
from purecalc.fy_generate import generate_from_template

snap = FYEnvSnapshot.from_dict(json.load(open("env-snapshot.json")))
gen = generate_from_template(
    snap.token(),
    punish_url=(host + cfg["url"])[:120],   # 换成当前 punish 地址
    refresh_key=True,                        # 用当前毫秒低 16 位大端做 key
)
print(gen.token)   # 1588 字符
print(gen.key)     # 如 30c1
```

### 5.3 为什么这样「半合法」

`refresh_key=True` 会按 Fireye 原件规则重算 key（当前毫秒低 16 位大端），punish_url 也能替换成当前页面。但 **source1/source2 的自然字段仍是模板内容**——这是本地纯算不能稳定通过的根因之一（见第 10 章）。

---

## 6. slidedata / p / slide 请求的组装

### 6.1 p（紧凑 JSON，字段顺序不能变）

```json
{"ncbtn":"17|303.5|42|30|303.5|333.5|17|59","umidToken":"T2gATCu2fXrTQJbhkVsEWIpSafXbD3EymqnlWdh0K9HmZ1K=","ncSessionID":"0e473074f301b974","et":"1"}
```

- `ncbtn` = `x|y|width|height|y|y+height|x|x+width`，由 handle `[148, 24, 40, 40]` 生成
- `umidToken` 是阿里 UMI 设备标识，68 字符；**实测用随机假值也能过**（`"T2gA" + 47~55 随机字符 + "="`）
- `ncSessionID` = `_config_.nonce` 原样

### 6.2 slidedata（字段顺序固定）

```json
{"a":"<NCAPPKEY>","t":"<NCTOKENSTR>","n":"<Fireye n>","p":"<p 字符串>","scene":"register","asyn":0,"lang":"zh","v":1}
```

### 6.3 slide GET 请求

**URL**：

```
https://{HOST}{PATH}/_____tmd_____/slide?
  slidedata=<URL编码的 slidedata>
  &x5secdata=<_config_.SECDATA>
  &ppt=1
  &_rand=empty
  &landscape=1
  &ts=<当前毫秒>
  &fireyeVersion=1.234.20
  &pageVersion=0.1.130
  &v=<当前毫秒 或 pureflow>
```

**Headers**（必须）：

| 头 | 值 |
|---|---|
| `bx-pp` | 424 字符 hex 主段（可加 148 字符 hex 尾段） |
| `user-agent` | 与触发风控时**同一个 UA**（不一致必 300） |
| `Cookie` | 触发风控时的完整 Cookie（不含 x5sec） |
| `Referer` | punish URL |
| `Accept` | `*/*` |

**响应判定**：HTTP 200 + `{"code":0,...,"success":true}` + `Set-Cookie: bx-x5sec=...` → 解出 x5sec。

---

## 7. 状态码语义与验收口径

来自 1688 仓库 `purecalc/pure_flow.py:_status_for_code` 与 `AGENTS.md`：

| code | 状态名 | 含义 | 是否拿到 x5sec |
|---|---|---|---|
| **0** | `accepted`（还需有 x5sec） | 服务端接受本次提交 | ✅ 会下发 |
| **0** | `code0_without_x5sec` | 过了但没下发（少见） | ❌ |
| **300** | `rejected_300` | 被拒 | ❌ |
| **8778** | `challenge_expired_8778` | 挑战已过期（punish 页超时/被消费） | ❌ 需重新取 punish |
| 其他 | `rejected_<code>` | 未知错误 | ❌ |
| 无 | `bad_response` | 响应不是 JSON | ❌ |

**硬口径**：`accepted` 必须 **HTTP 200 + code=0 + bx-x5sec 可解析出 x5sec**。只看到 code=0 不算成功。

---

## 8. 我们实测过的失败矩阵（含根因分析）

### 8.1 时间线与结果

| 时间 | 动作 | 结果 |
|---|---|---|
| 10:20:44 | 首次本地纯算（canonical env） | ✅ **code=0 + x5sec(250B)** |
| 10:24–10:33 | 同 recipe 重放 6/5/4/3/2 次批次 | ❌ 全 300 |
| 10:30–10:33 | 30s/60s 间隔定时重试 | ❌ 全 300 |
| 10:35 | 换 refresh_key 与否 | ❌ 300 |
| 10:36 | 换 handle / umidToken 形态 | ❌ 300 |
| 10:36 | bx-pp 追加 et 尾段（424→572） | ❌ 300 |
| 10:36 | extra_a = 0/1/2/3 | ❌ 全 300（四个都是 424 长度） |
| 10:37 | 同账号走外部 bx-et 服务 | ✅ 一次成功（余额 -2） |

### 8.2 结论与推断

**参数不是问题。** 六个维度（handle、umid、scene、refresh_key、尾段、extra_a）都换过、都失败，而 10:20 那次用的是同样的代码 —— 说明变量不在这六个里。

**最可能的根因：IP 窗口配额。** 1688 仓库 `docs/MIHOMO_IP_SWITCH_VALIDATION.md` 明确记录了同样现象：

> 2026-11-10 两次 zero-env fresh 返回 code=0 + bx-x5sec；**旧 IP 同窗口后续请求为 300，属于配额窗口**。mihomo 切到 🇭🇰 香港家宽 03 后 zero-env 和 fresh wu.json 又分别 accepted 1.025s / 1.147s。

也就是说：**同一个出口 IP 一旦进入 300 窗口，之后无论怎么算都是 300**，换 IP 才恢复。这恰好解释了我们「1 次成功 + 30 次失败」的模式。

### 8.3 次要根因（并列存在）

即便 IP 干净，本地纯算仍存在 payload 缺口：

1. `source1/source2` 用的是模板字段，不是实时环境值（第 5.3 节）
2. `B1` 段没有做 event-log 重建（`pure_flow.py` 的 accepted 路径里有 `build_eventlog_candidate`，我们跳过了）

---

## 9. 从零复刻的操作步骤

### 9.1 环境

```bash
# 1. Python 依赖（容器内）
pip install wasmtime requests -i https://pypi.tuna.tsinghua.edu.cn/simple

# 2. 取 purecalc 模块与 wasm
cp -r 1688-punish-slider-v1/purecalc /ql/data/scripts/purecalc
# 需要 purecalc/vendor/program-0.0.4.wasm（21040B）
# 需要 purecalc/data/{env-snapshot.json, event-log.json, http-fixture.json}
```

### 9.2 获取 challenge

```python
import requests, json, re
# a 是已经 prime_token 的 ElmAccount
res = a.mtop(API["querytask"], "1.0", {"bizScene":"interact_center","missionCollectionId":"3112"})
pun = re.match(r"https?://[^\s\"]+", res["data"]["url"]).group(0).replace(":443/", "/")
html = requests.get(pun, headers={"user-agent": a.hdr["user-agent"], "Cookie": a.cookie}).text
```

### 9.3 解 _config_

```python
i = html.find("window._config_ = ")
cfg = json.JSONDecoder().raw_decode(html[i+len("window._config_ = "):])[0]
assert cfg["action"] == "captcha", "不是滑块类型，解不了"
```

### 9.4 签 bx-pp 与生成 n

```python
from purecalc.pp_sign import sign_pp
from purecalc.env_snapshot import FYEnvSnapshot
from purecalc.fy_generate import generate_from_template
from purecalc.payload import build_p, build_slidedata

host = "https://" + cfg["HOST"].replace(":443","")
bxpp = sign_pp(cfg["pp"], appkey=cfg["NCAPPKEY"], token=cfg["NCTOKENSTR"]).value

snap = FYEnvSnapshot.from_dict(json.load(open("purecalc/data/env-snapshot.json")))
gen = generate_from_template(snap.token(), punish_url=(host+cfg["url"])[:120], refresh_key=True)

p  = build_p(handle=[148.0,24.0,40.0,40.0], umid_token=UMID, nc_session_id=cfg["nonce"], et="1")
sd = build_slidedata(appkey=cfg["NCAPPKEY"], token=cfg["NCTOKENSTR"], fy_token=gen.token,
                     p=p, scene="register", lang="zh", version=1)
```

### 9.5 发 slide

```python
from urllib.parse import urlencode
import time
ts = int(time.time()*1000)
q = {"slidedata": sd, "x5secdata": cfg["SECDATA"], "ppt":"1", "_rand":"empty",
     "landscape":"1", "ts":str(ts), "fireyeVersion":"1.234.20",
     "pageVersion":"0.1.130", "v":str(ts)}
url = host + cfg["PATH"].rstrip("/") + "/_____tmd_____/slide?" + urlencode(q)
r = requests.get(url, headers={"bx-pp": bxpp, "user-agent": UA, "Cookie": CK, "referer": pun}, timeout=20)
x5sec = re.search(r"x5sec=([^;]+)", r.headers.get("set-cookie",""))
print(r.text[:80], "| x5sec:", bool(x5sec))
```

### 9.6 写回 Cookie 重发

```python
if x5sec:
    a.cookie = a.cookie.rstrip("; ") + "; x5sec=" + x5sec.group(1)
    # 重发原请求
```

### 9.7 验证清单（每次只改一个变量）

1. 先用 `curl` 确认 `code` 是多少，别在代码里瞎调
2. 如果连续 3 次都是 300，**先怀疑 IP**，不是参数
3. 换了 IP 还是 300 → 检查 UA 是否与触发时一致（最容易错）
4. 检查 Cookie 是否原样（少一个 `sgcookie` 都可能 300）
5. 检查 punish 页是不是 `denyfromx5` 空壳（`action != captcha` 就直接放弃，重取）

---

## 10. 为什么本地纯算只偶尔成功 —— 已知的四个缺口

1688 作者自己在 README 里写了 `pure_python_from_scratch_ready=false`。对照到饿了么，同样的四个缺口：

| # | 缺口 | 影响 | 补法 |
|---|---|---|---|
| 1 | `source1/source2` 自然字段规则未恢复 | 环境「不够真」，风控可能识别 | 需要 VM trace 抓真实页面 |
| 2 | `B1` 段未做 event-log 重建 | 事件采样像假的 | 补 `build_eventlog_candidate` |
| 3 | `perm_order` 由 NCTOKENSTR 推导只 47% 准 | 用错顺序 → 尾段/序列错 | 需要 VM 现场 `perm_order` |
| 4 | IP 窗口配额 | 同 IP 过密直接进 300 黑洞 | 换出口 / 退避 |

**作者自评**：`pure_python_runtime_ready=true` 但「当前仍可能 300」，50 轮验收里出现过连续 300 的情况。

---

## 11. 工程落地：写进 lucky.py 的现成实现

### 11.1 文件清单（青龙容器内）

| 路径 | 作用 |
|---|---|
| `/ql/data/scripts/pure_x5sec.py` | 本地纯算求解器 |
| `/ql/data/scripts/purecalc/` | 从 1688-punish-slider-v1 复制来的核心模块 |
| `/ql/data/scripts/lucky.py` | 主脚本，含 `PURE_X5SEC_V1` 补丁 |
| `/ql/data/scripts/lucky_x5sec.json` | 按账号缓存 x5sec（6 小时） |
| `/ql/data/scripts/.bak/20261214_1039/` | 备份 |

### 11.2 降级链路

```
命中 FAIL_SYS_USER_VALIDATE
  → 查 lucky_x5sec.json 缓存（6 小时内有效则直接用）
  → 否则 pure_x5sec.solve()（本地纯算，概率过）
  → 失败则 solve_x5sec() 走外部 bx-et 服务（稳定过，每次约扣 2 次额度）
  → 成功后写缓存 + 塞进 Cookie + 重发原请求
```

### 11.3 开关

| 环境变量 | 默认 | 作用 |
|---|---|---|
| `ELM_X5SEC` | `1` | 总开关（`0` 关闭整个自动解） |
| `ELM_X5SEC_PURE` | `1` | 本地纯算开关（`0` 只走外部） |
| `ELM_X5SEC_URL` | 外部服务地址 | bx-et 服务 endpoint |
| `ELM_X5SEC_KEY` | `mikuu2025` | bx-et 服务密钥 |
| `ELM_X5SEC_FIREYE` | `1.234.20` | slide query fireyeVersion |
| `ELM_X5SEC_PAGEVER` | `0.1.130` | slide query pageVersion |
| `ELM_X5SEC_UMID` | 内置 | umidToken |

### 11.4 实测效果（2026-12-14 10:37）

```
10:37:38 🔓 x5sec 已解出（余额 40），本账号已放行
10:37:39 第一轮：27 个任务（ORDER×1、P2P×1、PAGEVIEW×8、THIRD×17）
10:38:12 👁 浏览[免费领超时免单卡] 上报成功
...
10:39:26 💰 幸运星 3258 → 4831（本轮 +1573）
       签到 ✅ +128｜任务 ✅ 领到 19 份奖励
```

---

## 12. 附：环境搭建与常用命令

### 12.1 容器内跑 python 的正确姿势

```bash
# docker exec 新进程读不到青龙 Envs，必须先注入
B64=$(base64 -w0 local.py)
docker exec qinglong sh -lc "echo $B64 | base64 -d > /tmp/x.py && cd /ql/data/scripts && python3 /tmp/x.py"
```

脚本头部务必加（否则中文 print 在 gbk 终端炸）：

```python
import sys, io
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding="utf-8", errors="replace")
```

注入 Envs：

```python
import sqlite3, os
for n, s, v in sqlite3.connect("/ql/data/db/database.sqlite").execute(
        "select name,status,value from Envs where status=0"):
    os.environ[n] = v or ""
```

### 12.2 长任务

```bash
docker exec -d qinglong sh -lc "python3 /tmp/x.py > /tmp/x.log 2>&1"
docker exec qinglong sh -lc 'grep -v "🔎" /tmp/x.log | tail -20'
```

### 12.3 关掉自动解以免重复扣额度

```python
os.environ["ELM_X5SEC"] = "0"
```

---

## 13. 附：术语表

| 术语 | 含义 |
|---|---|
| **x5sec** | 滑块通过后下发的通行证 Cookie，250 字节 |
| **punish** | 风控挑战页（把人引导去验证的那个页面） |
| **bx-pp** | 请求头签名，由 wasm 根据 `_config_.pp` 算出 |
| **bx-et** | 另一条签名链（AWSC et 尾段，格式 `\|b64\|cna`），饿了么这次**不需要** |
| **bx-x5sec** | 服务端返回 slide 成功时的响应头，里面包着 x5sec |
| **NCTOKENSTR** | 本次挑战的 32 字符随机密钥 |
| **NCAPPKEY** | 滑块应用的 appkey，饿了么是 `X82Y__...` |
| **SECDATA** | slide 请求必须原样携带的挑战上下文 |
| **Fireye n** | slidedata 里的 `n`，约 1600 字符的四段环境打包 |
| **umidToken** | 阿里 UMI 设备标识，68 字符，实测可用假值 |
| **ncSessionID** | 即 `_config_.nonce` |
| **baxia** | 阿里的风控/加固 SDK 体系（霸下） |

---

## 参考

- 1688-punish-slider-v1（本地）：`1688-punish-slider-v1/`，重点看 `docs/PURE_PARAMETER_MAP.md`、`docs/MIHOMO_IP_SWITCH_VALIDATION.md`、`docs/ET_TAIL_AND_ENV_TEMPLATE.md`
- 我们的实测脚本：`/ql/data/scripts/pure_x5sec.py`、`lucky.py::solve_x5sec`
- 外部 bx-et 服务：`ELM_X5SEC_URL`
