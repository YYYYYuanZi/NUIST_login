# NUISTauthserver | 南京信息工程大学统一身份认证

> **免责声明**
> 本项目涉及的所有关于**南京信息工程大学 (NUIST) 统一身份认证**的技术分析、接口剖析及衍生代码，仅供**学术研究与技术交流**使用。请务必遵守相关法律法规，切勿用于商业用途或恶意攻击校园网络。
> *(技术无罪，重在分享。本项目将保留核心的逆向推演过程，供学有余力的同学参考学习。)*

## 核心技术实现

本项目摒弃了传统的“调用本地 JS 文件”的笨重方案，通过深入逆向前端逻辑，实现了**无依赖、高并发、强拓展**的纯 Python 自动化架构。核心技术突破点如下：

### 1. 纯 Python 重构 AES 加密 (Zero-JS Dependency)

通过逆向分析前端的 `encrypt.js` 逻辑与填充规则，完全使用 Python 原生加密库（`pycryptodome`）重写了整个 **AES-CBC** 动态加密流程。

* 脱离对 Node.js 运行环境的依赖，执行效率极高。
* 精确复刻了前端的“64位随机前缀混淆”、“16位动态初始向量(IV)”以及“PKCS7 字节填充”规则。

### 2. MFA 多因素认证无感绕过 (MFA Bypass)

针对学校开启的设备二次验证（IsMultifactor），通过分析浏览器指纹特征，在会话（Session）初始化阶段主动注入受信任的 `MULTIFACTOR_BROWSER_FINGERPRINT` 与 `MULTIFACTOR_USERS` Cookie，成功伪装为已授信设备，实现自动化脚本的无感免密通行。

**💡 获取 MFA 多因素认证 Cookie（关键操作）**
由于学校开启了设备二次验证，你需要先在浏览器中登录一次，提取“受信任设备”的特征，注入到代码中：

