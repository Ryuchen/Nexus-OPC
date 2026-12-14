<h1 align="center"><img src="art/B01.png" alt="" width="48" valign="middle" /> Nexus-OPC</h1>

<p align="center"><samp>제2판 · 본문 22장 · 실습 97단계 · 부록 4편</samp><br /><sub><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong></sub></p>

<h2 align="center">1인 기업과 AI 동료 27명</h2>

<p align="center">Ryuchen이 그림으로 풀어낸 1인 기업 안내서입니다. 첫 의뢰부터 독립 검토까지 따라가며 무엇을 맡기고 언제 직접 결정할지 살펴보세요.</p>

<h3 align="center"><a href="reading/ko/README.md"><ins>제2판 읽기 →</ins></a> &nbsp;·&nbsp; <a href="reading/ko/Nexus-OPC.pdf">PDF</a> &nbsp;·&nbsp; <a href="book/ko/case.md"><ins>종이로 N17 실습하기 →</ins></a></h3>

<p align="center"><a href="reading/ko/README.md"><img src="art/studio.png" alt="밤의 작업실에서 주황색 의뢰서 한 장을 따라가는 대표와 AI 동료들" width="960" /></a></p>

> **개발 진행 중**　향후 Nexus-OPC 시스템 코드를 오픈 소스로 공개할 예정입니다. 현재 이 저장소에서는 그림과 함께 책을 읽을 수 있습니다.

## 머리말 · 왜 ReAct인가

어느 날 휴대폰에 접수 번호가 뜬 뒤로 아무 소식도 없었습니다. 확인해 보니 담당자는 자기 대화창에 답을 써 두었습니다. 접수 여부만 시험했다면 통과였겠죠. 하지만 제가 기다린 건 답이었습니다.

혼자 회사를 운영하면 대화창을 일일이 확인할 시간이 없습니다. 그래서 ReAct(Reasoning + Acting)를 택했습니다. 각 담당자가 확인할 목표를 정하고 행동한 다음, 실제 결과를 관찰해 다음 행동을 고릅니다. 발송 기록은 보냈다는 사실만 보여 줍니다. 원래 질문에 맞는 답이 돌아와야 인계가 끝납니다.

### Nexus-OPC가 관찰 결과로 다음 행동을 정하는 방법

각 담당자는 도구의 결과를 보고 다음 행동을 바꿉니다. 역할 간에는 조정자가 답과 근거를 원래 의뢰에 연결합니다. 누구나 관찰하지만 제출물은 다른 담당자가 독립적으로 검토합니다.

![N17 목표와 첫 시안을 비교한다. 오른쪽이 Open이면 한 번 수정한다. 근거가 없으면 대기하고 일치하면 독립 검토를 받는다.](art/ko-react.png)

**1 · 먼저 통과 기준을 정한다**　연습 의뢰 N17에는 Open 버튼이 두 개 있습니다. 왼쪽 청구서 버튼은 그대로 두고 오른쪽 영수증 버튼만 View receipt로 바꿉니다. 샤칭은 시작 전부터 두 버튼이 다 보이는 화면을 제출해야 한다는 걸 압니다.

**2 · 관찰 결과로 다음 행동을 고른다**　내보내기는 성공했지만 첫 화면의 오른쪽은 여전히 Open입니다. 이 차이가 관찰 결과입니다. 누구나 자기 결과를 확인합니다. 샤칭은 오른쪽만 고쳐 다시 제출하고 옌진이 원래 조건과 독립적으로 대조합니다. 또 실패하면 사람이 판단합니다. 배포는 별도 승인이 필요합니다.

**3 · 근거가 부족하면 원래 의뢰에서 기다린다**　왼쪽만 보이면 오른쪽이 틀렸다고 단정할 수 없습니다. 빠진 근거를 기록하고 대기 중에는 실행 자리를 내줍니다. 답이 오면 의뢰 번호와 버전, 원래 메시지를 대조하고 일치할 때만 이어갑니다. 재시작 후에는 기록과 수신함부터 확인해 중복 요청을 막습니다.

추론과 행동을 번갈아 하며 관찰에 따라 계획을 바꾸는 것이 ReAct의 핵심입니다. 의뢰 추적과 독립 검토, 한 번의 수정 제한은 이 팀에 추가한 규칙입니다. 일부 흐름은 모의 과제와 제한된 내부 시험으로 확인했습니다. 일상 업무는 사람이 감독합니다.

