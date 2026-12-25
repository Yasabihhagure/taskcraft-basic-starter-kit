# TaskCraft TRPG ベーシックルール TARS化：キャラクター

担当範囲：第3節「キャラクター」の3.1〜3.5節（スキルと特徴、スキルレベル、体調と精神、傷病タグ、キャラクター作成）。標準スキル一覧（3.6節）は data_skills.md、特徴一覧（3.7節）は data_traits.md、所持品と経済状態（3.8節）は rule_daily.md。出典：TaskCraftTRPG_ベーシックルール.md v1.2。
形式：TARS 1.0.0 / TOON。

## 3.1 スキルと特徴

```toon
rule.character.skills_and_traits:
  name: スキルと特徴
  source_ref: ベーシックルール3.1節
  stats: なし。能力値は置かない。得意・不得意はスキルと特徴で表す
  skill: 訓練や経験で身につけた技術力。レベルで表す @rule.character.skill_level
  trait: 生まれつきの性質、体格、性格、経歴、立場など、レベルでは表しにくい個性。短い言葉で表す @rule.character.trait_modifier
  trait_examples: 〈力持ち〉〈器用〉〈勘が鋭い〉〈人当たりが良い〉〈夜目が利く〉〈方向音痴〉〈病弱〉〈良家の出〉
```

```toon
rule.character.trait_modifier:
  name: 特徴補正
  source_ref: ベーシックルール3.1節
  condition: 判定の内容に特徴が関係するとき
  advantage: +1（GMが与えてよい）
  disadvantage: "-1（GMが与えてよい）"
  cap: 同じ判定で複数の特徴が関係しても、原則として+1か-1まで
  stack: 特徴補正と状態補正（@rule.state.modifier）は重ねてよい
  initial: 標準で有利な特徴3つ、不利な特徴1つ。個別ルールで変えてよい @rule.character.creation
  list: @table.trait.advantage @table.trait.disadvantage
```

## 3.2 スキルレベル

```toon
rule.character.skill_level:
  name: スキルレベル
  source_ref: ベーシックルール3.2節
  name_rule: 自由な名前で作ってよい。標準の名前は @rule.skill.standard_list
  range: 0〜5
  notation: 〈料理-2〉のように名前とレベルで表す
  no_skill: スキルを持っていない行為は、GMが認めれば補正なしで判定できるが、専門的な作業では不利になる
  levels: @table.character.skill_level
```

```toon
table.character.skill_level:
  name: スキルレベルの目安
  source_ref: ベーシックルール3.2節
  "0": 見習い。基礎を知っている
  "1": 駆け出し。仕事として通用し始める
  "2": 一人前。職業として生計が立つ
  "3": 熟練。地域で名が知れる
  "4": 達人。国でも数えるほど
  "5": 名人。伝説級
```

## 3.3 体調と精神（状態）

```toon
rule.state.scale:
  name: 体調と精神の段階
  source_ref: ベーシックルール3.3節
  physical: 絶好調 > 好調 > 通常 > 疲弊 > 満身創痍 > 行動不能
  mental: 高揚 > 好調 > 通常 > 疲弊 > 消耗 > 気絶（意識不明）
  standard: 通常が標準の状態
  points: 段階は順序を持つが、ポイントとして計算には使わない
  modifier: @rule.state.modifier
  transition: @rule.state.transition
  incapacitated: @rule.state.incapacitated
```

```toon
rule.state.modifier:
  name: 状態補正
  source_ref: ベーシックルール3.3節
  good: 好調以上で、関連する判定に+1
  bad: 疲弊以下で、関連する判定に-1
  severe: 満身創痍・消耗で-2とするかどうかは個別ルールで定める
  stack: 状態補正と特徴補正は重ねてよい（好調で有利な特徴も関係する判定は合計+2）
```

```toon
rule.state.incapacitated:
  name: 行動不能と気絶
  source_ref: ベーシックルール3.3節
  condition: 体調が行動不能、または精神が気絶
  effect: 行動できない。イテレーションでは休息と療養しか選べない
  recovery: 休息と療養で回復する @rule.daily.rest @rule.daily.recuperation
```