1. 使用电脑浏览器（如 Chrome 或 Edge）打开 [统一身份认证登录页](https://authserver.nuist.edu.cn/authserver/login) 并手动登录成功一次（完成二次验证）,打开信息门户设置页面。
2. 按 `F12` 打开开发者工具，点击 **应用程序 (Application)** 选项卡。
3. 在左侧找到 **存储 (Storage)** -> **Cookie** -> `https://authserver.nuist.edu.cn`。
4. 找到并复制以下两个字段的值，配置到脚本环境中：
   * `MULTIFACTOR_BROWSER_FINGERPRINT`
   * `MULTIFACTOR_USERS`

### 3. 基于 TGC 的单点登录漫游 (SSO Architecture)

不仅实现了大门的登录，还打通了 CAS（Central Authentication Service）协议的标准 SSO 流程。获取全局通行证（`CASTGC`）后，通过解析带 `service` 参数的 302 重定向 `Location` 头部，自动拦截 `ticket` 票据，实现信息门户、研究生系统、一卡通业务等子系统的无缝鉴权漫游。

---

## 统一登录流程内核剖析

底层的 CAS 会话握手流程共分为以下四个标准阶段：

| 阶段 | 动作方向 | 参与方 | 关键数据 / 目的 |
| --- | --- | --- | --- |
| **1** | 脚本 → CAS服务器 | CAS服务器 | `GET` 登录页，从 HTML 中提取 `execution` (流水凭证) 和动态加密盐 `pwdEncryptSalt` |
| **2** | 脚本 → CAS服务器 | CAS服务器 | `GET` 验证码图片流，交由本地 `ddddocr` 引擎完成自动化文本识别 |
| **3** | 脚本本地计算 | Python加密模块 | **明文密码 + 动态盐 + 随机混淆 → AES 密文** |
| **4** | 脚本 → CAS服务器 | CAS服务器 | `POST` 表单提交，认证成功后服务器种植 `CASTGC` Cookie (全局通行证) |

### 详细步骤与抓包分析

#### 步骤 1：初始化会话与凭证抓取

* **请求 URL**：`https://authserver.nuist.edu.cn/authserver/login`
* **请求方法**：`GET`
* **核心逻辑**：必须维持单一个体会话（`requests.Session()`）。从返回的网页 HTML 源码中，利用 `BeautifulSoup` 动态提取两个关键隐藏表单参数：
  1. `execution`：会话流水执行步进凭证（用于最终 POST 的表单）。
  2. `pwdEncryptSalt`：服务器为本次登录分配的动态加密盐值。

#### 步骤 2：获取与识别验证码

* **请求 URL**：`https://authserver.nuist.edu.cn/authserver/getCaptcha.htl?[时间戳]`
* **核心逻辑**：利用上一步由 `Session` 建立并持有的 Cookie 去请求验证码接口，确保会话一致。验证码请求链接中包含一个动态时间戳，用以避免服务器缓存。
* **自动化**：获取到图片二进制流后，直接在内存中流式输入给本地 `ddddocr` 引擎进行高精度识别。

#### 步骤 3：核心逆向——密码 AES 加密

密码不再是明文传输，明文密码与第一步获取到的 `pwdEncryptSalt`（盐值）会共同参与高强度加密：

* **混淆前缀**：随机生成一串 64 位长度的特定字符集字符串，拼接在用户输入的明文密码之前。
* **初始向量 (IV)**：随机生成 16 位长度的特定字符集字符串。
* **填充模式**：采用 `PKCS7` 标准将数据对齐至 AES 块大小（16 字节）。
* **加密算法**：使用网页端抓取到的 `pwdEncryptSalt` 作为 Key，采用 **AES-CBC** 模式进行加密，最终将结果进行 `Base64` 编码输出，生成最终的 `password` payload。

#### 步骤 4：发起登录请求

* **请求 URL**：`https://authserver.nuist.edu.cn/authserver/login`
* **请求方法**：`POST`
* **请求 Payload (表单数据字段)**：

| 关键字 (Key) | 类型 | 信息说明 | 备注 |
| --- | --- | --- | --- |
| `username` | `string` | 学号 / 工号 | 登录所需的标准账户名 |
| `password` | `string` | 加密后的密文密码 | Python `pycryptodome` 模块计算出的 Base64 密文 |
| `captcha` | `string` | 验证码识别结果 | `ddddocr` 引擎返回的文本 |
| `execution` | `string` | 流程执行控制凭证 | 从步骤 1 动态提取的值 |
| `_eventId` | `string` | 提交事件类型 | 固定值为 `submit` |
| `cllt` | `string` | 登录视图类型 | 固定值为 `userNameLogin` |
| `dllt` | `string` | 登录处理类型 | 固定值为 `generalLogin` |

> **状态判定**：若登录成功，服务器会在当前 Session 中种植名为 `CASTGC` 的 Cookie。该 Cookie 是通行全校各大子系统的最高权限票据，代表身份认证生命周期的开始。

---

## 历史开发与更新日志 (Timeline)

**[2026.9.3] - 架构重构与 SSO/MFA 攻克 (最新)**

* **架构升级**：引入“基类(认证)+服务类(业务)”的面向对象设计，解耦底层认证与上层业务。
* **MFA 突破**：新增多因素认证（MFA）浏览器指纹 Cookie 注入机制，彻底解决新号被要求二次设备验证导致的脚本卡死问题。
* **依赖清理**：正式废弃并移除历史遗留的 `execjs` 与本地 Node.js 调用方案。

**[2024.11.24] - 基础验证链路打通**

* **初始发布**：成功打通从 Session 初始化、获取动态盐、验证码 OCR 自动化识别到最终 POST 模拟登录的完整闭环链路。
* **算法脱壳**：成功逆向前端 `encrypt.js` 逻辑，上线纯 Python 重构的 AES-CBC 密码加密算法，极大提高了脚本的跨平台便携性（支持无 Node 环境的云函数、服务器部署）。
* **早期方案**：使用基于本地 JS 文件加载（通过 `execjs` 库）的过渡方案实现前端密码加密。