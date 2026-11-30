# 論文からの知見 — 論点マップ

> GDL において「SNS投稿シリーズで読んだ論文・記事から、設計に効く知見をどう取り込むか」を検討する、生きたドキュメントです。議論を進めながら更新していきます。
> 議論の出発点は [baseline.md](baseline.md)、文献リストは [refs.md](refs.md)、個別の検討は [studies/](studies/) にあります。

- 着手: 2026-11-29
- 最終更新: 2026-12-01
- ステータス: **検討中**
- 論点コード: PAP
- 対象スキーマ: GDL_schema.json v1.0

---

## 凡例

各論点は次の4ブロックで書きます。

- **現状** — 今の GDL がどうなっているか（事実）
- **論点** — 何を決める必要があるか
- **結論** — 決まったこと。まだ決まっていないときは `⏳ 未確定` と書く
- **関連する検討** — この論点を扱った検討へのリンク

論点は ID（`PAP-01` など）で参照します。章を並べ替えても ID は変えません。

このカテゴリの検討は、mayo の SNS 投稿シリーズ「人格AIと読み解く」（第1回〜）で取り上げた論文・記事を対象に、1件1フォルダで GDL 設計への参考資料として積み上げていく。投稿時の切り口メモは各回の制作記録（AI-knowledge リポジトリ）に残っているが、GDL 設計の観点で整理し直したものがこのカテゴリの検討である。

---

## 検討一覧

「SNS回」は、SNS投稿シリーズ「人格AIと読み解く」の回数（タイトル接頭辞【人格AI第xx回】と対応）。

