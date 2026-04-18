# yescaptcha脚本：API全接口更新详解，新用户注册送1500积分

写自动化脚本的人，大概都有过这样的经历：代码跑得好好的，突然弹出一个验证码框，整个流程直接卡死。

谷歌 reCaptcha、hCaptcha、Cloudflare Turnstile——这些东西就像高速公路上突然出现的收费站，你根本不知道什么时候会冒出来，也不知道什么时候会换新花样。

YesCaptcha 这个平台，做的事情就是帮你把这些收费站自动处理掉。最近官方文档做了一轮比较大的更新——新增了 AwsClassification 接口、K1 系列定制指纹上线、Turnstile M1 版本升级，整个任务类型表也在 2025 年 5 月重新整理了一遍。

如果你正在找一个靠谱的 yescaptcha 脚本接入方案，或者想搞清楚现在到底支持哪些类型、每次识别收多少钱，这篇文章直接帮你捋清楚。

---

## 先说说 YesCaptcha 到底更新了什么

用过老版本的朋友可能印象里还停留在"reCaptcha + hCaptcha"两大主流的阶段。现在的版本已经扩展了不少：

**AwsClassification 正式上线**。这个是针对亚马逊系验证码的图像识别接口，和之前的 ReCaptchaV2Classification、HCaptchaClassification 逻辑类似——返回坐标，然后自己写脚本模拟点击。每次消耗 8 POINTS，和 hCaptcha 图像识别同价。

**K1 系列定制指纹**（2025 年 6 月更新）。这是一个比较有意思的新方向。reCaptcha V2/V3 默认 Type 不是所有网站都能通过，对于一些反爬比较厉害的特殊网站，平台现在提供 K1 定制类型服务，包括 RecaptchaV2TaskProxyLessK1、RecaptchaV3TaskProxyLessK1 等四种，联系客服提供目标网站参数即可定制。这对于跑一些有定向防护的网站来说，实用性很高。

**Turnstile M1 升级**。TurnstileTaskProxylessM1 现在稳定了，单次 30 POINTS，比基础版贵 5 个点，但成功率明显更高，适合对通过率有要求的场景。

**插件版本持续维护**。Chrome 插件在 2025 年 4 月刚更新到 1.1.67，新增了协议方法支持，没有开发能力的用户直接装插件就能用，不需要写任何代码。

