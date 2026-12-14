<h1 align="center"><img src="art/B01.png" alt="" width="48" valign="middle" /> Nexus-OPC</h1>

<p align="center"><samp>Second edition · 22 chapters · 97 steps · 4 appendices</samp><br /><sub><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></sub></p>

<h2 align="center">One founder, 27 AI teammates</h2>

<p align="center">Ryuchen’s illustrated guide to running a one-person company. Follow a task from the first request to independent review, and see which decisions stay with you.</p>

<h3 align="center"><a href="reading/en/README.md"><ins>Read the second edition →</ins></a> &nbsp;·&nbsp; <a href="reading/en/Nexus-OPC.pdf">PDF</a> &nbsp;·&nbsp; <a href="book/en/case.md"><ins>Try the N17 paper exercise →</ins></a></h3>

<p align="center"><a href="reading/en/README.md"><img src="art/studio.png" alt="A founder and AI teammates follow an orange ticket through a pixel-art studio at night" width="960" /></a></p>

> **In active development**　I’ll open-source the Nexus-OPC software in a future release. For now, this repository is home to the illustrated book.

## Preface · Why ReAct?

Once, I got a ticket number on my phone and then silence. I found the answer sitting in a teammate’s own chat. If I’d tested only whether someone took the job, I would have called that a success. I was still waiting for the answer.

When you run a company on your own, you have little time to check every chat. I chose ReAct (Reasoning + Acting) so each assistant could decide what to verify, act, observe the result and use it to choose the next move. A send receipt tells you a message went out. A reply tied to the original question tells you the answer came back.

### How Nexus-OPC turns observations into decisions

Within a role, the agent uses tool results to revise its next move. Across roles, the dispatcher links a reply and its evidence to the original request. Everyone observes. A different person verifies the work.

![N17 compares the target with the first draft. Open on the right triggers one correction. Missing evidence pauses work. A match goes to independent review.](art/en-react.png)

**1 · Set the test**　Take N17. Both buttons say Open. The invoice button on the left must stay the same. The receipt button on the right should say View receipt. Before editing, Xia Qing knows her evidence must show both buttons.

**2 · Let the result decide**　The first export succeeds. The screenshot shows Open on the right. That observation changes the plan. Xia Qing corrects the right label and submits a new image. Yan Jin checks both labels independently. A second failure goes to a human. Publishing still needs separate approval.

**3 · Wait on the original request**　If the image shows only the left button, we can’t tell whether the right one is wrong. The system records the missing evidence and frees the worker slot. A new reply triggers a check of the ticket, revision and original message. Only a match resumes work. After a restart, the system checks the ledger and inbox before considering another send.

ReAct interleaves reasoning and action, using observations to revise the plan. I added ticket tracking, independent review and a one-revision limit for this team. We’ve tested parts of the design in simulations and limited internal trials. People still oversee day-to-day operations.