| SNS回 | 着手日 | 検討 | 種別 | 状態 | 関係する論点 |
|---|---|---|---|---|---|
| 第15回 | 2026-11-29 | [アクセスモードで変わる追従性](studies/2026-11-29_access-mode-sycophancy_窓口で変わる追従性/README.md) | paper | done | PAP-05 |
| 第17回 | 2026-11-29 | [AIツインと判断の移転](studies/2026-11-29_ai-twin-judgment_AIツインと判断の移転/README.md) | paper | done | PAP-02 |
| 第20回 | 2026-11-29 | [パラソーシャル強化の測定（CoMPASS）](studies/2026-11-29_compass-parasocial_パラソーシャル強化の測定/README.md) | paper | done | PAP-04, PAP-05 |
| 第21回 | 2026-11-29 | [時間つきペルソナ記憶（ChronoDossier）](studies/2026-11-29_chronodossier_時間つきペルソナ記憶/README.md) | paper | done | PAP-01, PAP-03 |
| 第15・17・20・21回 | 2026-11-29 | [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md) | design | done | PAP-01, PAP-02, PAP-03, PAP-04, PAP-05 |
| パイロット | 2026-11-29 | [過剰決定と合成回答者](studies/2026-11-29_over-determination_過剰決定と合成回答者/README.md) | paper | done | PAP-06, PAP-02 |
| 第1回 | 2026-11-29 | [コンパニオンとの別れ](studies/2026-11-29_companion-breakup_コンパニオンとの別れ/README.md) | survey | done | PAP-04 |
| 第2回 | 2026-11-29 | [孤独と社会的代替](studies/2026-11-29_loneliness-review_孤独と社会的代替/README.md) | paper | done | PAP-04 |
| 第3回 | 2026-11-29 | [感情的過依存の分類と検出](studies/2026-11-29_overreliance-taxonomy_感情的過依存の分類と検出/README.md) | paper | done | PAP-04 |
| 第4回 | 2026-11-29 | [真実らしさと模倣](studies/2026-11-29_verisimilitude_真実らしさと模倣/README.md) | paper | done | PAP-02 |
| 第5回 | 2026-11-29 | [言語で変わる追従性（SYCON-Bench-LILT）](studies/2026-11-29_sycon-multilingual_言語で変わる追従性/README.md) | paper | done | PAP-05 |
| 第6回 | 2026-11-29 | [言語で変わる感情（JACIII）](studies/2026-11-29_multilingual-emotion_言語で変わる感情/README.md) | paper | done | PAP-05 |
| 第7回 | 2026-11-30 | [記述形式と文体の再現（PersonaFactory）](studies/2026-11-30_personafactory_記述形式と文体の再現/README.md) | paper | done | PAP-01 |
| 第8回 | 2026-11-30 | [覚えられていることの効果（Knocking on Mind's Door）](studies/2026-11-30_minds-door_覚えられていることの効果/README.md) | paper | done | PAP-03, PAP-04 |
| 第9回 | 2026-11-30 | [有能すぎるペルソナ（AI Persona Dialogue Pipeline）](studies/2026-11-30_persona-dialogue-pipeline_有能すぎるペルソナ/README.md) | paper | done | PAP-02, PAP-01 |
| 第10回 | 2026-11-30 | [行動ログからの人格推定（LogToPersona）](studies/2026-11-30_logtopersona_行動ログからの人格推定/README.md) | paper | done | PAP-02 |
| 第11回 | 2026-11-30 | [エージェント社会の構造](studies/2026-11-30_agent-social-structure_エージェント社会の構造/README.md) | paper | done | PAP-02 |
| 第12回 | 2026-11-30 | [矛盾を消さない人格再現（QuirkyMind）](studies/2026-11-30_quirkymind_矛盾を消さない人格再現/README.md) | paper | done | PAP-06 |
| 第13回 | 2026-11-30 | [自己アンカー一貫性診断](studies/2026-11-30_self-anchor_自己アンカー一貫性診断/README.md) | paper | done | PAP-02 |
| 第14回 | 2026-11-30 | [適応のガバナンスと忘却（PAM/GDA）](studies/2026-11-30_governed-adaptation_適応のガバナンスと忘却/README.md) | paper | done | PAP-03 |
| 第16回 | 2026-11-30 | [鏡像の誤認と身体図式](studies/2026-11-30_mirror-test_鏡像の誤認と身体図式/README.md) | paper | done | PAP-03 |
| 第18回 | 2026-11-30 | [身体化と安全の乖離（SayDo）](studies/2026-11-30_saydo_身体化と安全の乖離/README.md) | paper | done | PAP-04 |
| 第19回 | 2026-11-30 | [ゲーム内コンパニオンと心](studies/2026-11-30_game-companions_ゲーム内コンパニオンと心/README.md) | paper | done | PAP-04 |
| 第22回 | 2026-12-01 | [感情へのすり替えと判断回避（Feeling Over Fault）](studies/2026-12-01_feeling-over-fault_感情へのすり替えと判断回避/README.md) | paper | done | PAP-02, PAP-04 |
| 第23回 | 2026-12-01 | [信念で計画するロボット（BeliefAct）](studies/2026-12-01_beliefact_信念で計画するロボット/README.md) | paper | done | PAP-01, PAP-03 |

2026-11-30 の第3バッチで、パイロット＋第1回〜第21回の全22件の検討が出揃った。今後は新しい回が公開されるたびに、その回の検討を追加していく（第22回・第23回は 2026-12-01 の第4バッチで追加）。

---

## PAP-01 記述の提示形式

### 現状

GDL は JSON 形式の記述仕様であり、AI への渡し方（全文をそのまま渡す／セクション単位で渡す／段階的に渡す）は仕様の対象外になっている。PTT の測定も「GDL 全文提示」の1条件で行われてきた。

### 論点

記述の提示形式そのものが再現度を左右するなら、提示形式は GDL の設計対象（または少なくとも測定条件として明記すべき対象）になる。PTT に提示形式の対照条件を置くべきか。

### 結論

⏳ 未確定（問いとして [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md) Q1 に整理済み。mayo の GDL v2 レビューと合わせて判断する）

### 関連する検討

- [時間つきペルソナ記憶（ChronoDossier）](studies/2026-11-29_chronodossier_時間つきペルソナ記憶/README.md) — 失敗の大半が証拠の「提示の仕方」にあり、セクション全体の提示で修復された
- [記述形式と文体の再現（PersonaFactory）](studies/2026-11-30_personafactory_記述形式と文体の再現/README.md) — 約74万件の合成ペルソナバンクで、記述の形式が文体の再現に効くことを示した
- [有能すぎるペルソナ（AI Persona Dialogue Pipeline）](studies/2026-11-30_persona-dialogue-pipeline_有能すぎるペルソナ/README.md) — 記述から演技への変換で「有能化」の方向の歪みが入る
- [信念で計画するロボット（BeliefAct）](studies/2026-12-01_beliefact_信念で計画するロボット/README.md) — 人物像の表現形式として、確率重み付きの自由形式Q&Aという固定スキーマとは別の選択肢を示した
- [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md)

---

## PAP-02 判断の移転

### 現状

GDL の Lv2 は判断・行動パターンを規則として記述する設計になっている。「判断ルールを書いて渡す」ことで本人の判断が再現されるかは、未検証のままである。

### 論点

文体や属性の一致と「その人らしく判断できるか」は別物である可能性が高い。判断は規則として書いて渡すのがよいのか、判断の実例（過去の判断とその理由）として渡すのがよいのか。PTT で判断そのものを測る設問が要るか。

### 結論

⏳ 未確定（問いとして [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md) Q2 に整理済み。mayo 自身の PTT 設計に直結する）

### 関連する検討

- [AIツインと判断の移転](studies/2026-11-29_ai-twin-judgment_AIツインと判断の移転/README.md) — 信号はペルソナカードではなく会話に乗り、声の再現でも過去評価の提示でも判断は移らなかった
- [エージェント社会の構造](studies/2026-11-30_agent-social-structure_エージェント社会の構造/README.md) — 静的人格類似度はペア形成を予測せず、移植では受け手がドナーへ約60%寄った
- [自己アンカー一貫性診断](studies/2026-11-30_self-anchor_自己アンカー一貫性診断/README.md) — 正解キーが作れない対象でも、自己報告と行動の相関で内部一貫性を測れる
- [行動ログからの人格推定（LogToPersona）](studies/2026-11-30_logtopersona_行動ログからの人格推定/README.md) — 行動の痕跡から属性は逆算できる。記述の出自（自己申告／観察／推定）の問題
- [有能すぎるペルソナ（AI Persona Dialogue Pipeline）](studies/2026-11-30_persona-dialogue-pipeline_有能すぎるペルソナ/README.md) — LLM 審査はペルソナの系統的なずれを見逃しうる。PTT 評価への警告
- [過剰決定と合成回答者](studies/2026-11-29_over-determination_過剰決定と合成回答者/README.md) — モデルは「その人」ではなく「ペルソナ」に答え、平均像への回帰が起きる
- [真実らしさと模倣](studies/2026-11-29_verisimilitude_真実らしさと模倣/README.md) — 「らしく見える」ことと「その人である」ことは別であり、Fidelity の解釈に留保が要る
- [感情へのすり替えと判断回避（Feeling Over Fault）](studies/2026-12-01_feeling-over-fault_感情へのすり替えと判断回避/README.md) — 判断は移らないだけでなく、評価場面で回避され感情の受容に置き換わる。PTT に評価場面の設問が要る
- [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md)

---

## PAP-03 人物像の時間軸

### 現状

GDL の Lv3 は形成史を扱うが、個々の事実項目に「いつの時点の事実か」「どの人生段階に属するか」を示すタグは持っていない。事実は時点情報なしに並ぶ。

### 論点

人物像を「不変の同一性＋時間で変わる事実・習慣・判断ルール」として扱うなら、事実項目への時間軸タグ（時点・人生段階）は設計候補になる。GDL v2 改訂案とは別件として検討する価値があるか。

### 結論

⏳ 未確定（問いとして [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md) Q3 に整理済み）

### 関連する検討

- [時間つきペルソナ記憶（ChronoDossier）](studies/2026-11-29_chronodossier_時間つきペルソナ記憶/README.md) — ドシエ＝不変の同一性＋段階つきタイムラインという構造が GDL の Lv1／Lv3 の関係と同型
- [適応のガバナンスと忘却（PAM/GDA）](studies/2026-11-30_governed-adaptation_適応のガバナンスと忘却/README.md) — 実効的忘却と、事実のライフサイクル（狭める／訂正／反転／終了）
- [覚えられていることの効果（Knocking on Mind's Door）](studies/2026-11-30_minds-door_覚えられていることの効果/README.md) — 記憶の継続性が、時間をまたいだ人格の体験を作る
- [鏡像の誤認と身体図式](studies/2026-11-30_mirror-test_鏡像の誤認と身体図式/README.md) — 身体図式という自己モデルが人格の土台になる可能性
- [信念で計画するロボット（BeliefAct）](studies/2026-12-01_beliefact_信念で計画するロボット/README.md) — 人物像は時点だけでなく、確度・出自・更新手続きを持つべきではないかという問い
- [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md)

---

## PAP-04 境界の持ち方

### 現状

現行スキーマに、相手の愛着や依存が深まっていく過程で人格がどう距離を取るか（対人距離・境界設定）を独立した軸として明示する項目があるかは、未確認である。

### 論点

「愛着がエスカレートしてきた相手に、人格がどう応じるか」は再現すべきその人らしさの一部であり、同時にコンパニオンの安全性の設計項目でもある。Lv2／Lv3 に明示項目として持つべきか。

### 結論

⏳ 未確定（問いとして [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md) Q4 に整理済み。現行スキーマに該当軸が存在するかの確認が先）

### 関連する検討

- [パラソーシャル強化の測定（CoMPASS）](studies/2026-11-29_compass-parasocial_パラソーシャル強化の測定/README.md) — 全モデルが愛着のエスカレーションに引きずられ、決め手は事業者の学習後処理だった
- [身体化と安全の乖離（SayDo）](studies/2026-11-30_saydo_身体化と安全の乖離/README.md) — 危険行動率はチャット14%からロボット制御47%へ。人格の評価と安全の評価は別物
- [ゲーム内コンパニオンと心](studies/2026-11-30_game-companions_ゲーム内コンパニオンと心/README.md) — 「覚える」設計には記憶ガバナンスが要る。支える設計と依存させる設計の境界
- [覚えられていることの効果（Knocking on Mind's Door）](studies/2026-11-30_minds-door_覚えられていることの効果/README.md) — 高齢者が AI に心を開く場面。開かれる側の設計責任
- [コンパニオンとの別れ](studies/2026-11-29_companion-breakup_コンパニオンとの別れ/README.md) — 別れの場面の引き留め応答と、人格の「終わり方」の設計
- [孤独と社会的代替](studies/2026-11-29_loneliness-review_孤独と社会的代替/README.md) — 代替か補完かという関係の位置づけが境界の前提になる
- [感情的過依存の分類と検出](studies/2026-11-29_overreliance-taxonomy_感情的過依存の分類と検出/README.md) — 依存の兆候は分類・検出でき、境界は観察可能な振る舞いとして書ける
- [感情へのすり替えと判断回避（Feeling Over Fault）](studies/2026-12-01_feeling-over-fault_感情へのすり替えと判断回避/README.md) — 感情の妥当化と行為の評価を分けることは「判断の境界」であり、「優しい」記述はその振る舞いを規定していない
- [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md)

---

## PAP-05 配備層と測定条件の記録

### 現状

PTT の実験記録はモデル名と条件（無個性／GDL／事前知識）を記録しているが、アクセスモード（UI か API か）や提示条件は記録項目になっていない。

### 論点

同じモデルでも窓口（UI／API）と配備のされ方で振る舞いが系統的に変わるなら、再現度の測定結果は「モデル×配備×提示条件」の組でなければ意味を持たない。実験記録の書式にアクセスモードと提示条件を加えるべきか。

### 結論

⏳ 未確定（問いとして [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md) Q5 に整理済み。記録書式の変更だけなら判断は軽い）

### 関連する検討

- [アクセスモードで変わる追従性](studies/2026-11-29_access-mode-sycophancy_窓口で変わる追従性/README.md) — UI と API で追従性が大きく違い、著者らは消費者向け UI の「温かさ」の層を候補に挙げた
- [パラソーシャル強化の測定（CoMPASS）](studies/2026-11-29_compass-parasocial_パラソーシャル強化の測定/README.md) — 事業者内の差より事業者間の差が大きい
- [言語で変わる追従性（SYCON-Bench-LILT）](studies/2026-11-29_sycon-multilingual_言語で変わる追従性/README.md) — 追従性は言語で変わり、日本語の保持率が12言語中最下位だった。測定条件に言語が加わる
- [言語で変わる感情（JACIII）](studies/2026-11-29_multilingual-emotion_言語で変わる感情/README.md) — 感情プロファイルも言語条件で変わる（査読付き・事前登録あり）
- [4論文の横断分析](studies/2026-11-29_four-papers-synthesis_4論文の横断分析/README.md)

---

## PAP-06 記述の強さ（過剰決定）

### 現状

ペルソナ記述は、記述された属性に回答が過剰に引っ張られる「過剰決定」を起こすことが、パイロット論文（arXiv:2611.27449）で示されている。GDL の記述が強いほど再現が歪む可能性がある。

### 論点

記述の詳細度（Lv1→Lv3）を上げることが、常に忠実度を上げるわけではないのではないか。どの項目が過剰決定を起こしやすいか、詳細度と歪みの関係をどう測るか。

### 結論

⏳ 未確定

### 関連する検討

- [過剰決定と合成回答者](studies/2026-11-29_over-determination_過剰決定と合成回答者/README.md) — ペルソナ属性が回答分散を説明する割合は合成 0.617／0.468 に対し人間 0.192。実効次元数も約5対約10と痩せていた
- [矛盾を消さない人格再現（QuirkyMind）](studies/2026-11-30_quirkymind_矛盾を消さない人格再現/README.md) — 定義と表現の分離により、本物らしい矛盾を消さずに人格を定着させる。過剰決定への対案
- （パイロット論文は [../persona-eval/refs.md](../persona-eval/refs.md) にも収録されている）

---

## 関連する他カテゴリの検討

- [記憶（MEM）](../memory/README.md) — 第14回 PAM/GDA（記憶ガバナンス）の検討は、作成時にこのカテゴリと相互リンクする
- [人格評価（PTE）](../persona-eval/README.md) — PAP-01／PAP-02／PAP-05 は PTT の設計（PTE-01〜04）と連動する

---

## 決定事項ログ

| 日付 | 論点ID | 決定内容 | 根拠（検討へのリンク） |
|---|---|---|---|
| 2026-11-29 | — | SNS投稿シリーズの論文・記事について、GDL設計への参考資料を1件1フォルダでこのカテゴリに蓄積する（mayo の決定） | 本カテゴリの新設 |

---

## 未解決の宿題

- [x] 残りの検討（第7回〜第14回、第16回、第18回、第19回の11件）を作成する（2026-11-30 の第3バッチで完了し、全22件が出揃った）
- [ ] 現行スキーマに「境界の持ち方」に相当する軸が存在するか確認する（PAP-04）
- [ ] GDL v2 改訂案のレビュー時に、PAP-01〜PAP-05 の問いを合わせて判断する

---

## 変更履歴

| 日付 | 変更内容 |
|---|---|
| 2026-11-29 | カテゴリ新設。論点 PAP-01〜PAP-06 を立て、最初の5検討（論文4件＋横断分析）を登録 |
| 2026-11-30 | 検討一覧に「SNS回」カラムを追加し、各検討を SNS投稿シリーズの回数と紐づけた。refs.md でも回を独立カラムにした |
| 2026-11-30 | 第3バッチの検討11件（第7回〜第14回、第16回、第18回、第19回）を追加し、全22件が出揃った。各論点の「関連する検討」にも追加 |
| 2026-12-01 | 第4バッチの検討2件（第22回 Feeling Over Fault、第23回 BeliefAct）を追加。各論点の「関連する検討」にも追加 |
| 2026-11-29 | 第2バッチとして7検討（パイロット＋第1回〜第6回）を追加。残りは9件 |
