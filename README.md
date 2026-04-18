# yescaptcha图像识别：多类型验证码一站搞定，按点计费超低门槛

验证码这个东西，真的让人又爱又恨。

网站需要它来挡机器人，爬虫工程师恨不得把它扒皮拆骨。自动化运维跑流程，冷不丁蹦出一个九宫格，整个任务就卡住了。搞账号矩阵的朋友更不用说，一批账号排队走操作，每隔几分钟就有一两个被图片验证码拦截……那种感觉，就像高速公路上开得好好的，突然每隔几公里设一道人工收费站。

图像识别型验证码之所以特别难处理，是因为它不只是"看图说话"那么简单。它背后连着风险评分、行为轨迹分析、IP信誉等一堆东西。即便你的图像识别模型准确率拉满，稍微走一步错，还是会被打回原形。

所以很多开发者最后都会走向一条路：用现成的第三方打码服务。而在这条路上，**YesCaptcha** 是一个绕不过去的名字。

---

## 验证码图像识别，到底难在哪

先说一个现实：现在主流的图像识别类验证码，绝大部分都不是单纯的图像分类问题。

**reCAPTCHA V2** 是最典型的一种。它有三种变体——3×3 的九宫格、4×4 的十六宫格，以及点击之后动态刷新的 1×1 小图。你以为识别九宫格就行了？不对，你还要精确返回每张图片的坐标位置，还要模拟真人点击的节奏和顺序，不然就算图识别对了，也会被风控系统判定异常。

**hCaptcha** 是 reCAPTCHA 的主要竞争者，很多注重隐私的网站（比如 Cloudflare 保护的站点）都在用。它的图像识别逻辑和 reCAPTCHA 类似，也是以九宫格为主，但问题描述方式略有不同，识别要求更灵活。

**Funcaptcha（Arkose Labs）** 是另一种风格完全不同的验证码，以3D旋转图形为主，曾经是 Twitter/X 等平台的标配。它的图像识别逻辑更复杂，也更容易失败。

还有 **AWS 图像识别验证码**，以及各种旧式 **纯文字/数字图片验证码**，也是不少老系统的标配。

对于开发者来说，这些类型各有各的接口规范、图片格式要求和结果返回逻辑。如果一个项目同时需要处理三四种验证码，自己从头搭识别系统根本不现实，费时费力不说，还要持续维护。

这就是为什么 yescaptcha 图像识别服务这么被开发者社区认可——它帮你把所有这些对接工作都做好了。

---

## YesCaptcha 是什么，为什么值得关注

YesCaptcha 是一个专注于验证码识别的 API 服务平台，支持市面上主流的所有验证码类型，通过统一的 API 接口调用，按点数计费，充值即用，没有月租。

从安全角度来看，这类服务有几个维度值得认真评估。

### 接口隔离与数据安全

YesCaptcha 的核心调用逻辑是：**你把验证码图片转成 Base64 发过去，它返回你需要点击的坐标位置**。整个过程不涉及你系统的登录凭证、目标网站的 Session，甚至不知道你在操作什么网站。

从数据流来看，传输的只是一段图片的 Base64 编码，服务器识别后返回一个数字数组（比如 `"objects": [1, 5, 8]`），就代表你需要点击第 1、5、8 格。如此而已。

这种设计的好处是：即使 API 通信被中间人截获，泄露的也只是一张验证码截图，并不会暴露你的账号、密码或者操作目标。

### API Key 的权限边界

YesCaptcha 的身份认证靠的是 `clientKey`（即 API Key）。这个 Key 本身只能调用识别接口、查询余额，没有任何操作用户账户或目标网站的权限。也就是说，就算 Key 泄露了，对方也只能消耗你的点数，不能做其他破坏性操作。

当然，Key 还是要保管好。建议把 Key 存在环境变量里，而不是硬编码在代码仓库里——这是基本的工程安全规范。

### 传输层安全

API 端点为 `https://api.yescaptcha.com`，全程 HTTPS，通信过程中的图片数据有 TLS 加密保护。对于大多数业务场景，这个安全级别已经足够。

---

## YesCaptcha 支持的图像识别类型

这里是目前 YesCaptcha 支持的所有图像识别任务的完整清单：

### 1. ReCaptchaV2Classification — reCAPTCHA V2 图像识别

这是用量最大的接口，对应谷歌 reCAPTCHA V2 的九宫格和十六宫格图像挑战。

工作方式：上传整张验证码截图的 Base64 编码 + 问题 ID（比如 `/m/0k4j` 对应"cars"），服务返回需要点击的格子坐标。

接口支持一个额外的 `confidence` 参数——当你不方便单独截取刷新后的 1×1 小图时，设置 confidence 值可以让接口直接从整张 3×3 大图中识别出所有符合条件的格子，省去了二次截图的麻烦。

**费用：每次 6 POINTS（标准版 8 POINTS）**

### 2. HCaptchaClassification — hCaptcha 图像识别

对应 hCaptcha 的九宫格图像挑战，逻辑与 reCAPTCHA 类似，但问题描述是自然语言而非 ID 映射。