[ReAct 원 논문](https://arxiv.org/abs/2210.03629) · [판단 흐름도](plates/H72.md) · [인계 사례](plates/S19.md)

## 제2판 읽기

[두 매장의 다섯 차례 고객 지원 실험에서 SWD74부터 SWD78까지 검증 근거와 토큰 사용량을 살펴봅니다.](reading/ko/22.md)

[00](reading/ko/00.md) · [01](reading/ko/01.md) · [06](reading/ko/06.md) · [14](reading/ko/14.md) · [18](reading/ko/18.md) · [21](reading/ko/21.md) · [22](reading/ko/22.md) · [A](reading/ko/A.md) · [D](reading/ko/D.md) · [목차](reading/ko/README.md)

## 세 장면으로 보는 책

<table>
<tr>
<td width="48%" valign="middle">
<h3>검토가 끝나면 배포해도 될까?</h3>
<p>N17 쪽지 여덟 장을 섞어 보세요. 대표의 승인 기록에서 옌진이 검토한 바로 그 화면을 찾을 수 있나요? 승인 기록 사본을 한 장 더 넣고 다시 해 보세요.</p>
<p><a href="book/ko/case.md">쪽지 여덟 장 따라가기 →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/ko/case.md"><img src="art/review.png" alt="작업자와 검토자가 두 시안을 비교하는 모습" width="100%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>한 장면을 세 가지로</h3>
<p>선모가 콘티, 영상, 게임 담당자에게 같은 장면을 맡깁니다. 두 결과물은 통과했습니다. 버전 번호가 빠진 한 건만 돌려보냅니다.</p>
<p><a href="book/ko/team.md">동료 27명 만나기 →</a> · <a href="book/ko/06.md">업무 분담 보기 →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/ko/team.md"><img src="art/B01.png" alt="顾衡 · 총괄" title="顾衡 · 총괄" width="10%" /><img src="art/B02.png" alt="许小满 · 일정 담당" title="许小满 · 일정 담당" width="10%" /><img src="art/B03.png" alt="陆川 · 개인 장부" title="陆川 · 개인 장부" width="10%" /><img src="art/B04.png" alt="安宁 · 알림 담당" title="安宁 · 알림 담당" width="10%" /><img src="art/B05.png" alt="林夏 · 계획 담당" title="林夏 · 계획 담당" width="10%" /><img src="art/B06.png" alt="温知秋 · 보고 검증" title="温知秋 · 보고 검증" width="10%" /><img src="art/B07.png" alt="苏禾 · 집필 보조" title="苏禾 · 집필 보조" width="10%" /><img src="art/B08.png" alt="江远 · 제작 책임자" title="江远 · 제작 책임자" width="10%" /><img src="art/B09.png" alt="宋漾 · 채널 편집" title="宋漾 · 채널 편집" width="10%" /><br />
<img src="art/B10.png" alt="程野 · 방송 진행" title="程野 · 방송 진행" width="10%" /><img src="art/B11.png" alt="沈墨 · 각색 편집장" title="沈墨 · 각색 편집장" width="10%" /><img src="art/B12.png" alt="唐绘 · 콘티 작가" title="唐绘 · 콘티 작가" width="10%" /><img src="art/B13.png" alt="叶知遥 · 영상 연출" title="叶知遥 · 영상 연출" width="10%" /><img src="art/B14.png" alt="顾游 · 게임 기획" title="顾游 · 게임 기획" width="10%" /><img src="art/B15.png" alt="周北辰 · 제품 책임자" title="周北辰 · 제품 책임자" width="10%" /><img src="art/B16.png" alt="陈思远 · 제안 담당" title="陈思远 · 제안 담당" width="10%" /><img src="art/B17.png" alt="方正 · 납품 검증" title="方正 · 납품 검증" width="10%" /><img src="art/B18.png" alt="沈砚 · 개발 배정" title="沈砚 · 개발 배정" width="10%" /><br />
<img src="art/B19.png" alt="许言 · 작업 접수" title="许言 · 작업 접수" width="10%" /><img src="art/B20.png" alt="夏晴 · 화면 개발" title="夏晴 · 화면 개발" width="10%" /><img src="art/B21.png" alt="韩磊 · 서버 개발" title="韩磊 · 서버 개발" width="10%" /><img src="art/B22.png" alt="严谨 · 독립 테스트" title="严谨 · 독립 테스트" width="10%" /><img src="art/B23.png" alt="赵安 · 배포 준비" title="赵安 · 배포 준비" width="10%" /><img src="art/B24.png" alt="抹茶 · 매장 총괄" title="抹茶 · 매장 총괄" width="10%" /><img src="art/B25.png" alt="桃桃 · 북점 상담" title="桃桃 · 북점 상담" width="10%" /><img src="art/B26.png" alt="岚姐 · 남점 상담" title="岚姐 · 남점 상담" width="10%" /><img src="art/B27.png" alt="钱静 · 장부 검증" title="钱静 · 장부 검증" width="10%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>ReAct 실습 · 다시 나타난 열쇠</h3>
<p>주인공이 건넨 열쇠가 다음 페이지에서도 손에 들려 있습니다. 탕후이가 찾은 두 소품 목록이 서로 다릅니다. 누구에게 어떤 답을 받아야 다시 그릴 수 있을까요?</p>
<p><a href="book/ko/05.md">5장 읽기 →</a> · <a href="plates/S19.md">10단계 흐름 보기 →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="art/ko-05-2.png"><img src="art/ko-05-2.png" alt="행동과 관찰 · 해당 컷만 내보내고 번호와 소품 상태를 기록한다." width="100%" /></a><br />
<a href="art/ko-05-3.png"><img src="art/ko-05-3.png" alt="자리 반납 · 표가 다르면 기준 버전을 묻고 그 쪽만 보류한다." width="100%" /></a><br />
<a href="art/ko-05-4.png"><img src="art/ko-05-4.png" alt="독립 검수 · 셋째 컷만 고치고 원전과 수정본을 대조한 뒤 제작 책임자가 확인한다." width="100%" /></a>
</td>
</tr>
</table>

## 초판 · 읽는 순서

각 단계마다 그림과 할 일, 확인 방법이 있습니다. N17은 펜 한 자루와 종이 여덟 장으로 시작할 수 있습니다.

| 학습 목표 | 목차 |
| --- | --- |
| **첫 팀 꾸리기** | [01 · 한 명부터 연결하기](book/ko/01.md)<br />[02 · 보고 체계 만들기](book/ko/02.md)<br />[03 · 역할과 작업 공간](book/ko/03.md) |
| **맡긴 일의 답 받기** | [04 · 메시지 하나에 경로 하나](book/ko/04.md)<br />[05 · 관찰에 따라 다음 행동 바꾸기](book/ko/05.md)<br />[06 · 둘에서 팀으로](book/ko/06.md) |
| **멈춘 지점부터 이어 가기** | [07 · 끊긴 곳에서 재개하기](book/ko/07.md)<br />[08 · 무엇을 기억할까](book/ko/08.md)<br />[09 · 첫 개발 요청 맡기기](book/ko/09.md)<br />[10 · 시작 전에 모델 고르기](book/ko/10.md) |
| **팀의 일하는 방식 개선하기** | [11 · 일곱 업무의 통과 조건](book/ko/11.md)<br />[12 · 반복 실수에서 배우기](book/ko/12.md)<br />[13 · 모두를 멈추지 않는 회의실](book/ko/13.md) |

## Nexus-OPC의 작동 방식

[Orca](https://github.com/stablyai/orca)에 27개 역할을 만들고 각각 별도의 기본 대화를 두었습니다. 각 에이전트는 [ReAct](https://arxiv.org/abs/2210.03629)에 따라 다음 행동을 정합니다. Python 스케줄러가 Orca CLI를 통해 업무를 배정하고 답변과 검토 결과를 원래 의뢰에 연결합니다.

PostgreSQL에 의뢰, 이벤트, 승인된 지식을 저장합니다. Redis는 작업을 깨우는 이벤트 ID만 전달합니다. 에이전트는 MCP를 통해 역할별 권한 범위에서 지식을 검색합니다.

[AstrBot](https://github.com/AstrBotDevs/AstrBot)이 위챗 메시지를 주고받습니다. [Three.js](https://threejs.org/)와 WebGL로 만든 가상 사무실은 로컬 게이트웨이에서 작업과 대화 상태를 받아 표시합니다.

### 확인한 기능과 남은 과제

2026년 12월 13일 기준으로 소규모 팀이 실제 대화에서 모의 의뢰를 시험했습니다. 일상 업무는 여전히 사람이 감독합니다.

| 확인한 내용 | 남은 작업 |
| --- | --- |
| 역할별 대화 27개를 구성하고 실행 환경 7종의 시작 연결을 확인했습니다. | 각 구성의 실제 모델 응답과 계정 및 도구 권한을 검증해야 합니다. |
| 모의 의뢰로 단계별 보고, 한 차례 수정, 프로세스 재시작 후 재개를 확인했습니다. | 일상 의뢰를 공용 큐에 넣고 동시 실행 한도를 적용해 실제 개발 건을 끝까지 처리해야 합니다. |
| 위챗 송수신, 대표의 답변 화면, 사무실 현황판을 각각 연결했습니다. | 한 의뢰의 위챗 최종 답변, 원래 질문 카드 상태, 현황판 결과가 일치하는지 확인해야 합니다. |
| 에이전트 네 명이 개별 대화로 개발 검토를 마쳤습니다. | 주최자 등록과 회의 전 실행 자원 확보를 연결해야 합니다. 그룹 새 주제 자동 생성에는 API 제약이 있습니다. |
| 역할별 지식 검색과 사람의 검토 및 철회를 확인했습니다. | 실제 업무에서 배운 내용을 검토에 올리고 채택 후 재작업이 줄었는지 측정해야 합니다. |

다음에는 되돌릴 수 있는 작은 변경 한 건을 골라 범위 확인, 배정, 독립 검토, 원래 요청자에게 보고하는 과정까지 점검합니다. 운영 관리와 재해 복구 개발은 보류 중입니다.

**오픈 소스 공개 계획**　시스템은 계속 개선하고 있으며 코드는 아직 비공개입니다. 공개 전 새 환경에서 설치와 실행을 검증해야 합니다. 공개 범위와 일정, 소프트웨어 라이선스는 따로 알리겠습니다. 책과 삽화에는 기존 [권리 안내](LICENSE)가 계속 적용됩니다.

## 감사의 글

저는 이 다섯 프로젝트를 기반으로 Nexus-OPC 시스템 전체를 구축했습니다. 개발과 유지보수에 힘써 주신 모든 분께 감사드립니다.

- [OpenAI Codex](https://openai.com/codex/)와 [Google Antigravity](https://antigravity.google/)를 사용해 아키텍처를 설계하고 코드를 작성하며 시스템을 디버깅합니다.
- [DeepSeek](https://www.deepseek.com/)은 에이전트가 실행 결과를 해석하고 다음 행동을 결정하는 데 필요한 추론을 담당합니다.
- [Orca](https://github.com/stablyai/orca)에서 27개 역할마다 별도의 대화를 마련해 에이전트끼리 업무를 배정하고 인계하며 결과를 보고할 수 있게 했습니다.
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)으로 팀을 위챗에 연결해 휴대폰에서 업무를 맡기고 질문에 답하며 결과를 받습니다.

## 도해와 참고 자료

설계도 83개와 사례 54개를 모았습니다. 초기 설계와 수정안의 중국어 표기를 유지했습니다. 역할과 업무 상황은 실습에 맞게 각색했습니다.

[도해 모음 보기](book/ko/map.md) · [참고 자료](book/ko/sources.md) · [변경 기록](CHANGELOG.md)

---

<h2 align="center">저자 응원하기</h2>

<p align="center">이 책이 도움이 되었다면 <a href="https://github.com/Ryuchen">Ryuchen</a>에게 커피 한 잔을 선물해 주세요.</p>

<table align="center">
<tr><th align="center">위챗페이</th><th align="center">알리페이</th></tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg" width="236" alt="Ryuchen · 위챗페이 후원 QR 코드" /></a></td>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg" width="236" alt="Ryuchen · 알리페이 후원 QR 코드" /></a></td>
</tr>
</table>

<p align="center"><sub>QR 코드를 누르면 원본이 열립니다. 후원은 자율입니다. 결제 전 받는 사람을 확인해 주세요. &nbsp;·&nbsp; <a href="https://github.com/Ryuchen/ImageBed/blob/sponsor/SPONSOR.md">후원 페이지 ↗</a></sub></p>

<p align="center"><sub>© 2026 Ryuchen · <a href="LICENSE">권리 안내</a><br />열람용이다. 법령 및 GitHub 약관이 허용하는 범위를 제외하고 전재, 각색, 번역 및 재배포에는 서면 허락이 필요하다.</sub></p>