```toon
rule.state.transition:
  name: 状態の移り方
  source_ref: ベーシックルール3.3節
  normal: 悪化・回復は原則として1段階ずつ
  major_event: 大きな出来事では2段階移ってもよい
```

## 3.4 傷病タグ

```toon
rule.injury.tag:
  name: 傷病タグ
  source_ref: ベーシックルール3.4節
  definition: 怪我や病気を、体調とは別に具体的なタグとして記録する
  examples: 〈軽傷：切り傷〉〈軽傷：捻挫〉〈重症：出血〉〈軽傷：風邪〉〈重症：火傷〉
  severity: 軽傷と重症の2段階
  content: 切り傷、捻挫、風邪などの内容は、ベーシックルールではフレーバー。内容そのものに判定補正などの効果はない
  individual_rules: 個別ルールでは内容に意味を持たせてよい（〈出血〉は放置すると体調が悪化、〈捻挫〉は移動の判定に-1など）
  recovery: 療養や治療で回復する。軽傷は消え、重症は軽傷になる @rule.daily.recuperation
  meaning: 体調は今どれだけ動けるか、傷病タグは何が起きているかを表す
  combat: 戦闘で受けるタグは @rule.combat.allocation
```

## 3.5 キャラクター作成

```toon
rule.character.creation:
  name: キャラクター作成（自由生成）
  source_ref: ベーシックルール3.5節
  step_1: 名前、種族、年齢、職業（生業）を決める
  step_2: 特徴を決める。標準は有利な特徴3つ、不利な特徴1つ。自由に考えても、表から選んでも、D66で決めてもよい（有利な特徴の表で3回、不利な特徴の表で1回） @rule.trait.selection
  step_3: スキルを決める @rule.character.skill_points
  step_4: 体調と精神は「通常」から始める
  step_5: 所持品と経済状態を決める。標準は主な職業の仕事道具と日用品、経済状態は普通 @rule.item.categories @rule.economy.start
  growth_system: 育成システムによる生成（幼少期・青年期・職業経歴を辿る方法）は個別ルールで扱う
  sheet: 別紙のキャラクターシート（人間用／AI-GM用。原文と同じフォルダの キャラクターシート_白紙_人間用.md、キャラクターシート_白紙_AI-GM用.md）に記録する。人間用は画面共有や印刷しての書き込み、AI-GM用はAIがGMを務めるセッションでの状態管理に使う
```

```toon
rule.character.skill_points:
  name: 初期スキルポイント
  source_ref: ベーシックルール3.5節
  standard: 10
  cost: スキルレベル1につき1ポイント
  max_level: 作成時、1つのスキルは最大3
  level_0: レベル0のスキルは0ポイントで取れる
  source: 標準スキル一覧（@rule.skill.standard_list）から選ぶ。一覧にない技術はGMの許可を得て新しいスキルとして作ってよい
  by_age: 年齢で変えてよい @table.character.skill_points_by_age
  guideline: ポイント10は「一人前の仕事が1つと、暮らしや趣味の技が少し」。レベル3を1つ取ると残りは浅く広くなる
  individual_rules: 個別ルールでは、特徴の個数、初期スキルポイント、年齢による変化、職業による配分などを変えてよい
  example_mercenary: 中世の傭兵：〈近接武器：剣-3〉〈運動-2〉〈生存-1〉〈応急手当-1〉〈交渉-1〉〈操縦：馬-1〉〈料理-1〉で計10
  example_detective: 現代の探偵：〈探索-3〉〈洞察-2〉〈交渉-2〉〈操縦：自動車-1〉〈事務-1〉〈射撃：銃-1〉で計10。〈運動-0〉〈語学：英語-0〉は0ポイント
```

```toon
table.character.skill_points_by_age:
  name: 年齢と初期スキルポイント
  source_ref: ベーシックルール3.5節
  note: 年齢区分は人間を基準とし、寿命の違う種族はGMが調整する
  rows[4]{age,skill_points}:
    若年（15〜19歳）,8
    標準（20〜29歳）,10
    ベテラン（30〜39歳）,12
    熟練（40歳以上）,"12。経験の代償として不利な特徴を1つ追加で選ぶ（〈老い〉〈体が弱い〉など）"
```