**费用：每次 8 POINTS**

### 3. AwsClassification — AWS 图像识别

对应 AWS WAF 验证码的图像识别挑战，返回坐标结果。

**费用：每次 8 POINTS**

### 4. FunCaptchaClassification — Funcaptcha 图像识别

针对 Funcaptcha（Arkose Labs）的旋转图形识别，返回正确位置。

**费用：每次 3 POINTS**

### 5. ImageToTextTask — 纯图片文字/数字识别

老式验证码，图片上显示一串扭曲的英文字母或数字，直接返回文字内容。有两个质量档位：

- **ImageToTextTaskMuggle（普通版）：每次 2 POINTS**
- **ImageToTextTaskM1（高精度版）：每次 15 POINTS**

---

## 协议接口与图像识别接口的区别

很多人在搜索 yescaptcha 图像识别时，会发现它还有"协议接口"这个分类，容易搞混，这里解释一下。

协议接口（比如 `NoCaptchaTaskProxyless`、`HCaptchaTaskProxyless`）是指：YesCaptcha 服务器代替你完整地走一遍验证流程，最后直接返回一个 response token 或 cookies，你把这个 token 提交给目标网站就完成了验证。你自己不需要截图，不需要模拟点击，整个过程完全托管。

图像识别接口（Classification 系列）则是另一种模式：你自己负责获取验证码图片、模拟浏览器操作，YesCaptcha 只负责"看图"告诉你该点哪里，实际的点击和提交还是由你的代码来完成。

适合用图像识别接口的场景：移动端 App 自动化（难以使用浏览器驱动）、自定义验证流程、需要精确控制每一步操作节奏的场景。

---

## 完整任务类型与价格对照表

以下是 YesCaptcha 官方文档中全部任务类型的价格汇总。**汇率：1 元 = 1000 POINTS**，多充有额外赠送。

