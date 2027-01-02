# メタ情報と用語

TaskCraft TRPG ベーシックルール v1.8 の TARS 1.0.0 変換プラグインの索引である。AI-GMは起動時にこのファイルのメタ情報とUIDリストを読み、判定が必要なときに該当ファイルのブロックだけを参照する（エフェメラル参照）。

```toon
meta.plugin.taskcraft_basic:
  name: TaskCraft TRPG ベーシックルール
  version: 1.7
  tars_version: 1.0.0
  system_id: taskcraft
  source: ../TaskCraftTRPG_ベーシックルール.md
  source_version: 1.7（最終更新 2026-12-25。版ごとの変更点は原文の「付記：改版履歴」）
  license: @meta.license.cc_by
  files: rule_check.md rule_character.md data_skills.md data_traits.md rule_task.md rule_combat.md rule_mass_combat.md rule_daily.md
  coverage: source_elements.md
  with_individual_rules: @meta.plugin.individual_rules
```

```toon
meta.plugin.individual_rules:
  name: 個別ルールのプラグインとの関係
  role: ベーシックルールは世界観に依存しない共通部分。魔法、宇宙船、異能など世界ごとの法則は個別ルールで定める @meta.rules.delegated
  priority: 個別ルールのプラグインは、このプラグイン（taskcraft）とは別のシステムで、ベーシックルールの定めを取り込んだうえで個別ルール側の定めを優先した形で書かれている。一緒に読み込まない
  standalone: 個別ルールで遊ぶときは、そのプラグイン（異世界ファンタジー個別ルールなら taskcraft-isekai）だけを使う
  example: @meta.rules.individual_example
```

```toon
meta.game.overview:
  name: このゲームについて
  source_ref: ベーシックルール第1節
  focus: モノ作り、研究、経済活動、組織運営といった「作業」に焦点を当てる。戦闘も作業の一種として扱い、多くのTRPGより簡略化される
  stories: 町や村を発展させる、会社・国家・組織を運営する、プロジェクトを遂行する（軍事作戦、建造、技術開発など）、長い時間の流れの中でキャラクターが生活し、働き、成長する
  design: ルールの量を絞り、これ1本で遊べる最小構成とする。HP／MPは数値ではなく状態の段階として扱う。戦闘は陣営ごとの総合戦力で解決する。AI-GMが状態を保持しやすいよう、状態は名前の付いた段階とタグで表す
```

```toon
meta.term.glossary:
  name: 用語
  source_ref: ベーシックルール第2節
  gm: ゲームマスター。司会進行役
  pc: プレイヤーキャラクター
  npc: ノンプレイヤーキャラクター
  skill: キャラクターの技術力。名前とレベルで表す @rule.character.skill_level
  task: 作業の単位。完了に必要な作業量、難易度、品質、成果物を持つ @rule.task.elements
  iteration: 日常生活を区切る期間。通常は1週間。個別ルールによっては1か月 @rule.daily.iteration
  time_slot: コマ。行動の中を細かく進めるときの区切り。長さは2〜3時間を標準とし、場面に合わせて変えてよい @rule.daily.time_slot
  physical: 体調。肉体的な状態。旧HPに相当するが、数値ではなく状態名で表す @rule.state.scale
  mental: 精神。精神的な状態。旧MPに相当するが、数値ではなく状態名で表す @rule.state.scale
  injury_tag: 傷病タグ。怪我や病気の記録。基本は重さ（軽傷／重症）で、内容はフレーバー @rule.injury.tag
  standard_terms: physical=health、mental=mind（TARS標準語への対応）
```

```toon
meta.dice.notation:
  name: ダイス表記
  source_ref: ベーシックルール第2節
  "2d6": 6面体を2つ振って合計
  "1d6": 6面体を1つ振る
  D66: 一方を10の位、他方を1の位として11〜66を出す
  d66sl: 小さい目を10の位として21通りの表を引く
```

```toon
meta.rules.delegated:
  name: 個別ルールで定めること
  source_ref: ベーシックルール付記・各節
  list: 行為判定の難易度の調整、特徴と初期スキルの配分を世界に合わせて変える方法（職業による配分など）、満身創痍・消耗での補正、休息回復の上限、スキル成長の数値、弾薬の管理と武器ごとの細かい違い、大規模戦闘での魔法や異能の扱い
  also: 育成システムによる生成（@rule.character.creation）、戦闘行動の詳細（@rule.combat.individual_rules）、耐久の具体的な値（@rule.combat.durability）、傷病タグの内容の意味（@rule.injury.tag）、出血や毒などターンの終わりの変化（@rule.combat.turn_end）、通貨や値段（@rule.item.categories）、月単位のイテレーションでの換算（@rule.daily.iteration）
```

