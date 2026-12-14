<h1 align="center"><img src="art/B01.png" alt="" width="48" valign="middle" /> Nexus-OPC</h1>

<p align="center"><samp>第二版 · 22 章 · 97 个实操步骤 · 4 篇附录</samp><br /><sub><a href="README.md">English</a> · <strong>简体中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></sub></p>

<h2 align="center">一人公司，27 位 AI 同事</h2>

<p align="center">跟着 Ryuchen 从一个助手搭起一支团队。看一张工单怎样交到合适的人手上，谁来验收，哪些决定留给你。</p>

<h3 align="center"><a href="reading/zh/README.md"><ins>阅读第二版 →</ins></a> &nbsp;·&nbsp; <a href="reading/zh/Nexus-OPC.pdf">PDF</a> &nbsp;·&nbsp; <a href="book/zh/case.md"><ins>试做 N17 纸上练习 →</ins></a></h3>

<p align="center"><a href="reading/zh/README.md"><img src="art/studio.png" alt="夜晚的工作室里，经营者和 AI 同事围着同一张橙色工单工作" width="960" /></a></p>

> **持续开发中**　我会在后续版本中开源 Nexus-OPC 的系统代码。目前这个仓库提供图文书阅读版。

## 前言 · 为什么选择 ReAct

有一次，我在手机上收到了一条接单通知，之后就没了下文。回头查才发现，同事已经写好了答案，只是没把它送回来。如果我只看“有没有人接单”，这次测试就会通过。可我想要的是答案。

如果每派一件事都要我挨个翻聊天记录，助手越多，我反而越忙。我选用 ReAct（Reasoning + Acting），让每个助手在行动前想清楚要验证什么，行动后读回实际结果，再据此决定下一步。发件回执能证明消息发出去了。要确认交接完成，还得查原问题有没有收到对应的答复。

### Nexus-OPC 怎样把观察变成下一步行动

在一个岗位里，助手根据工具返回的结果修正下一步。在岗位之间，调度器把回件和证据记到原单上，复核人据此做独立判断。每个人都要观察，交件的人不能替自己验收。

![N17 的目标与首稿对照。右侧仍为 Open 就返工一次，缺图则等待，达标后独立复核。](art/zh-react.png)

**1 · 先写验收条件**　拿练习单 N17 来说，付款页上两个按钮都叫 Open。左边打开账单，保持原样。右边打开收据，改成 View receipt。夏晴动手前就知道，交件时要让人看清两个按钮。

**2 · 让结果决定是否返工**　工具提示导出成功，首稿截图里右边却还是 Open。“右边显示 Open”是观察结果。它和目标不符，所以夏晴只改右边，再交新图。严谨独立对照原要求，第二次仍不符就交给人判断。即使复核通过，上线也要另行批准。

**3 · 缺证据时，停在原单上**　如果截图只拍到左边，就还不能断定右边改错了。系统把缺口记在原单上，等补图时让出执行席位。新回件一到就核对工单、版本和原消息，匹配才继续。重启后先查账本和收件箱，避免把同一件事再派一次。

推理和行动交替、根据观察调整计划，是 ReAct 的核心。原单追踪、独立复核和一次返工上限，是我给这支团队加的协作规则。我们用模拟任务和小范围内部联调验证了部分流程，日常业务仍由人把关。

