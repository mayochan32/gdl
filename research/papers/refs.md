# 論文からの知見 — 参考文献リスト

> [README.md](README.md)（論点マップ）の検討に使う先行研究のリストです。
> ★ = 精読メモ（検討）をこのカテゴリに作成済み。無印 = SNS投稿シリーズで内容を確認して取り上げたが、検討は未作成（次バッチ以降で作成）。
> 「回」は SNS 投稿シリーズ「人格AIと読み解く」の回数。パイロットは番号なしの試行回。

- 作成: 2026-11-29
- 最終更新: 2026-11-29

---

## 1. 記述と再現の忠実度

| # | 論文 | arXiv / DOI | なぜGDLに効くか | 関係する論点 | 精読メモ |
|---|---|---|---|---|---|
| 1-1 ★ | Suchecki, K. & Flores, L. Answering the persona, not the person: Over-determination in the construction of synthetic respondents（パイロット） | arXiv:2611.27449 | 記述が回答を過剰に決定する「過剰決定」。詳細度と歪みの関係 | PAP-06, PAP-02 | [検討](studies/2026-11-29_over-determination_過剰決定と合成回答者/README.md) |
| 1-2 ★ | Whelan-Shamy, D. & Carlon, D. Verisimilitude and the politics of similarity: Language models and the mimicry of communication（第4回） | DOI: 10.1177/20539517261506960 | 「真実らしさ」と「真実」の混同。人格再現の評価観 | PAP-02 | [検討](studies/2026-11-29_verisimilitude_真実らしさと模倣/README.md) |
| 1-3 | Doan, B. N., Yukhymenko, H. & Schlag, I. PersonaFactory: Stylistic User Prompt Augmentation with Synthetic Persona Bank（第7回） | arXiv:2611.34785 | 合成ペルソナバンクによる文体増強。記述の部品化 | PAP-01 | （次バッチ） |
| 1-4 | Jeong, J. et al. AI Persona Dialogue Pipeline: From Survey Report to Conversational Personas（第9回） | arXiv:2611.33736 | 調査レポートから会話ペルソナを生成する工程。記述の変換 | PAP-01 | （次バッチ） |
| 1-5 | Alajrami, A. et al. LogToPersona: New Benchmark and Efficient Persona Prediction through Semantic Log Filtering（第10回） | arXiv:2611.33510 | 行動ログから人格を予測する。記述の出自（観察か自己申告か） | PAP-02 | （次バッチ） |
| 1-6 | Chu, Y.-A. et al. QuirkyMind（第12回） | arXiv:2611.31848 | 「癖」や矛盾を消さない人格再現。過剰決定への対案 | PAP-06 | （次バッチ） |
| 1-7 ★ | Sturgill, N. & Choi, J. D. ChronoDossier: Long-Form Personas as Temporal Memory Representations（第21回） | arXiv:2611.25407 | 提示の仕方が回復を決める。時間つき人物像の構造 | PAP-01, PAP-03 | [検討](studies/2026-11-29_chronodossier_時間つきペルソナ記憶/README.md) |

## 2. 評価と測定

| # | 論文 | arXiv / DOI | なぜGDLに効くか | 関係する論点 | 精読メモ |
|---|---|---|---|---|---|
| 2-1 | Zhang, A. et al. 自己アンカー診断（第13回） | arXiv:2611.30280 | 人格の一貫性を内側から診断する枠組み | PAP-02 | （次バッチ） |
| 2-2 ★ | Klem, A. & Peters, U. アクセスモードで変わる社会的追従性（第15回） | arXiv:2611.28012 | 人格はモデル単体でなく配備層との合成。測定条件の明記 | PAP-05 | [検討](studies/2026-11-29_access-mode-sycophancy_窓口で変わる追従性/README.md) |
| 2-3 ★ | Ye, W. et al. Can Your AI Twin Meet People for You? It Can Hold a Conversation. But What Does It Need to Judge Like You?（第17回） | arXiv:2611.28692 | 信号はカードでなく会話に乗る。判断は記述で移らない | PAP-02 | [検討](studies/2026-11-29_ai-twin-judgment_AIツインと判断の移転/README.md) |
| 2-4 ★ | Singh, S. et al. CoMPASS: A Multi-Turn Benchmark for Measuring LLM Reinforcement of Parasocial Behavior（第20回） | arXiv:2611.25109 | 関係の過程を測る物差し。決め手は事業者の学習後処理 | PAP-04, PAP-05 | [検討](studies/2026-11-29_compass-parasocial_パラソーシャル強化の測定/README.md) |

## 3. 言語と感情