[ReAct paper](https://arxiv.org/abs/2210.03629) · [Decision flow](plates/H72.md) · [Handoffs](plates/S19.md)

## Read the second edition

[Two stores, five support trials. Follow the evidence and token costs from SWD74 to SWD78.](reading/en/22.md)

[00](reading/en/00.md) · [01](reading/en/01.md) · [06](reading/en/06.md) · [14](reading/en/14.md) · [18](reading/en/18.md) · [21](reading/en/21.md) · [22](reading/en/22.md) · [A](reading/en/A.md) · [D](reading/en/D.md) · [Contents](reading/en/README.md)

## Inside the book

<table>
<tr>
<td width="48%" valign="middle">
<h3>Who can approve a release?</h3>
<p>Shuffle the eight slips from N17. Can you trace the owner’s approval back to the exact screenshot Yan Jin reviewed? Now add a duplicate approval and try again.</p>
<p><a href="book/en/case.md">Follow all eight slips →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/en/case.md"><img src="art/review.png" alt="A maker and a reviewer compare two drafts" width="100%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>One scene, three assignments</h3>
<p>Shen Mo assigns one scene to a storyboard artist, a sequence director and a game designer. Two drafts pass. Only the one missing a version number goes back.</p>
<p><a href="book/en/team.md">Meet the team →</a> · <a href="book/en/06.md">See the handoff →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/en/team.md"><img src="art/B01.png" alt="Gu Heng · Coordinator" title="Gu Heng · Coordinator" width="10%" /><img src="art/B02.png" alt="Xu Xiaoman · Calendar editor" title="Xu Xiaoman · Calendar editor" width="10%" /><img src="art/B03.png" alt="Lu Chuan · Personal accounts" title="Lu Chuan · Personal accounts" width="10%" /><img src="art/B04.png" alt="An Ning · Reminder editor" title="An Ning · Reminder editor" width="10%" /><img src="art/B05.png" alt="Lin Xia · Routine planner" title="Lin Xia · Routine planner" width="10%" /><img src="art/B06.png" alt="Wen Zhiqiu · Briefing editor" title="Wen Zhiqiu · Briefing editor" width="10%" /><img src="art/B07.png" alt="Su He · Writing assistant" title="Su He · Writing assistant" width="10%" /><img src="art/B08.png" alt="Jiang Yuan · Studio lead" title="Jiang Yuan · Studio lead" width="10%" /><img src="art/B09.png" alt="Song Yang · Channel editor" title="Song Yang · Channel editor" width="10%" /><br />
<img src="art/B10.png" alt="Cheng Ye · Show producer" title="Cheng Ye · Show producer" width="10%" /><img src="art/B11.png" alt="Shen Mo · Adaptation editor" title="Shen Mo · Adaptation editor" width="10%" /><img src="art/B12.png" alt="Tang Hui · Storyboard artist" title="Tang Hui · Storyboard artist" width="10%" /><img src="art/B13.png" alt="Ye Zhiyao · Sequence director" title="Ye Zhiyao · Sequence director" width="10%" /><img src="art/B14.png" alt="Gu You · Game designer" title="Gu You · Game designer" width="10%" /><img src="art/B15.png" alt="Zhou Beichen · Product lead" title="Zhou Beichen · Product lead" width="10%" /><img src="art/B16.png" alt="Chen Siyuan · Solution adviser" title="Chen Siyuan · Solution adviser" width="10%" /><img src="art/B17.png" alt="Fang Zheng · Delivery verifier" title="Fang Zheng · Delivery verifier" width="10%" /><img src="art/B18.png" alt="Shen Yan · Engineering lead" title="Shen Yan · Engineering lead" width="10%" /><br />
<img src="art/B19.png" alt="Xu Yan · Intake editor" title="Xu Yan · Intake editor" width="10%" /><img src="art/B20.png" alt="Xia Qing · Frontend engineer" title="Xia Qing · Frontend engineer" width="10%" /><img src="art/B21.png" alt="Han Lei · Backend engineer" title="Han Lei · Backend engineer" width="10%" /><img src="art/B22.png" alt="Yan Jin · Independent QA" title="Yan Jin · Independent QA" width="10%" /><img src="art/B23.png" alt="Zhao An · Release planner" title="Zhao An · Release planner" width="10%" /><img src="art/B24.png" alt="Mocha · Shop supervisor" title="Mocha · Shop supervisor" width="10%" /><img src="art/B25.png" alt="Taotao · North desk" title="Taotao · North desk" width="10%" /><img src="art/B26.png" alt="Lan · South desk" title="Lan · South desk" width="10%" /><img src="art/B27.png" alt="Qian Jing · Ledger reviewer" title="Qian Jing · Ledger reviewer" width="10%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>ReAct in practice · The key that came back</h3>
<p>The hero hands over a key. On the next page it’s still in his hand. Tang Hui finds two conflicting prop lists. Whose answer would let her resume drawing?</p>
<p><a href="book/en/05.md">Read chapter 5 →</a> · <a href="plates/S19.md">Trace 10 steps →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="art/en-05-2.png"><img src="art/en-05-2.png" alt="Act and observe · Export the suspect panel. Record the panel number and prop state." width="100%" /></a><br />
<a href="art/en-05-3.png"><img src="art/en-05-3.png" alt="Wait without holding a slot · Two sheets disagree. Ask which edition controls and park the page." width="100%" /></a><br />
<a href="art/en-05-4.png"><img src="art/en-05-4.png" alt="Independent review · Repair only panel three. Compare the revision to the source before studio acceptance." width="100%" /></a>
</td>
</tr>
</table>

## First edition · Reading guide

Every step pairs a diagram with a task and a way to check your work. For N17, all you need is a pen and eight slips of paper.

| Your goal | Contents |
| --- | --- |
| **Build your first team** | [01 · Get one assistant working](book/en/01.md)<br />[02 · Build the reporting tree](book/en/02.md)<br />[03 · Give each role a contract](book/en/03.md) |
| **Get an answer back** | [04 · One message, one route](book/en/04.md)<br />[05 · Let evidence change the next move](book/en/05.md)<br />[06 · From two people to a team](book/en/06.md) |
| **Keep work moving** | [07 · Resume after an interruption](book/en/07.md)<br />[08 · What deserves a memory](book/en/08.md)<br />[09 · Route the first engineering order](book/en/09.md)<br />[10 · Choose the model before work starts](book/en/10.md) |
| **Improve the way the team works** | [11 · Seven pilots, seven exit tests](book/en/11.md)<br />[12 · Learn from a repeated mistake](book/en/12.md)<br />[13 · A meeting room that can fail safely](book/en/13.md) |

## How Nexus-OPC works

I set up 27 roles in [Orca](https://github.com/stablyai/orca), each with its own primary conversation. Agents use [ReAct](https://arxiv.org/abs/2210.03629) to decide what to do next. A Python dispatcher coordinates handoffs through the Orca CLI and ties replies and reviews to the original request.

PostgreSQL stores tickets, events and approved knowledge. Redis carries only the event IDs that wake workers. Agents use MCP to retrieve knowledge within their role’s permissions.

[AstrBot](https://github.com/AstrBotDevs/AstrBot) handles WeChat messages. The virtual office uses [Three.js](https://threejs.org/) and WebGL to show task and conversation updates from a local gateway.

### What works and what’s missing

As of 13 December 2026, small groups have tested synthetic tickets in live conversations. People still oversee day-to-day operations.

| Verified so far | Still to do |
| --- | --- |
| All 27 roles have separate conversations. Seven agent runtimes passed startup checks. | Test model responses, account access and tool permissions for each setup. |
| Test runs covered replies up the reporting chain, one round of rework and recovery after a restart. | Route everyday requests through one queue, enforce capacity limits and deliver a real engineering change. |
| WeChat messaging, owner decisions and the office dashboard each have a working entry point. | Reconcile the final WeChat reply, the original question card and the dashboard for the same ticket. |
| Four agents completed an engineering review in private chats. | Register the chair and reserve capacity before meetings. The group API still limits automatic thread creation. |
| Role-based search, human review and withdrawal of knowledge entries work. | Submit lessons from real deliveries for review and measure whether adopted changes reduce rework. |

The next test is a small, reversible change. I’ll follow it from scoping and assignment through independent review and a reply to the requester. Operations and disaster recovery are on hold.

**Open-source plans**　I’m continuing to develop the software privately. I still need to verify that it installs and runs in a clean environment. I’ll announce the release scope, timing and software license separately. The existing [Rights notice](LICENSE) still applies to the book and illustrations.

## Acknowledgments

I built the entire Nexus-OPC system on these five projects. I’m grateful to everyone who builds and maintains them.

- I use [OpenAI Codex](https://openai.com/codex/) and [Google Antigravity](https://antigravity.google/) to design the architecture, write code and debug the system.
- [DeepSeek](https://www.deepseek.com/) powers the agents’ reasoning as they interpret results and decide what to do next.
- In [Orca](https://github.com/stablyai/orca), I gave each of the 27 roles its own conversation so agents can delegate tasks, hand off work and report back.
- I use [AstrBot](https://github.com/AstrBotDevs/AstrBot) to connect the team to WeChat so I can assign work, answer questions and receive results on my phone.

## Atlas and references

The atlas collects 83 design sketches and 54 cases with the original Chinese labels. It includes early proposals and later revisions. Roles and scenarios have been adapted for the book.

[Browse the atlas](book/en/map.md) · [References](book/en/sources.md) · [Changelog](CHANGELOG.md)

---

<h2 align="center">Support the author</h2>

<p align="center">If this guide helped you build your team, you can buy <a href="https://github.com/Ryuchen">Ryuchen</a> a coffee.</p>

<table align="center">
<tr><th align="center">WeChat Pay</th><th align="center">Alipay</th></tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg" width="236" alt="Ryuchen · WeChat Pay QR code" /></a></td>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg" width="236" alt="Ryuchen · Alipay QR code" /></a></td>
</tr>
</table>

<p align="center"><sub>Select a code to view it full size. Support is optional. Please check the recipient before paying. &nbsp;·&nbsp; <a href="https://github.com/Ryuchen/ImageBed/blob/sponsor/SPONSOR.md">Sponsor page ↗</a></sub></p>

<p align="center"><sub>© 2026 Ryuchen · <a href="LICENSE">Rights notice</a><br />Reading edition. Apart from rights under applicable law and GitHub’s terms, republication, adaptation, translation and redistribution require written permission.</sub></p>