```toon
meta.rules.individual_example:
  name: 個別ルールの例
  source_ref: ベーシックルール第10節
  definition: 個別ルールは、ベーシックルールに世界観を載せる文書。世界の設定、種族や職業、魔法や異能、装備と通貨、戦闘や暮らしの細部などを、世界に合わせて定める
  examples:
    異世界ファンタジー: 『TaskCraft TRPG 個別ルール：異世界ファンタジー』。魔法を技術として学べる中世風の世界で、冒険と仕事と暮らしを遊ぶ。異世界から来た転生者を演じることもできる
    ソフトウェア開発: 『TaskCraft TRPG 個別ルール：ソフトウェア開発』。現代の日本を舞台に、数人のチームでソフトウェアの開発プロジェクトを進める。仕事の割り振り、品質と納期のせめぎ合い、無理をしたときの心身への負担を体験できる
  under_consideration:
    note: 検討中。どれも仮の題で、内容は変わることがある
    現代日本: 題名のみ
    近未来SF（地球圏＋ロボット）: 題名のみ
    世界管理者: 上位次元の役所に勤める管理官となり、担当する世界を作り、運用し、上司の査定を受ける。異世界に転生する側ではなく、転生させる「神様」の側を遊ぶ
```

```toon
meta.license.cc_by:
  name: ライセンス
  source_ref: ベーシックルール第11節
  license: クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）
  permission: クレジットを表示すれば、複製、改変、再配布、商用利用が可能
  credit: 「TaskCraft TRPG ベーシックルール（やさび(Yasabi)）／CC BY 4.0」
```

## UIDインデックス

### meta_index.md（8ブロック）
- meta.plugin.taskcraft_basic
- meta.plugin.individual_rules
- meta.game.overview
- meta.term.glossary
- meta.dice.notation
- meta.rules.delegated
- meta.rules.individual_example
- meta.license.cc_by

### data_skills.md（11ブロック）
- rule.skill.standard_list
- rule.skill.field
- table.skill.combat
- table.skill.body
- table.skill.knowledge
- table.skill.social
- table.skill.medical
- table.skill.craft
- table.skill.commerce
- table.skill.special
- rule.skill.creature_note

### data_traits.md（6ブロック）
- rule.trait.selection
- table.trait.advantage
- table.trait.disadvantage
- rule.trait.story_only
- table.trait.background
- rule.trait.custom

### rule_character.md（12ブロック）
- rule.character.skills_and_traits
- rule.character.trait_modifier
- rule.character.skill_level
- table.character.skill_level
- rule.state.scale
- rule.state.modifier
- rule.state.incapacitated
- rule.state.transition
- rule.injury.tag
- rule.character.creation
- rule.character.skill_points
- table.character.skill_points_by_age

### rule_check.md（6ブロック）
- rule.check.action
- table.check.difficulty
- rule.check.result
- rule.check.critical
- rule.check.opposed
- rule.stress.check

### rule_combat.md（25ブロック）
- rule.combat.overview
- rule.combat.flow
- rule.combat.participants
- rule.combat.initiative
- rule.combat.power_roll
- rule.combat.power_type
- rule.combat.commit
- rule.combat.damage
- rule.combat.allocation
- table.combat.damage_points
- rule.combat.durability
- rule.combat.overkill
- rule.combat.magic_stress
- rule.combat.turn_end
- rule.combat.end
- rule.combat.individual_rules
- rule.combat.simple_power_roll
- rule.combat.example
- rule.combat.power_protection
- table.combat.power
- table.combat.armor
- table.combat.cover
- rule.combat.cover
- rule.combat.damage_weight
- table.combat.power_difference

### rule_daily.md（26ブロック）
- rule.item.categories
- table.item.categories
- rule.item.effects
- table.economy.levels
- rule.economy.start
- table.economy.start_roll
- table.economy.price
- rule.economy.purchase
- rule.economy.borrow
- rule.economy.change
- rule.daily.iteration
- rule.daily.rest
- rule.daily.recuperation
- rule.daily.training
- rule.daily.work
- rule.daily.no_rest
- rule.daily.living_check
- rule.daily.time_slot
- rule.activity.definition
- rule.activity.procedure
- table.activity.examples
- rule.activity.mood_boost
- table.activity.mood_boost
- rule.activity.creation
- rule.skill.growth
- rule.skill.advance_check

### rule_mass_combat.md（19ブロック）
- rule.mass.overview
- rule.mass.turn_length
- table.mass.turn_length
- rule.mass.initiative
- rule.mass.power_roll
- table.mass.troop_skill
- table.mass.size
- rule.mass.modifiers
- table.mass.modifiers
- rule.mass.position
- rule.mass.stance
- rule.mass.damage
- rule.mass.morale
- rule.mass.fatigue
- rule.mass.special_ability
- rule.mass.magic
- rule.mass.pc
- rule.mass.aftermath
- rule.mass.example

### rule_task.md（8ブロック）
- rule.task.elements
- rule.task.progress
- rule.task.progress_result
- rule.task.progress_priority
- rule.task.rush
- rule.task.rush_result
- rule.task.split
- rule.task.example_farming