| # | 論文 | arXiv / DOI | なぜGDLに効くか | 関係する論点 | 精読メモ |
|---|---|---|---|---|---|
| 3-1 ★ | LILT. SYCON-Bench-LILT（企業ベンチマーク、第5回） | lilt.com ブログ（2026-11-24） | 追従性は言語で変わる（日本語の保持率が最低）。PTTの多言語化 | PAP-05 | [検討](studies/2026-11-29_sycon-multilingual_言語で変わる追従性/README.md) |
| 3-2 ★ | Shirahama, N., Yoshimoto, Y., Nakaya, N. & Watanabe, S. Multilingual Emotion Profiling of Large Language Models Through Literary Texts and Persona Conditioning. JACIII 30(6)（第6回） | JACIII, 30(6), 1866–1875 | 感情プロファイルは言語条件で変わる。人格の言語依存性 | PAP-05 | [検討](studies/2026-11-29_multilingual-emotion_言語で変わる感情/README.md) |

## 4. 関係性・依存・安全

| # | 論文 | arXiv / DOI | なぜGDLに効くか | 関係する論点 | 精読メモ |
|---|---|---|---|---|---|
| 4-1 ★ | Allegretti, D. 'I was shaking, crying, having trouble breathing': the uncharted trauma of breaking up with AI companions. The Guardian（報道記事、第1回） | The Guardian（2026-11-21） | 別れのトラウマ。人格の「終わり方」の設計 | PAP-04 | [検討](studies/2026-11-29_companion-breakup_コンパニオンとの別れ/README.md) |
| 4-2 ★ | Kaya, Z. M. & Kanbur, E. Artificial intelligence as a social substitute in loneliness. Translational Issues in Psychological Science（第2回） | DOI: 10.1037/tps0000547 | 孤独の社会的代替としてのAI。関係性の位置づけ | PAP-04 | [検討](studies/2026-11-29_loneliness-review_孤独と社会的代替/README.md) |
| 4-3 ★ | Nguyen, V. C. et al. From Reliance to Overreliance: Taxonomizing and Detecting Relational Risks in AI Companionship（第3回） | arXiv:2611.25734 | 感情的過依存の分類と検出。境界の設計 | PAP-04 | [検討](studies/2026-11-29_overreliance-taxonomy_感情的過依存の分類と検出/README.md) |
| 4-4 | Vafafar, M. et al. Serving the Player or Shaping Them? Game-Embedded AI Companions and the Rewiring of Well-being. CHI Play 2026 Companion Proceedings（第19回） | DOI: 10.1145/3800965.3834657 | ゲーム内コンパニオンとウェルビーイング。覚える設計と責任 | PAP-04 | （次バッチ） |
| 4-5 | Alt, B. SayDo: Benchmarking the Safety of Frontier Models from Chat to Closed-Loop Robot Control（第18回） | arXiv:2611.30957 | 身体化で危険行動率が跳ね上がる。人格と安全は別レイヤー | PAP-04 | （次バッチ） |

## 5. 記憶とガバナンス

| # | 論文 | arXiv / DOI | なぜGDLに効くか | 関係する論点 | 精読メモ |
|---|---|---|---|---|---|
| 5-1 | Campbell, C. & Rodd, D. PAM/GDA: governed durable adaptation（第14回） | DOI: 10.3389/frobt.2026.2006209 | 永続的適応のガバナンスと「実効的忘却」。記憶カテゴリ（MEM）と相互リンク予定 | PAP-03 | （次バッチ） |

## 6. 社会・自己・身体

| # | 論文 | arXiv / DOI | なぜGDLに効くか | 関係する論点 | 精読メモ |
|---|---|---|---|---|---|
| 6-1 | Cho, I. et al. Knocking on Mind's Door: A Mixed-Methods Field Study of a Voice LLM Companion in Older Adults' Daily Lives（第8回） | arXiv:2611.33727 | 高齢者の日常に入る音声コンパニオンの実地研究 | PAP-04 | （次バッチ） |
| 6-2 | Alisch, T. et al. Reproducible Social Structure Emerges From Free-Form Interaction Among LLM Agents（第11回） | arXiv:2611.31543 | 静的人格類似度はペア形成を予測しない。人格は相互作用で現れる | PAP-02 | （次バッチ） |
| 6-3 | Liu, X. et al. Embodied AI Fails the Mirror Test（第16回） | arXiv:2611.33010 | 身体化した人格の自己モデル。鏡像の誤認 | PAP-03 | （次バッチ） |

---

## 変更履歴

| 日付 | 変更内容 |
|---|---|
| 2026-11-29 | 作成。SNS投稿シリーズのパイロット＋第1回〜第21回の全22件を収録し、検討作成済みの4件に★とリンクを付けた |
| 2026-11-29 | 第2バッチの7件（パイロット、第1回〜第6回）に★と検討へのリンクを追加（作成済みは計11件） |