[ReAct 原论文](https://arxiv.org/abs/2210.03629) · [判断与分支图](plates/H72.md) · [交接案例](plates/S19.md)

## 阅读第二版

[两家门店，五轮售后测试。从 SWD74 到 SWD78，逐笔核对验收证据和 Token 开销。](reading/zh/22.md)

[00](reading/zh/00.md) · [01](reading/zh/01.md) · [06](reading/zh/06.md) · [14](reading/zh/14.md) · [18](reading/zh/18.md) · [21](reading/zh/21.md) · [22](reading/zh/22.md) · [A](reading/zh/A.md) · [D](reading/zh/D.md) · [目录](reading/zh/README.md)

## 书中的三个案例

<table>
<tr>
<td width="48%" valign="middle">
<h3>通过复核，就能上线吗？</h3>
<p>把 N17 的八张纸条打乱。你能从最后一张批准记录，找回严谨亲自看过的那张截图吗？再复制一张批准记录，看看会发生什么。</p>
<p><a href="book/zh/case.md">翻开八张纸条 →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/zh/case.md"><img src="art/review.png" alt="执行人和复核人对照两版交件" width="100%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>同一场戏，三份交件</h3>
<p>沈墨把同一场戏交给唐绘画分镜、叶知遥排镜头、顾游设计玩法。两份已通过，一份漏了版本号。沈墨只退回缺项的那一份。</p>
<p><a href="book/zh/team.md">认识 27 位同事 →</a> · <a href="book/zh/06.md">查看分工 →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/zh/team.md"><img src="art/B01.png" alt="顾衡 · 总协调" title="顾衡 · 总协调" width="10%" /><img src="art/B02.png" alt="许小满 · 日程编辑" title="许小满 · 日程编辑" width="10%" /><img src="art/B03.png" alt="陆川 · 个人账务" title="陆川 · 个人账务" width="10%" /><img src="art/B04.png" alt="安宁 · 提醒专员" title="安宁 · 提醒专员" width="10%" /><img src="art/B05.png" alt="林夏 · 计划跟踪" title="林夏 · 计划跟踪" width="10%" /><img src="art/B06.png" alt="温知秋 · 简报核验" title="温知秋 · 简报核验" width="10%" /><img src="art/B07.png" alt="苏禾 · 作者助理" title="苏禾 · 作者助理" width="10%" /><img src="art/B08.png" alt="江远 · 创作社负责人" title="江远 · 创作社负责人" width="10%" /><img src="art/B09.png" alt="宋漾 · 渠道编辑" title="宋漾 · 渠道编辑" width="10%" /><br />
<img src="art/B10.png" alt="程野 · 节目统筹" title="程野 · 节目统筹" width="10%" /><img src="art/B11.png" alt="沈墨 · 改编主编" title="沈墨 · 改编主编" width="10%" /><img src="art/B12.png" alt="唐绘 · 分镜作者" title="唐绘 · 分镜作者" width="10%" /><img src="art/B13.png" alt="叶知遥 · 镜头编排" title="叶知遥 · 镜头编排" width="10%" /><img src="art/B14.png" alt="顾游 · 玩法设计" title="顾游 · 玩法设计" width="10%" /><img src="art/B15.png" alt="周北辰 · 产品社负责人" title="周北辰 · 产品社负责人" width="10%" /><img src="art/B16.png" alt="陈思远 · 需求顾问" title="陈思远 · 需求顾问" width="10%" /><img src="art/B17.png" alt="方正 · 交付核验" title="方正 · 交付核验" width="10%" /><img src="art/B18.png" alt="沈砚 · 研发调度" title="沈砚 · 研发调度" width="10%" /><br />
<img src="art/B19.png" alt="许言 · 工单受理" title="许言 · 工单受理" width="10%" /><img src="art/B20.png" alt="夏晴 · 界面开发" title="夏晴 · 界面开发" width="10%" /><img src="art/B21.png" alt="韩磊 · 服务开发" title="韩磊 · 服务开发" width="10%" /><img src="art/B22.png" alt="严谨 · 独立测试" title="严谨 · 独立测试" width="10%" /><img src="art/B23.png" alt="赵安 · 上线准备" title="赵安 · 上线准备" width="10%" /><img src="art/B24.png" alt="抹茶 · 双店运营" title="抹茶 · 双店运营" width="10%" /><img src="art/B25.png" alt="桃桃 · 北店客服" title="桃桃 · 北店客服" width="10%" /><img src="art/B26.png" alt="岚姐 · 南店客服" title="岚姐 · 南店客服" width="10%" /><img src="art/B27.png" alt="钱静 · 分账核验" title="钱静 · 分账核验" width="10%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>ReAct 实例 · 又出现的钥匙</h3>
<p>主角上一页已把钥匙交出去，下一页手里却还握着它。唐绘查到两份相互矛盾的道具表。她该先问谁，收到什么答复才能继续画？</p>
<p><a href="book/zh/05.md">阅读第 5 章 →</a> · <a href="plates/S19.md">看十步流转图 →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="art/zh-05-2.png"><img src="art/zh-05-2.png" alt="行动后观察 · 只导出问题画格，记录画格号和道具状态。" width="100%" /></a><br />
<a href="art/zh-05-3.png"><img src="art/zh-05-3.png" alt="缺证据就让出席位 · 两份道具表互相矛盾，沿原单问哪一版有效，暂停这一页。" width="100%" /></a><br />
<a href="art/zh-05-4.png"><img src="art/zh-05-4.png" alt="独立验收 · 唐绘只修第三格。沈墨重看原作与修订稿，江远确认业务结果。" width="100%" /></a>
</td>
</tr>
</table>

## 第一版 · 阅读路线

每一步都配有流程图、动手任务和验收条件。只用纸笔也能完成 N17 练习，无须安装软件或连接账户。

| 要解决的问题 | 目录 |
| --- | --- |
| **搭起第一支团队** | [01 · 先让一个人能工作](book/zh/01.md)<br />[02 · 从名字到一棵汇报树](book/zh/02.md)<br />[03 · 把岗位写进工作区](book/zh/03.md) |
| **让每个请求都有回音** | [04 · 一条消息只走一条路](book/zh/04.md)<br />[05 · 让观察改变下一步](book/zh/05.md)<br />[06 · 从两个人到整支团队](book/zh/06.md) |
| **从中断处继续工作** | [07 · 断线后，从哪一步接着做](book/zh/07.md)<br />[08 · 什么值得记住](book/zh/08.md)<br />[09 · 把第一张研发单送到对的人手里](book/zh/09.md)<br />[10 · 把模型选择放到开工前](book/zh/10.md) |
| **让团队从错误中学习** | [11 · 七条业务线，七个放行条件](book/zh/11.md)<br />[12 · 给团队一次纠错机会](book/zh/12.md)<br />[13 · 一间不会困住所有人的会议室](book/zh/13.md) |

## Nexus-OPC 是怎样搭起来的

我在 [Orca](https://github.com/stablyai/orca) 上配置了 27 个岗位，每个岗位都有独立的主会话。助手按 [ReAct](https://arxiv.org/abs/2210.03629) 的方式行动和观察。Python 调度器通过 Orca CLI 协调派工，把每次回件和复核结果关联到原单。

PostgreSQL 保存工单、事件和已审核的知识。Redis 只传递唤醒用的事件编号。助手通过 MCP 按岗位权限检索知识。

[AstrBot](https://github.com/AstrBotDevs/AstrBot) 负责微信收发。用 [Three.js](https://threejs.org/) 和 WebGL 搭建的虚拟办公室通过本地网关读取任务与会话状态。

### 哪些已经跑通，哪些还没完成

截至 2026 年 12 月 13 日，团队已在真实会话中用模拟工单做过小范围联调。日常业务仍由人把关。

| 已经验证 | 还缺什么 |
| --- | --- |
| 已核对 27 个独立主会话，7 种智能体运行器（Harness）通过启动检查。 | 逐一验证实际模型应答、账户和工具权限。 |
| 模拟工单验证了逐级回报、单次返工和进程重启后继续处理。 | 让日常请求统一排队、受并发上限约束，并跑完一张真实研发单。 |
| 微信收发、人工答复入口和办公室看板已分别接入。 | 用同一张单核对微信最终回执、原提问卡状态和看板结果。 |
| 四人通过私聊完成了一次研发评审。 | 接入主持人登记和会前资源预留，群内自动开新话题仍受接口限制。 |
| 知识库支持按岗位检索、人工审核和撤回。 | 把真实交付中的经验送审，验证采纳后能否减少返工。 |

下一步要用一项可回退的小改动，验证从需求确认、派工、独立验收到原路回报的全过程。运维和灾备暂缓开发。

**开源计划**　系统仍在持续迭代，代码目前未公开。发布前还需要在全新环境中验证安装和运行。开源范围、时间和软件许可会另行公布。书稿和插图继续适用现有的[权利声明](LICENSE)。

## 特别感谢

我在这五个项目的基础上搭建了整套 Nexus-OPC。感谢每一位参与开发和维护的人。

- 我用 [OpenAI Codex](https://openai.com/codex/) 和 [Google Antigravity](https://antigravity.google/) 推敲架构、编写代码和调试系统。
- [DeepSeek](https://www.deepseek.com/) 为智能体提供推理能力，让它们能根据执行结果决定下一步。
- 我在 [Orca](https://github.com/stablyai/orca) 里为 27 个岗位建立独立会话，让它们相互派工、交接和回报。
- 我通过 [AstrBot](https://github.com/AstrBotDevs/AstrBot) 把团队接入微信，在手机上交办任务、回答问题、接收结果。

## 图册与资料

图册收录 83 张历史架构图和 54 个协作案例，保留中文标注。早期方案与后续修正一并收录，岗位与业务情境已为教学改写。

[浏览图册](book/zh/map.md) · [资料与出处](book/zh/sources.md) · [修订记录](CHANGELOG.md)

---

<h2 align="center">支持作者</h2>

<p align="center">如果这本书对你有帮助，欢迎请 <a href="https://github.com/Ryuchen">Ryuchen</a> 喝杯咖啡。</p>

<table align="center">
<tr><th align="center">微信支付</th><th align="center">支付宝</th></tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg" width="236" alt="Ryuchen · 微信支付 赞助码" /></a></td>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg" width="236" alt="Ryuchen · 支付宝 赞助码" /></a></td>
</tr>
</table>

<p align="center"><sub>点击二维码可查看原图。赞助自愿，付款前请核对收款人。 &nbsp;·&nbsp; <a href="https://github.com/Ryuchen/ImageBed/blob/sponsor/SPONSOR.md">赞助主页 ↗</a></sub></p>

<p align="center"><sub>© 2026 Ryuchen · <a href="LICENSE">权利声明</a><br />仅供阅读。除适用法律及 GitHub 平台条款允许的范围外，未经权利人书面许可，不得转载、改编、翻译或再发行。</sub></p>