👉 [点击注册 YesCaptcha，新用户免费领 1500 积分](https://yescaptcha.com/i/0WXxe1)

---

## yescaptcha 脚本接入：核心逻辑就这三步

不管你是用 Python、Node.js 还是其他语言，接入逻辑都是一样的——创建任务、轮询结果、拿到 token 填入表单。

**第一步：创建任务**

调用 `https://api.yescaptcha.com/createTask`，POST 请求，JSON 格式传参：

python
import requests

clientKey = "你的ClientKey"  # 从后台仪表盘获取
websiteKey = "目标网站的siteKey"
websiteURL = "目标网站URL"

data = {
    "clientKey": clientKey,
    "task": {
        "websiteURL": websiteURL,
        "websiteKey": websiteKey,
        "type": "NoCaptchaTaskProxyless"  # 按需换类型
    }
}

response = requests.post(
    "https://api.yescaptcha.com/createTask",
    json=data
)
task_id = response.json().get("taskId")


**第二步：轮询获取结果**

python
import time

def get_result(task_id):
    url = "https://api.yescaptcha.com/getTaskResult"
    for _ in range(60):  # 最多等60秒
        time.sleep(3)
        res = requests.post(url, json={
            "clientKey": clientKey,
            "taskId": task_id
        }).json()
        if res.get("status") == "ready":
            return res["solution"]["gRecaptchaResponse"]
    return None


**第三步：填入表单提交**

拿到 `gRecaptchaResponse` 之后，通过 JavaScript 注入的方式填回页面，然后触发提交。如果是用 Selenium，大概是这样：

python
from selenium import webdriver

driver = webdriver.Chrome()
driver.get(websiteURL)

# 填入 token
driver.execute_script(
    f'document.getElementById("g-recaptcha-response").innerHTML = "{token}";'
)
# 提交表单
driver.find_element("id", "submit").click()


整个流程就是这样，没有什么特别复杂的地方。Python 官方 SDK（yescaptcha-python）还封装好了自动轮询逻辑，`auto_join=True` 的情况下调一次接口就能等到结果，不需要自己写轮询。

---

## 各类验证码对应哪个接口？一张表说清楚

很多人在写 yescaptcha 脚本时最容易卡在这一步：明明是 reCaptcha，为什么要用不同的 type？

简单说，协议接口（Proxyless 系列）是让平台帮你完整解决整个验证流程，直接返回 token，你拿来用就行；图像识别接口（Classification 系列）只返回坐标，你还需要自己写 Selenium 去模拟点击。前者省事，后者便宜。

| 验证码类型 | 推荐接口 | 每次消耗 | 备注 |
|---|---|---|---|
| 图片英文数字验证码 | ImageToTextTaskMuggle | 2 POINTS | 最便宜 |
| 图片验证码（高精度） | ImageToTextTaskM1 | 15 POINTS | M1 增强版 |
| reCaptcha V2（返回 token） | NoCaptchaTaskProxyless | 15 POINTS | 经典稳定 |
| reCaptcha V2（返回 token） | RecaptchaV2TaskProxyless | 20 POINTS | 更高成功率 |
| reCaptcha V2 图像点选 | ReCaptchaV2Classification | 6 POINTS | 需配合 Selenium |
| reCaptcha V2 企业版 | RecaptchaV2EnterpriseTaskProxyless | 20 POINTS | 企业站点适用 |
| reCaptcha V3（无感验证） | RecaptchaV3TaskProxyless | 20 POINTS | 返回 token |
| reCaptcha V3（M1 增强） | RecaptchaV3TaskProxylessM1 | 25 POINTS | 提升分值 |
| reCaptcha V3（强制 0.7 分） | RecaptchaV3TaskProxylessM1S7 | 30 POINTS | 高风控场景 |
| reCaptcha V3 企业版 | RecaptchaV3EnterpriseTask | 20 POINTS | — |
| reCaptcha V3 企业版 M1 | RecaptchaV3EnterpriseTaskM1 | 25 POINTS | — |
| hCaptcha（返回 token） | HCaptchaTaskProxyless | 30 POINTS | 单次最贵 |
| hCaptcha 图像识别 | HCaptchaClassification | 8 POINTS | 返回坐标 |
| AWS 图像识别 | AwsClassification | 8 POINTS | 2025 新增 |
| Funcaptcha 图像识别 | FunCaptchaClassification | 3 POINTS | 协议版已下线 |
| Cloudflare Turnstile | TurnstileTaskProxyless | 25 POINTS | 返回 token |
| Cloudflare Turnstile M1 | TurnstileTaskProxylessM1 | 30 POINTS | 高成功率版 |
| Cloudflare 5 秒盾 | CloudFlareTaskS2 | 25 POINTS | 不推荐，质量差 |

**积分汇率**：1 元人民币 = 1000 POINTS

换算成本的话，识别一次 reCaptcha V2 最低只要 0.015 元，识别一次 hCaptcha 最高也就 0.03 元。批量跑脚本的场景下，这个价格相当友好。

👉 [立即注册领取 1500 积分，开始接入脚本](https://yescaptcha.com/i/0WXxe1)

---

## 充值越多赠越多：VIP 等级制度详解

YesCaptcha 是按累计充值金额自动升级 VIP 等级的，不是按月订阅，充一次永久有效。

| VIP 等级 | 累计充值金额 | 充值赠送比例 | 购买链接 |
|---|---|---|---|
| VIP 1 | ≥ 10 元 | 赠 2% |  [去充值](https://yescaptcha.com/i/0WXxe1) |
| VIP 2 | ≥ 100 元 | 赠 5% |  [去充值](https://yescaptcha.com/i/0WXxe1) |
| VIP 3 | ≥ 500 元 | 赠 8% |  [去充值](https://yescaptcha.com/i/0WXxe1) |
| VIP 4 | ≥ 1,000 元 | 赠 10% |  [去充值](https://yescaptcha.com/i/0WXxe1) |
| VIP 5 | ≥ 2,000 元 | 赠 15% |  [去充值](https://yescaptcha.com/i/0WXxe1) |
| VIP 6 | ≥ 3,000 元 | 赠 20% |  [去充值](https://yescaptcha.com/i/0WXxe1) |
| VIP 7 | ≥ 6,000 元 | 赠 25% |  [去充值](https://yescaptcha.com/i/0WXxe1) |
| VIP 8 | ≥ 12,000 元 | 赠 30% |  [去充值](https://yescaptcha.com/i/0WXxe1) |

一个小技巧：如果你打算批量充值，直接一次性充到对应档位比分多次充合算。比如充 1000 元直接升 VIP4，到账 1100 元的点数，等于白赚 100 元。

通过邀请链接注册的新用户，还可以直接获得对应邀请人等级的 VIP 权益，进去就享受比 VIP1 更高的赠送比例，算是额外福利。

---

## 对于一般用户：不写代码也能用

如果你不是开发者，只是想在日常操作中自动过验证码，有个更简单的路——直接用浏览器插件。

Chrome 应用商店搜索"YesCaptcha 人机助手"，装上之后在插件设置里填上你的 ClientKey，之后遇到支持的验证码类型会自动识别和填写，全程不用手动操作。

插件版和 API 版用的是同一套账号体系，点数也是共享的，注册一个账号两种用法都能用。

---

## 一些实际用的时候需要注意的事

**关于 Funcaptcha（Arkose）协议版**：目前已经标注为"已下线"，不再支持通过协议接口直接解决。如果你的脚本之前依赖这个接口跑 Twitter/X 的操作，需要切换到图像识别版本（FunCaptchaClassification），逻辑会有些变化，需要配合 Selenium 做坐标点击。

**关于 Cloudflare 5 秒盾**：官方文档里直接标注了"不推荐使用，质量差"——这是少见的平台主动提醒你别用某个接口的情况，直接说明 CloudFlareTaskS2 的成功率不理想。如果是 Turnstile 类型，用 TurnstileTaskProxyless 就行；如果真的是 5 秒盾，目前平台能力有限，这个场景建议配合其他方案。

**关于响应时间**：协议接口（Proxyless 系列）是异步的，识别需要时间，一般在几秒到几十秒之间；图像识别接口是同步返回的，速度更快。在脚本里轮询的时候，建议间隔 3 秒拉一次结果，设置一个超时上限，避免卡死。

**关于 reCaptcha V3 分值**：V3 是无感验证，返回的是一个 0.0~1.0 之间的分值，分值越高代表越像人类操作。如果你的目标网站要求 0.7 以上，直接用 RecaptchaV3TaskProxylessM1S7（30 POINTS），强制保证分值 ≥ 0.7。普通场景用 20 POINTS 的基础版就够。

---

## 最后说一句

写自动化脚本，验证码这个问题绕不开，与其每次遇到都头疼，不如一次性接入一个靠谱的识别服务，把这块逻辑交出去，专心做别的事。

YesCaptcha 现在支持的接口类型已经覆盖了绝大多数主流验证码，价格按量计费，不用担心闲置浪费，新用户注册还有 1500 积分可以先试试。K1 定制指纹这个新能力也蛮实用，如果你有特定的高风控网站需要处理，可以联系客服定制。

👉 [点击注册 YesCaptcha，直接领取 1500 积分开始测试](https://yescaptcha.com/i/0WXxe1)
