# タスクシート（白紙・AI-GM用）

TaskCraft TRPG ベーシックルール用。AI-GMはタスク設計時にこの雛形を埋め、進捗・品質・残り回数はセッション側の記録で管理する（シート自体は書き換えない）。公開範囲は原則 vis=all。工程表としてプレイヤーに見せてよい。ルールは @rule.task.elements、@rule.task.progress、@rule.task.progress_result を参照する。

```toon
# 雛形。名前の todo を識別子（英小文字・数字・_）に置き換え、値の (TODO: …) を書き換える
task.todo:
  vis: all
  name: "(TODO: タスク名／工程名)"
  client: "(TODO: 依頼人)"
  deliverable: "(TODO: 成果物)"
  work_amount: "(TODO: 作業量と、進捗ごとの段階の対応)"
  elapsed: "(TODO: 進捗判定1回あたりの経過時間)"
  check: "(TODO: 主要担当者のスキル、基本難易度6／8／10／12)"
  support: "(TODO: 手伝える人数と補正。標準は1人+1、最大+3)"
  resources: "(TODO: 必要な資源。値段の段階で書いてよい)"
  quality: "(TODO: 品質の初期値・最大値と、品質で何が変わるか)"
  links: "(TODO: 前工程・後工程。前工程の品質を引き継ぐか)"
  deadline: "(TODO: 期限と残り回数)"
  reward: "(TODO: 関係の変化、評判と居場所、記憶、成長、経済状態)"
  failure: "(TODO: 失敗時の帰結。関係と次の日常への接続を残す)"
  note: 進捗判定は 2d6＋主要担当者のスキル＋サポート補正＋特徴補正＋状態補正＋状況補正（@rule.task.progress）。進捗優先のタスクは @rule.task.progress_priority、急ぎ仕事は @rule.task.rush
```

ライセンス：CC BY 4.0（クレジット表記：TaskCraft TRPG ベーシックルール（やさび(Yasabi)））
