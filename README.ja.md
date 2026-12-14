<h1 align="center"><img src="art/B01.png" alt="" width="48" valign="middle" /> Nexus-OPC</h1>

<p align="center"><samp>第 2 版 · 全 22 章 · 97 の手順 · 付録 4 編</samp><br /><sub><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a></sub></p>

<h2 align="center">ひとりの会社と 27 人の AI</h2>

<p align="center">Ryuchen による図解ガイド。最初の依頼から第三者の確認までを追い、誰に何を任せ、どこで自分が決めるかを学びます。</p>

<h3 align="center"><a href="reading/ja/README.md"><ins>第 2 版を読む →</ins></a> &nbsp;·&nbsp; <a href="reading/ja/Nexus-OPC.pdf">PDF</a> &nbsp;·&nbsp; <a href="book/ja/case.md"><ins>紙で N17 を試す →</ins></a></h3>

<p align="center"><a href="reading/ja/README.md"><img src="art/studio.png" alt="夜のスタジオで、経営者と AI の仲間が一枚のオレンジ色の依頼票を追う" width="960" /></a></p>

> **開発継続中**　今後、Nexus-OPC のソースコードをオープンソースとして公開します。現在、このリポジトリでは図解書を公開しています。

## はじめに · なぜ ReAct なのか

ある日、スマホに受付番号が届いたきり、返事がありませんでした。調べてみると、担当者は自分のチャットに回答を書いていました。受付だけを確認するテストなら合格です。でも、私が待っていたのはその回答でした。

一人で会社を営むと、すべてのチャットを見回る時間はありません。そこで ReAct（Reasoning + Acting）を採用しました。各担当が確かめることを決め、行動し、結果を観察して次の一手を選びます。送信記録で分かるのは送ったことまで。元の質問に対応する返事が届いて、引き継ぎが完了します。

### Nexus-OPC が観察結果を次の行動に結びつける仕組み

各担当はツールの結果を読んで次の行動を変えます。担当をまたぐときは、調整役が返答と証拠を元の依頼にひも付けます。観察は全員が行い、提出物の検証は別の担当が受け持ちます。

![N17 で目標と初稿を比較。右が Open のままなら一回修正。証拠不足なら待機し、一致したら独立確認へ。](art/ja-react.png)

**1 · 先に合格条件を決める**　練習用の依頼 N17 には Open が二つあります。左の請求書はそのまま、右の領収書だけを View receipt に変えます。夏晴は作業前から、両方が写った画面を提出する必要があると分かります。

**2 · 結果に応じて次の手を選ぶ**　書き出しは成功しても、初稿の右は Open のままです。これが観察結果です。各担当が自分の作業結果を確かめます。夏晴は右だけを直して再提出し、严谨が元の条件と照合します。再び不合格なら人に判断を委ねます。公開には別途承認が必要です。

**3 · 証拠が足りなければ元の依頼で待つ**　左しか写っていなければ、右が誤っているかは判断できません。足りない証拠を記録し、待つ間は実行枠を空けます。返信が届いたら依頼番号、版、元のメッセージを照合し、一致したときだけ再開します。再起動後は台帳と受信箱を確認して二重依頼を防ぎます。

推論と行動を交互に行い、観察に応じて計画を変えるのが ReAct の核です。依頼の追跡、独立確認、修正一回の上限はこのチームで加えたルールです。一部の手順を模擬試験と限定的な内部試験で確認しました。日常業務は人が監督します。

