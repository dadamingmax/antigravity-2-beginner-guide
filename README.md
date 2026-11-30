![Google Antigravity 2.0 零基础入门教程：从安装到独立开发项目](https://picx.zhimg.com/70/v2-581ca1d035d51904ba61753af85faa40_1440w.image?source=172ae18b&biz_tag=Post)

# Google Antigravity 2.0 零基础入门教程：从安装到独立开发项目

随着 Gemini 4 Neon 的发布，越来越多的人开始尝试使用 Google 的 AI 编程工具 Antigravity。

最近 Google 也更新了 Antigravity 2.0 的官方教学文档，介绍了项目管理、Agent、浏览器操作、MCP、Skills 等功能。

如果你之前没有使用过 AI 编程工具，可以跟着这篇文章操作。我们从下载安装到项目开发，最后尝试制作一个自己的微信公众号排版工具。

## 一、Antigravity 是什么？

Antigravity 是 Google 推出的 AI Agent 开发平台，我们一般称它为**反重力**。

![img](https://picx.zhimg.com/80/v2-7170486f4131535f6a7cb53730283d53_720w.webp)

平时使用 Gemini 网页端编写代码，需要自己复制代码、创建文件和运行程序。Antigravity 可以直接在电脑上完成这些操作，还能通过浏览器测试开发结果。

目前 Antigravity 主要包含以下几个产品：



| 产品                | 主要用途                            |
| ------------------- | ----------------------------------- |
| Antigravity         | 独立客户端，管理项目和多个 AI Agent |
| Antigravity IDE     | 集成代码编辑器的开发工具            |
| Antigravity CLI     | 在终端中使用 AI Agent               |
| Antigravity SDK     | 将 Agent 能力集成到其他应用         |
| Antigravity for IDE | 接入 VS Code 等编辑器               |

如果你没有编程基础，建议先使用 Antigravity 独立客户端。有编程经验的用户也可以同时安装 IDE。

## 二、使用前提

在下载安装之前，需要准备：

- 一个符合地区要求的个人 Gmail 账号；
- 能够正常访问 Google 服务的网络环境；
- 一台 Windows、macOS 或 Linux 电脑；
- Google Chrome 浏览器。

> **[有需要可以查看文章《2026 年国内最新注册 Gmail 谷歌邮箱教程 | 一部手机五分钟，注册成功率90%以上》](https://clawdo.com/2026/04/Google-Email-Registration/)**

Antigravity 支持免费使用。不过，如果准备长期使用 Gemini 4 Neon 开发项目，建议开通 **Google AI Pro 会员**，获得更高的模型使用额度。

> 注意：免费版、Google AI Plus 及 Pro 免费试用（含学生试用）暂不支持在 Antigravity 中使用 Gemini 4 Neon，需开通正式付费的 Google AI Pro 或更高级会员。

国内用户如果遇到支付方式或订阅开通方面的问题，也可以通过 Google AI Pro 会员自助升级入口（正规 ios 内购升级）：**[https://fe.clawdo.com/](https://fe.clawdo.com/)**

开通后直接使用原 Google 账号登录 Antigravity 即可，无需额外配置 API Key。

除了 Antigravity 的使用额度，Google AI Pro 还包含 AI Studio API 赠金、视频生成积分、NotebookLM 等会员权益。

## 三、下载安装 Antigravity

打开 Google Antigravity 官网：

[https://antigravity.google/download](https://antigravity.google/download)

根据自己的电脑系统选择对应版本。

![img](https://pic2.zhimg.com/80/v2-a5d8405df436726cb6ce1b5c6ded7c11_720w.webp)

官方下载页

安装完成后，打开软件，会看到两种登录方式：

![img](https://pica.zhimg.com/80/v2-a968acc9c2702052bac2b1245b328ba6_720w.webp)

官方登录页

- Continue with Google：个人 Google 账号登录。
- 企业账号登录：适用于具有企业许可的组织用户。

普通用户选择第一项即可。

在浏览器中完成 Google 账号授权，点击 Open Antigravity 返回客户端。

接下来会进入初始化设置，包括界面主题、Google 插件和使用条款。第一次使用可以暂时跳过不需要的插件配置。

完成后就可以进入 Antigravity 主界面。

![img](https://pica.zhimg.com/80/v2-0bbe594e00004654105f9f45fffd97da_720w.webp)

主界面

如果需要查看和编辑代码，可以点击右上角的 Install Antigravity IDE，下载安装独立的代码编辑器。

## 四、创建第一个项目

Antigravity 2.0 采用 Project（项目）的方式管理本地文件和 AI 对话。

比如你想开发一个网站，可以在电脑上创建一个专门的文件夹，让 Antigravity 在这个目录下完成开发。

首先在桌面新建一个文件夹，命名为：

```
wechat-editor
```

然后打开 Antigravity，在左侧 Projects 区域点击新建项目，选择刚刚创建的文件夹。

![img](https://pic3.zhimg.com/80/v2-2741bf83264ce244aa190eb9c6c0879e_720w.webp)

新建项目

创建完成后，点击 Start your first conversation，开始第一次对话。

输入框附近可以选择当前使用的 AI 模型。如果模型列表中提供 Gemini 4 Neon，可以直接选择它。

一个项目可以创建多个对话。例如开发微信公众号排版工具时，可以分别创建：

- 页面设计；
- Markdown 渲染；
- 功能测试；
- 项目部署。

这些对话归属于同一个项目，能够围绕同一组项目文件开展工作。

如果项目比较复杂，也可以通过 Project Settings 添加多个文件夹，例如分别管理前端和后端代码。

## 五、三个实用的斜杠命令

在 Antigravity 的对话框中输入 `/`，可以查看当前支持的快捷命令。

![img](https://picx.zhimg.com/80/v2-5e6b032ca82a420a6740635251c7f0d9_720w.webp)

斜杠命令菜单

新手可以先了解下面三个。

### **1. /plan：先制定开发计划**

当你提出一个比较复杂的需求时，可以使用 `/plan`，让 AI 先整理开发方案。

例如：

> /plan 开发一个微信公众号 Markdown 排版工具，支持实时预览、主题切换和富文本复制。

Antigravity 会分析需求，并生成相应的实施计划。根据设置，你可以审核方案后再让 AI 开始编写代码。

如果发现方案有问题，可以直接提出修改意见。

### **2. /browser：让 AI 操作浏览器**

Antigravity 可以通过浏览器子 Agent 打开网页、查看页面内容和测试网站功能。

例如：

> /browser 打开当前项目的本地网页，检查页面布局、按钮和移动端显示效果。

使用该命令前，需要将 Chrome 设置为默认浏览器，并根据提示授予浏览器调试权限。

这个功能对于开发网站非常实用，可以让 AI 根据实际页面发现问题并修改代码。

### **3. /schedule：设置定时任务**

Antigravity 还支持一次性或周期性任务。

例如：

> /schedule 每天上午 9 点整理 Google AI 官方博客发布的最新消息。

也可以通过客户端的定时任务界面进行管理，修改执行时间、暂停或删除任务。

定时任务能否执行取决于客户端运行状态、网络和相关权限，不建议直接将它当作全天候云服务器使用。

## 六、小实战：开发一个微信公众号排版工具

对于经常写公众号、知乎和博客文章的用户，Markdown 排版工具是一个比较实用的入门项目。

我们希望实现的功能很简单：左边编辑文章，右边实时预览，排版完成后直接复制到微信公众号后台。

### **第一步：让 AI 制定开发方案**

打开刚才创建的 `wechat-editor` 项目，在对话框中输入以下提示词：

> /plan 帮我开发一个微信公众号 Markdown 排版工具。
> 页面采用左右分栏布局，左侧编辑 Markdown，右侧实时预览文章。
> 支持标题、段落、列表、引用、图片、表格和代码块渲染。
> 内置三种简约排版主题，支持自定义字体大小、主题颜色和行间距。
> 提供一键复制功能，将文章转换为带内联 CSS 样式的富文本，方便粘贴到微信公众号后台。
> 支持自动保存文章内容，以及 Markdown 文件导入和导出。
> 使用 Vue 3 和 Vite 开发，所有数据保存在浏览器本地，不需要服务器和数据库。

发送后，Antigravity 会分析需求并制定实施计划。

![img](https://pica.zhimg.com/80/v2-a89ec20f11dce485e7098353dfd9ef80_720w.webp)

生成的计划

### **第二步：确认方案并开始开发**

查看 AI 生成的方案，确认功能是否符合自己的需求。

如果没有问题，可以点击 Proceed（继续），或者直接告诉 AI 开始开发。

Antigravity 会在项目目录中创建文件、安装依赖、编写代码。

如果遇到权限确认窗口，需要先检查 AI 准备执行的命令，再决定是否允许。

![img](https://pic4.zhimg.com/80/v2-385b1bdd3df6de69d15a4e3cf3493f57_720w.webp)

开发过程

### **第三步：运行项目**

开发完成后，在对话框中输入：

> 请启动本地项目，在浏览器中打开页面，并告诉我本地访问地址。

Antigravity 会尝试启动开发服务器，并提供对应的访问地址。

![img](https://pica.zhimg.com/80/v2-6d16c7e7402cfa57c73359ae6dfd27cc_720w.webp)

排版工具运行效果

打开网页后，将一篇 Markdown 文章粘贴到编辑器中，检查右侧是否能够实时显示排版效果。

### **第四步：测试和修改**

继续使用浏览器功能进行测试：

> /browser 检查 Markdown 渲染、主题切换、文章自动保存和复制功能，修复测试过程中发现的问题。

如果对页面设计不满意，可以继续提出具体要求：

> 将页面调整为白色极简风格，减少不必要的边框，增加手机端文章预览功能。

最后，将生成的富文本复制到微信公众号后台，检查图片、标题、代码块和表格的显示效果。

由于微信编辑器会过滤部分 HTML 和 CSS 样式，实际粘贴测试不能省略。

## 七、如何查看 AI 的开发结果？

Antigravity 在执行任务时，可能生成一些称为 Artifacts 的任务产物。

可以通过右上角的辅助面板查看这些内容。

![img](https://pic4.zhimg.com/80/v2-b164ba7cedab4efc8ce81e6be7b6c231_720w.webp)

Artifacts 面板

常见的任务产物包括：



| 名称                | 用途                   |
| ------------------- | ---------------------- |
| Task List           | 查看任务清单和完成进度 |
| Implementation Plan | 查看具体开发方案       |
| Walkthrough         | 查看修改内容及测试说明 |
| Code Diff           | 对比代码修改前后的差异 |
| Screenshots         | 查看页面截图           |

如果不懂代码，可以重点查看开发计划、测试说明和页面截图。

对于重要项目，建议同时检查实际运行结果，不能仅凭 AI 返回的任务完成消息判断功能是否正常。

## 八、Antigravity 的 MCP 和 Skills 是什么？

熟悉基本操作后，可以进一步了解 MCP 和 Skills。

### **MCP：让 AI 连接其他工具**

MCP 是一种连接外部工具和服务的协议。

通过 MCP，Antigravity 可以在获得授权的情况下访问数据库、云服务和其他开发工具。

在主界面左上角，点击 Customizations ，切换到 Installed，就可以找到 MCP Servers 配置区域。

![img](https://pic1.zhimg.com/80/v2-f4a40d2c980404844888112a88dd9350_720w.webp)

MCP 配置界面

根据项目需求安装相应的 MCP Server 即可。普通的网页开发暂时不需要配置。

### **Skills：让 AI 按照固定要求工作**

Skills 可以理解为一组可重复使用的任务说明。

例如，你经常让 AI 开发网站，希望它始终使用统一的设计风格、遵循代码规范，并且在开发完成后进行测试，就可以将这些要求整理成一个 Skill。

Antigravity 支持两种主要的 Skills 存放位置：

- `~/.gemini/config/skills/`：全局技能。
- `.agents/skills/`：当前项目专用技能。

每个 Skill 通常包含一个 `SKILL.md` 文件，用于描述技能的用途和执行要求。

新手可以先通过普通对话完成项目，等积累了一些重复使用的提示词，再考虑将其封装为 Skills。

## 九、几个建议修改的安全设置

Antigravity 可以读取文件、修改代码、执行终端命令，因此建议在使用之前检查项目权限。

进入 Project Settings，重点关注以下内容：

- 终端命令是否需要人工确认；
- 开发方案是否需要审核；
- AI 可以访问哪些文件夹；
- AI 可以使用哪些 MCP 工具；
- AI 可以访问哪些网站。

刚开始使用时，建议保留人工审核机制。开发重要项目时，可以同时使用 Git 管理代码版本，方便在修改出现问题时恢复。

## 十、常见问题

### **1. Antigravity 可以免费使用吗？**

可以，但免费版的模型权限和使用额度有限。目前，Gemini 4 Neon 需要正式付费的 Google AI Pro 或更高级会员才能在 Antigravity 中使用。

### **2. 为什么开通 Google AI Pro 后，还是找不到 Gemini 4 Neon？**

检查客户端登录的 Google 账号是否已开通会员。Pro 免费试用和学生试用用户暂不支持在 Antigravity 中使用 Gemini 4 Neon。

### **3. Antigravity 登录失败怎么办？**

检查网络环境和 Google 账号所属地区。如果提示所在国家或地区不受支持，仅更换网络节点可能无法解决问题。

### **4. Antigravity 需要配置 API Key 吗？**

不需要，登录 Google 账号即可使用。

如果开发的应用需要独立调用 Gemini 模型，则需要通过 Google AI Studio 获取 API Key，并按照 API 用量计费。

### **5. Antigravity 额度用完了怎么办？**

可以等待额度恢复、切换其他可用模型，或者升级会员套餐。具体剩余额度和恢复时间以客户端显示为准。

### **6. Antigravity 支持中文吗？**

支持中文对话，可以直接使用中文描述开发需求。客户端界面如果没有中文选项，可以使用第三方汉化工具。

### **7. 没有编程基础可以使用吗？**

可以。个人网站、排版工具等简单项目可以通过自然语言完成开发。

涉及用户登录、在线支付和数据库的项目，需要额外进行功能测试和安全检查。

### **8. 开发完成的网站如何让别人访问？**

可以将项目部署到 Cloudflare Pages、Vercel 或自己的服务器。部署完成后，其他用户就能通过网址访问。

### **9. 关闭 Antigravity 后，项目文件会消失吗？**

不会。项目文件保存在电脑本地，关闭客户端不会删除文件，之后可以重新打开项目继续开发。

### **10. Antigravity 和 Antigravity IDE 有什么区别？**

Antigravity 主要用于管理项目和 AI Agent，适合通过自然语言进行开发。Antigravity IDE 提供代码编辑、终端和调试等功能，适合需要直接操作代码的开发者。

## 相关阅读

后续会继续更新 Antigravity 的相关教程：

- Gemini Pro/Ultra 国内升级教程
- Antigravity 使用额度与重置机制
- Antigravity Skills 安装与使用教程
- Antigravity MCP 配置教程
- Google AI Studio 每月 10 美元赠金领取教程

参考资料：

**[Google Codelabs《Google Antigravity 使用入门》](https://codelabs.developers.google.com/getting-started-google-antigravity%3Fhl%3Dzh-cn)**