| 任务类型 | 说明 | 接口名称 | 点数消耗 | 购买链接 |
|---|---|---|---|---|
| 纯图片文字识别（普通） | 不定长英文数字 | `ImageToTextTaskMuggle` | 2 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| 纯图片文字识别（高精度） | 不定长英文数字 | `ImageToTextTaskM1` | 15 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V2 协议接口 | 返回 response，无需点击 | `NoCaptchaTaskProxyless` | 15 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V2 协议接口（高级） | 返回 response，无需点击 | `RecaptchaV2TaskProxyless` | 20 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V2 企业版协议 | 企业版 reCAPTCHA V2 | `RecaptchaV2EnterpriseTaskProxyless` | 20 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| **reCAPTCHA V2 图像识别** | 返回坐标，需模拟点击 | `ReCaptchaV2Classification` | **6 POINTS/次** |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V3 协议接口 | 无感验证，返回 response | `RecaptchaV3TaskProxyless` | 20 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V3 协议接口（M1） | 高精度 V3 | `RecaptchaV3TaskProxylessM1` | 25 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V3 协议接口（强制0.7分） | 强制高分值 | `RecaptchaV3TaskProxylessM1S7` | 30 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V3 企业版协议 | 企业版 V3 | `RecaptchaV3EnterpriseTask` | 20 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| reCAPTCHA V3 企业版（M1） | 企业版高精度 V3 | `RecaptchaV3EnterpriseTaskM1` | 25 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| hCaptcha 协议接口 | 完整 hCaptcha 托管 | `HCaptchaTaskProxyless` | 30 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| **hCaptcha 图像识别** | 返回坐标，需模拟点击 | `HCaptchaClassification` | **8 POINTS/次** |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| **AWS 图像识别** | 返回坐标，需模拟点击 | `AwsClassification` | **8 POINTS/次** |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| **Funcaptcha 图像识别** | 旋转图形识别，返回位置 | `FunCaptchaClassification` | **3 POINTS/次** |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| Cloudflare Turnstile 协议 | 返回 token | `TurnstileTaskProxyless` | 25 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| Cloudflare Turnstile（高精度） | 高精度版 | `TurnstileTaskProxylessM1` | 30 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |
| Cloudflare 5秒盾 | 返回 cookies（不推荐） | `CloudFlareTaskS2` | 25 POINTS/次 |  [立即充值使用](https://yescaptcha.com/i/0WXxe1) |

---

## VIP 充值等级与赠送比例

YesCaptcha 采用累计充值升级制度，充得越多，赠送点数比例越高。通过邀请链接注册还可以直接获得好友等级对应的 VIP 起始等级。

| VIP 等级 | 累计充值金额 | 赠送比例 |
|---|---|---|
| VIP 1 | ≥ 10 元 | +2% |
| VIP 2 | ≥ 100 元 | +5% |
| VIP 3 | ≥ 500 元 | +8% |
| VIP 4 | ≥ 1,000 元 | +10% |
| VIP 5 | ≥ 2,000 元 | +15% |
| VIP 6 | ≥ 3,000 元 | +20% |
| VIP 7 | ≥ 6,000 元 | +25% |
| VIP 8 | ≥ 12,000 元 | +30% |

以图像识别接口为例，ReCaptchaV2Classification 每次 6 点，1 元 = 1000 点，也就是说一次识别不到 **0.006 元**——100 次才六分钱，成本压力基本可以忽略不计。

👉 [点击注册，新用户赠送 1500 积分（可免费使用约 100 次）](https://yescaptcha.com/i/0WXxe1)

---

## 图像识别接口的使用逻辑（以 reCAPTCHA V2 为例）

理解接口的工作方式，比死记 API 文档更重要。这里拆解一下 `ReCaptchaV2Classification` 的完整调用链。

**第一步：获取验证码截图**

用 Selenium 或 Playwright 打开目标网页，触发 reCAPTCHA 验证码弹出，截取整个九宫格图片，转换成 Base64 编码字符串。

**第二步：获取问题 ID**

reCAPTCHA 会在页面中注明本次需要识别的目标类型，比如"请点击所有包含红绿灯的图片"，对应的 question ID 是 `/m/015qff`。YesCaptcha 官方文档中有完整的 question ID 映射表。

**第三步：调用 API**

json
{
  "clientKey": "你的 ClientKey",
  "task": {
    "type": "ReCaptchaV2Classification",
    "image": "此处填 Base64 编码的截图",
    "question": "/m/015qff"
  }
}


POST 到 `https://api.yescaptcha.com/createTask`，接口直接返回结果（无需轮询）。

**第四步：解析结果**

json
{
  "errorId": 0,
  "status": "ready",
  "solution": {
    "objects": [1, 5, 8],
    "type": "multi"
  }
}


`objects` 数组里的 1、5、8 就是你需要点击的格子编号（从 0 开始，左到右，上到下排列）。

**第五步：模拟点击**

根据返回的坐标，用 Selenium 定位到对应格子，模拟点击，提交验证。

hCaptcha 和 AWS 识别接口的逻辑类似，只是问题传参方式略有不同（hCaptcha 直接传问题文本，不需要 ID 映射）。

---

## 几个使用中需要注意的安全风险点

说了这么多 YesCaptcha 的好处，也有几点客观的风险提示应该说清楚。

**1. API Key 管理不当的风险**

这是所有第三方 API 服务通用的问题，不是 YesCaptcha 独有的。如果你把 clientKey 写死在代码里提交了 GitHub，别人克隆下来之后就能白嫖你的点数。解决方案也简单：统一用环境变量管理 Key，或者使用密钥管理工具。

**2. 图像识别接口本身不包含浏览器指纹**

YesCaptcha 的图像识别接口只做"看图"这件事，不帮你构造浏览器环境。如果你的自动化项目被目标网站检测到异常的浏览器指纹（User-Agent 伪装不到位、鼠标轨迹过于机械、点击间隔太均匀），识别成功也照样会被风控拦截。图像识别只是自动化链路中的一个环节，不是银弹。

**3. 不被支持的验证码类型**

YesCaptcha 有一份官方维护的不支持网站列表，某些具有极强定制化风控的平台（比如部分国内银行、特殊政务系统）并不在支持范围内。使用前最好先测试。

**4. Cloudflare 5 秒盾接口标注"不推荐"**

文档中对 `CloudFlareTaskS2` 有明确标注"质量差，不推荐使用"，如果你的项目主要是处理 Cloudflare 防护，建议优先用 `TurnstileTaskProxyless` 而不是 5 秒盾接口。

---

## 谁适合用 YesCaptcha 的图像识别接口

适合的情况：移动端或非浏览器环境的自动化项目、需要精确控制每一步点击节奏的场景、对成本敏感但调用量不算海量（百万次/天以内）的项目、多验证码类型混合处理的场景。

不太适合的情况：极高并发（单日数千万次识别）的超大规模项目（这种体量更适合谈独享服务器方案）、只需要最简单 token 提交的场景（那种直接用协议接口更省事）。

对于大部分独立开发者和中小规模自动化项目来说，YesCaptcha 的图像识别接口是一个性价比极高的选择：接入简单，按量付费，不用担心月租压力，遇到新的验证码类型官方文档里基本都能找到。

👉 [注册 YesCaptcha，免费领取 1500 积分开始测试](https://yescaptcha.com/i/0WXxe1)

---

## 小结

验证码图像识别这个需求，看似是个技术问题，背后其实是效率与风控之间的持续博弈。自己训练模型的成本和维护负担太高，第三方服务则要评估稳定性、安全性和性价比。

YesCaptcha 在这个领域做了相当长时间，接口设计清晰，文档详细，支持类型全面——reCAPTCHA V2/V3、hCaptcha、Funcaptcha、AWS、纯文字验证码，基本覆盖了市面上所有主流图像识别场景。按点计费的模式对小项目特别友好，充一次可以用很久，不存在"月底清零"的心理负担。

如果你正在搭建需要处理图像验证码的自动化系统，值得花十分钟把 YesCaptcha 集成进来试试。反正新用户注册就有 1500 点免费额度，够你把所有接口跑一遍。

👉 [立即注册 YesCaptcha，免费测试全部图像识别接口](https://yescaptcha.com/i/0WXxe1)
