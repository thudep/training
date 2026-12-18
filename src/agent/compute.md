# 领取清华算力券与申请 API Key

算力券用来抵扣费用。API Key 用来让 Agent 调用模型。

## 登录学校平台领券

1. 打开 [清华算力券平台](https://easycompute.cs.tsinghua.edu.cn/login)，使用清华统一身份认证登录。
2. 点击页面的「登录领券/使用」，在「我的优惠券」查看已经发放的券、有效期和使用范围。
3. 从券页面进入并行智算云的大模型 MaaS 服务，查看想用的模型能否用券抵扣。

## 在并行智算云创建密钥

1. 进入 [并行智算云模型广场](https://ai.paratera.com/#/lms/model)，选一个本次练习要用的文本模型。如果模型页提供「申请 API」，从那里打开密钥页面。也可以在控制台查找「API 密钥」入口。
2. 点击「新建 API 密钥」，填写便于辨认的描述，例如 `agent-training`，提交申请后保存密钥。
3. 打开该模型的 API 调用示例，记录示例中的 `base_url`、`model` 和协议。比如，若代码通过 `client.chat.completions.create(...)` 调用，下一节选择 **OpenAI Chat Completions**。模型 ID 按示例原样填写，保留大小写。 [并行智算云 API 使用示例](https://adg.csdn.net/696f35ee437a6b403369a5ee.html)

准备好 **API Key、Base URL、模型 ID 和接口协议**，继续 [安装 DeepSeek Harness 桌面版](./harness.md)。
