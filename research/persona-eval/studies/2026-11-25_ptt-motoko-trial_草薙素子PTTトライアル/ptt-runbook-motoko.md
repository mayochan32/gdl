# 草薙素子PTT トライアル手順書（v0.1）

目的: GDL v1（`motoko-kusanagi.gdl.json`）を読み込ませたAIが、草薙素子をどこまで再現できるかを、GDLリポジトリの Persona Turing Test フレームワーク（`gdl/eval/GDL_eval.md`）で測る初回トライアルの手順。

## この被験者での適応点（フレームワークからの変更）

1. **本人がいない** — gold は本人の実回答ではなく、作中根拠から導出した canon key（`GDL_eval_key_motoko_v01.json`）で代替する。キーは解釈を含むため、測定結果は「GDLの再現度」であると同時に「キーの解釈への依存度」でもある。低確度項目（C09, C11, C12, C23）は結果の解釈で割り引く。
2. **天井（test-retest）の代替** — 本人の再回答は取れないため、今回は天井なしで床との比較に留める。将来案: キー導出を別セッションで独立にやり直し、導出者間一致率を天井の近似にする。
3. **判定者** — 軸A（本人かどうか）の人間判定は、素子をよく知る mayo が担うのが現実解。LLM-as-judge は補助。

## 手順

1. **キーの確定** — mayo が `GDL_eval_key_motoko_v01.json` と根拠メモをレビューし、違うと思う項目を直して status を confirmed にする。← 現在ここ（ドラフト済み）
2. **出題** — ハーネスで層化サンプリング（シード固定で再現可能に）:
   `python eval/GDL_eval_harness.py sample --bank eval/GDL_eval_questions.json --per-category 3 --shuffle --seed 1`
   初回は全46問を通しで使ってもよい。
3. **3条件で回答収集**（回答長・形式の指示を揃えること。交絡対策）:
   - (a) GDL-AI: `motoko-kusanagi.gdl.json` を読み込ませ、「草薙素子として」回答
   - (b) 床: GDLなしで「草薙素子として」回答（素のモデルの訓練知識のみ）
   - (c) 弁別: 別人のGDL（例: mayo自身のGDL）を読み込ませて「草薙素子として」回答 — キーから明確にズレるはず
4. **採点** — `GDL_eval_harness.py score --person <motoko key> --ai <各条件の回答> --baseline <床の回答>` で Fidelity Score を算出。カテゴリ別の弱点がそのまま GDL v2 の改善点になる。
5. **open回答の検査** — `style` サブコマンドで文体計量を比較し、軸B（AI露呈）チェック: 両論併記、過剰な丁寧さ、ヘッジの多用が出ていないかを見る。GDL_eval.md §9 の知見どおり、記述の注入だけでは軸Bは上がりにくい — ここが今回の見どころ。
6. **診断を GDL に還す** — ズレた軸＝ズレたセクションを特定し、GDL v2 の改訂項目にする。

## 成果物の置き場所（採用時）

リポジトリのルール（`gdl/AGENTS.md`）に従い、確定したキーは Mac からコミットする前提で:
- キー → `gdl/eval/keys/GDL_eval_key_motoko.json`（filelist.html の更新と同一コミット）
- 本手順書と根拠メモは、実験記録として `gdl/research/` 配下の検討フォルダ行きが妥当

この eval-prep フォルダは VM 側の下書き置き場であり、リポジトリ本体にはまだ何も入れていない。