[ReAct 原論文](https://arxiv.org/abs/2210.03629) · [判断の流れ](plates/H72.md) · [引き継ぎ事例](plates/S19.md)

## 第 2 版を読む

[2 店舗で行った 5 回のサポート試験。SWD74 から SWD78 まで、検証の根拠とトークン使用量をたどります。](reading/ja/22.md)

[00](reading/ja/00.md) · [01](reading/ja/01.md) · [06](reading/ja/06.md) · [14](reading/ja/14.md) · [18](reading/ja/18.md) · [21](reading/ja/21.md) · [22](reading/ja/22.md) · [A](reading/ja/A.md) · [D](reading/ja/D.md) · [目次](reading/ja/README.md)

## 三つの場面から読む

<table>
<tr>
<td width="48%" valign="middle">
<h3>確認が済めば公開できる？</h3>
<p>N17 のメモ 8 枚を混ぜます。経営者が承認した記録から、严谨が確認した画像を特定できますか。承認記録のコピーを一枚加えて、もう一度試してみましょう。</p>
<p><a href="book/ja/case.md">8 枚のメモを追う →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/ja/case.md"><img src="art/review.png" alt="作成者と確認者が二つの案を見比べる" width="100%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>一つの場面から三つの作品へ</h3>
<p>沈墨が絵コンテ、映像、ゲームの担当者に同じ場面を渡します。二案は合格。版番号が抜けた一案だけを差し戻します。</p>
<p><a href="book/ja/team.md">27 人の役割を見る →</a> · <a href="book/ja/06.md">分担を見る →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="book/ja/team.md"><img src="art/B01.png" alt="顾衡 · 総合窓口" title="顾衡 · 総合窓口" width="10%" /><img src="art/B02.png" alt="许小满 · 日程担当" title="许小满 · 日程担当" width="10%" /><img src="art/B03.png" alt="陆川 · 個人出納" title="陆川 · 個人出納" width="10%" /><img src="art/B04.png" alt="安宁 · リマインダー担当" title="安宁 · リマインダー担当" width="10%" /><img src="art/B05.png" alt="林夏 · 習慣記録" title="林夏 · 習慣記録" width="10%" /><img src="art/B06.png" alt="温知秋 · 報告の照合" title="温知秋 · 報告の照合" width="10%" /><img src="art/B07.png" alt="苏禾 · 執筆補助" title="苏禾 · 執筆補助" width="10%" /><img src="art/B08.png" alt="江远 · 制作責任者" title="江远 · 制作責任者" width="10%" /><img src="art/B09.png" alt="宋漾 · 配信担当" title="宋漾 · 配信担当" width="10%" /><br />
<img src="art/B10.png" alt="程野 · 番組進行" title="程野 · 番組進行" width="10%" /><img src="art/B11.png" alt="沈墨 · 翻案編集長" title="沈墨 · 翻案編集長" width="10%" /><img src="art/B12.png" alt="唐绘 · 絵コンテ担当" title="唐绘 · 絵コンテ担当" width="10%" /><img src="art/B13.png" alt="叶知遥 · 映像演出" title="叶知遥 · 映像演出" width="10%" /><img src="art/B14.png" alt="顾游 · ゲーム設計" title="顾游 · ゲーム設計" width="10%" /><img src="art/B15.png" alt="周北辰 · 製品責任者" title="周北辰 · 製品責任者" width="10%" /><img src="art/B16.png" alt="陈思远 · 提案担当" title="陈思远 · 提案担当" width="10%" /><img src="art/B17.png" alt="方正 · 納品検証" title="方正 · 納品検証" width="10%" /><img src="art/B18.png" alt="沈砚 · 開発指揮" title="沈砚 · 開発指揮" width="10%" /><br />
<img src="art/B19.png" alt="许言 · 依頼受付" title="许言 · 依頼受付" width="10%" /><img src="art/B20.png" alt="夏晴 · 画面実装" title="夏晴 · 画面実装" width="10%" /><img src="art/B21.png" alt="韩磊 · サービス実装" title="韩磊 · サービス実装" width="10%" /><img src="art/B22.png" alt="严谨 · 独立テスト" title="严谨 · 独立テスト" width="10%" /><img src="art/B23.png" alt="赵安 · 公開準備" title="赵安 · 公開準備" width="10%" /><img src="art/B24.png" alt="抹茶 · 店舗統括" title="抹茶 · 店舗統括" width="10%" /><img src="art/B25.png" alt="桃桃 · 北店窓口" title="桃桃 · 北店窓口" width="10%" /><img src="art/B26.png" alt="岚姐 · 南店窓口" title="岚姐 · 南店窓口" width="10%" /><img src="art/B27.png" alt="钱静 · 帳簿照合" title="钱静 · 帳簿照合" width="10%" /></a>
</td>
</tr>
<tr>
<td width="48%" valign="middle">
<h3>ReAct の実践 · 手放したはずの鍵</h3>
<p>前のページで渡した鍵が、次のページでも主人公の手にあります。唐绘が見つけた二つの小道具表は食い違っています。誰に何を聞けば作業に戻れるでしょうか。</p>
<p><a href="book/ja/05.md">第 5 章を読む →</a> · <a href="plates/S19.md">図で 10 手順を追う →</a></p>
</td>
<td width="52%" align="center" valign="middle">
<a href="art/ja-05-2.png"><img src="art/ja-05-2.png" alt="行動と観察 · 対象のコマだけを書き出し、番号と道具を記す。" width="100%" /></a><br />
<a href="art/ja-05-3.png"><img src="art/ja-05-3.png" alt="席を空ける · 表が食い違ったら正本を尋ね、このページを保留する。" width="100%" /></a><br />
<a href="art/ja-05-4.png"><img src="art/ja-05-4.png" alt="独立検証 · 三コマ目だけ直し、原作と修正版を照合して制作責任者に返す。" width="100%" /></a>
</td>
</tr>
</table>

## 初版 · 読み進め方

各手順に図、実践課題、確認方法があります。N17 はペンと紙切れ 8 枚で試せます。

| 取り組むこと | 目次 |
| --- | --- |
| **最初のチームをつくる** | [01 · 一人を動かす](book/ja/01.md)<br />[02 · 報告の木を作る](book/ja/02.md)<br />[03 · 役割を作業場に置く](book/ja/03.md) |
| **依頼から返信までを追う** | [04 · 一通に一経路](book/ja/04.md)<br />[05 · 観察で次の行動を変える](book/ja/05.md)<br />[06 · 二人から全員へ](book/ja/06.md) |
| **中断しても仕事を引き継ぐ** | [07 · 切断後の再開](book/ja/07.md)<br />[08 · 何を記憶するか](book/ja/08.md)<br />[09 · 初めての開発依頼](book/ja/09.md)<br />[10 · 着手前にモデルを選ぶ](book/ja/10.md) |
| **チームの働き方を見直す** | [11 · 七つの業務試験](book/ja/11.md)<br />[12 · 繰り返す間違いから学ぶ](book/ja/12.md)<br />[13 · 全員を止めない会議室](book/ja/13.md) |

## Nexus-OPC の仕組み

[Orca](https://github.com/stablyai/orca) 上に 27 の役割を設け、それぞれに専用のメインチャットを割り当てました。各担当は [ReAct](https://arxiv.org/abs/2210.03629) に沿って次の行動を選びます。Python のスケジューラが Orca CLI を介して依頼を振り分け、回答や検証結果を元の依頼に結びつけます。

PostgreSQL に依頼、イベント、承認済みの知識を保存します。Redis が運ぶのは処理を再開するためのイベント ID だけです。各担当は MCP 経由で、権限の範囲内の知識を検索します。

WeChat の送受信には [AstrBot](https://github.com/AstrBotDevs/AstrBot) を使います。[Three.js](https://threejs.org/) と WebGL で描く仮想オフィスには、ローカルゲートウェイから受け取ったタスクと会話の状態を表示します。

### 確認できたことと残る課題

2026 年 12 月 13 日現在、少人数で実際のチャットに模擬依頼を流して検証しています。日常業務は引き続き人が監督します。

| 確認済み | 残る課題 |
| --- | --- |
| 27 の役割に個別の会話があり、7 種の実行環境で起動時の接続を確認。 | 各構成でモデルの応答、アカウントとツールの権限を確認。 |
| 模擬依頼で段階的な報告、一度の差し戻し、プロセス再起動後の再開を確認。 | 日常の依頼を共通キューに通し、同時実行数を制限して実案件を一件完了させる。 |
| WeChat の送受信、経営者の回答画面、オフィスの表示を個別に実装。 | 同じ依頼で WeChat の最終返信、元の質問カード、画面の状態が一致するか確かめる。 |
| 4 人が個別チャットで開発レビューを完了。 | 開催の登録と事前の実行枠確保を接続。グループ内での新規トピック自動作成には API の制約が残る。 |
| 役割に応じた検索、人による審査、登録済み知識の撤回を確認。 | 実案件の教訓を審査に回し、採用後に手戻りが減るか測定。 |

次は元に戻せる小さな変更を一件選び、範囲の確認から担当の割り当て、独立した検証、依頼者への報告までを追います。運用管理と災害復旧の開発は保留中です。

**オープンソース化の予定**　システムは現在も改良中で、コードはまだ非公開です。公開前に新しい環境でのインストールと動作を確認する必要があります。公開範囲、時期、ソフトウェアライセンスは別途お知らせします。本文と挿絵には引き続き現行の[権利表記](LICENSE)が適用されます。

## 謝辞

私はこの五つのプロジェクトを土台に、Nexus-OPC のシステム全体を構築しました。開発と保守に携わるすべての方に感謝します。

- [OpenAI Codex](https://openai.com/codex/) と [Google Antigravity](https://antigravity.google/) を使って、設計を練り、コードを書き、システムをデバッグしています。
- [DeepSeek](https://www.deepseek.com/) がエージェントの推論を支え、実行結果に応じて次の行動を選べるようにしています。
- [Orca](https://github.com/stablyai/orca) で 27 の役割ごとに専用の会話を用意し、仕事の割り当て、引き継ぎ、報告ができるようにしました。
- [AstrBot](https://github.com/AstrBotDevs/AstrBot) でチームと WeChat をつなぎ、スマートフォンから仕事を依頼し、質問に答え、結果を受け取っています。

## 図録と資料

図録には設計図 83 点と事例 54 件を収録。初期案と改訂案を中国語の表記で残しました。役割と業務内容は演習用に再構成しています。

[図録を開く](book/ja/map.md) · [出典](book/ja/sources.md) · [更新履歴](CHANGELOG.md)

---

<h2 align="center">著者を応援する</h2>

<p align="center">この本が役に立ったら、<a href="https://github.com/Ryuchen">Ryuchen</a> にコーヒーを一杯おごっていただけるとうれしいです。</p>

<table align="center">
<tr><th align="center">WeChat Pay（微信支付）</th><th align="center">Alipay（支付宝）</th></tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/wechat.jpg" width="236" alt="Ryuchen · WeChat Pay（微信支付） 支援用 QR コード" /></a></td>
<td align="center"><a href="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg"><img src="https://raw.githubusercontent.com/Ryuchen/ImageBed/sponsor/alipay.jpg" width="236" alt="Ryuchen · Alipay（支付宝） 支援用 QR コード" /></a></td>
</tr>
</table>

<p align="center"><sub>コードをタップすると原寸で表示されます。支援は任意です。お支払い前に送金先をご確認ください。 &nbsp;·&nbsp; <a href="https://github.com/Ryuchen/ImageBed/blob/sponsor/SPONSOR.md">支援ページ ↗</a></sub></p>

<p align="center"><sub>© 2026 Ryuchen · <a href="LICENSE">権利表記</a><br />閲覧用。法令および GitHub の規約で認められる範囲を除き、転載、翻案、翻訳、再配布には書面の許可が必要。</sub></p>
