# TaskCraft TRPG ベーシックルール TARS化：タスク

担当範囲：第5節「タスク」（5.1進捗判定・5.2急ぎ仕事・5.3タスクの分割・5.4タスクの例）。出典：TaskCraftTRPG_ベーシックルール.md v1.7。
形式：TARS 1.0.0 / TOON。

## 5. タスク

```toon
rule.task.elements:
  name: タスクの要素
  source_ref: ベーシックルール第5節
  definition: 作業の単位。完了に必要な作業量、難易度、品質、成果物を持つ
  name_key: 名称
  workload: 完了に必要な作業量
  duration_unit: 経過時間の長さはタスクの大きさに合わせて決める。日々の仕事なら行動1回（2〜3日）、旅や行事の1日なら時間帯（@rule.daily.time_slot）、急ぎの細かい作業なら1時間など（v1.5）
  duration: 経過時間。1回の進捗判定にかかる時間。最短の完了時間 = 経過時間 × 作業量（成功しても進捗か品質の一方しか増えず、失敗もあるので、実際にはこれより長くかかる）
  difficulty: 基本難易度 @table.check.difficulty
  skill: 主要担当者に必要なスキル
  support: サポートの影響（手伝える人数と補正）
  resources: 必要な資源。経済状態と同じ値段の段階で表してよい @table.economy.price
  process: 前工程・後工程
  quality: 最低品質・最高品質・開始品質。開始品質はタスクごとに決め、前工程の品質を引き継ぐこともある。最低品質を下回らず、最高品質を超えない
  product: 成果物と、品質による影響
  priority: 進捗優先と明記したタスクは @rule.task.progress_priority
  sheet: 進捗と品質はキャラクターシートではなく別紙のタスクシート（原文と同じフォルダの タスクシート_白紙_人間用.md、タスクシート_白紙_AI-GM用.md）で管理する。工程が複数あるタスクは工程ごとに1枚
```

## 5.1 進捗判定

```toon
rule.task.progress:
  name: 進捗判定
  source_ref: ベーシックルール5.1節
  participants: 主要担当者とサポート担当者は、経過時間のあいだタスクに従事する
  start_condition: 必要な資源が手元にあること
  timing: 経過時間ごとに、主要担当者が1回振る
  logic: 2d6 + 主要担当者のスキルレベル + サポート補正 + 特徴補正 + 状態補正 + 状況補正 >= タスクの基本難易度
  support_modifier: 手伝う者1人につき+1、最大+3。タスクの「サポートの影響」に別の人数や補正が書いてあれば、そちらを使う @rule.task.elements
  npc_support: GMが認めれば、NPCも手伝える。1人につき+1で、PCと合わせて最大+3。誰が、いつ、何回手伝うかはGMかシナリオが決める。〈伝手〉のような特徴をNPCが手伝う理由にしてよい（v1.5）
  modifiers: 特徴補正、状態補正、状況補正は行為判定と同じで、主要担当者のものを使う @rule.check.action @rule.state.modifier
  critical: 大成功と大失敗の決め方は行為判定と同じ @rule.check.critical
  result: @rule.task.progress_result
  complete: 進捗が作業量に達したらタスク完了。完了時点の品質が成果物の最終品質
```

```toon
rule.task.progress_result:
  name: 進捗判定の結果
  source_ref: ベーシックルール5.1節
  great_success: 進捗と品質を+1、またはどちらかを+2
  success: 進捗か品質を+1
  failure: 変化なし
  great_failure: 進捗か品質のどちらかを-1
```

```toon
rule.task.progress_priority:
  name: 進捗を優先するタスク
  source_ref: ベーシックルール5.1節
  condition: 移動のように、続けていれば先へ進むことが前提のタスク。タスクの要素に「進捗優先」と明記する
  success_allocation: 成功と大成功で増やせる分は、まず1つを進捗に充てる。品質に回せるのは大成功の追加分など残りだけ
  guaranteed: 歩けば進む移動のように、失敗しても進捗+1を保証してよい。大失敗では進捗は増えない
  scenario: 結果の細かい配分（成功で品質の代わりに別の値を選べる、など）はシナリオのタスクの定義に書く
```

## 5.2 急ぎ仕事

```toon
rule.task.rush:
  name: 急ぎ仕事
  source_ref: ベーシックルール5.2節
  declare: 進捗判定の前に宣言する
  effect: 難易度+1（判定に-1と同じ）。その代わりに、判定の結果に進捗+1、品質-1を加える。失敗した判定にも加える
  result: @rule.task.rush_result
```

```toon
rule.task.rush_result:
  name: 急ぎ仕事の結果への加え方
  source_ref: ベーシックルール5.2節（v1.6）
  great_success: 元の選択肢（進捗と品質を+1、またはどちらかを+2）に進捗+1、品質-1を加え、「進捗+3、品質-1」「進捗+2、品質±0」「進捗+1、品質+1」の中から選ぶ
  success: 「進捗+2、品質-1」か「進捗+1、品質±0」のどちらかを選ぶ
  failure: 進捗+1、品質-1
  great_failure: 「進捗±0、品質-1」か「進捗+1、品質-2」のどちらかを選ぶ
  bounds: 品質も進捗も0を下回らない
  choice: 振り分けはプレイヤーが選ぶ。成功で「進捗+1、品質±0」を選ぶと、急ぎ仕事をしなかったときの成功と同じ結果になる
```

## 5.3 タスクの分割

```toon
rule.task.split:
  name: タスクの分割
  source_ref: ベーシックルール5.3節
  who: GMが物語の都合で分割してもよい。〈管理〉（@table.skill.commerce）を持つキャラクターが人員配分のために分割してもよい
  decide: 分割後のタスクは、並行か順番か、前工程の成果物が後工程の初期品質になるかを決める
  check: キャラクターが分割するときは分割判定：2d6 + 〈管理〉のレベル + 特徴補正 + 状態補正 + 状況補正 - 1 >= 分割するタスクの基本難易度
  time: そのタスクの経過時間1回分を使う（進捗判定の代わりに振る）
  great_success: 意図したとおりに分割でき、分割後のタスクの開始品質+1か、最初の進捗判定に+1（どちらかを選ぶ）
  success: 意図したとおりに分割できる
  failure: 分割できない。進捗と品質は変わらない
  great_failure: 分割できず、かえって手間が増える（作業量+1など、GMが決める）
```

## 5.4 タスクの例

```toon
rule.task.example_farming:
  name: 農作業（大雑把）
  source_ref: ベーシックルール5.4節
  workload: 作物により変動（小麦24）
  duration: 1作業1週間
  difficulty: 標準 @table.check.difficulty
  skill: 農業スキル（〈農業〉 @table.skill.craft）
  support: 1人につき+1（最大3）
  quality: 0〜5。品質で収穫量が変わる
  constraint: 作付け時期の制約がある
```
