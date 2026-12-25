# TaskCraft TRPG ベーシックルール TARS化：大規模戦闘

担当範囲：6.5節「大規模戦闘（任意ルール）」、6.6節「大規模戦闘の例」。出典：TaskCraftTRPG_ベーシックルール.md v1.2。
形式：TARS 1.0.0 / TOON。

## 6.5 大規模戦闘（任意ルール）

```toon
rule.mass.overview:
  name: 大規模戦闘
  source_ref: ベーシックルール6.5節
  status: 任意ルール。数人から数百人、あるいはそれ以上の集団どうしの戦いを、個人の戦闘と同じ骨格（@rule.combat.flow）で解決する
  scope: 軍隊に限らず、自警団と盗賊団、船の乗組員どうし、暴徒と警備隊、獣や機械の群れなど
  unit: 同じ指揮者のもとで同じ動きをする集団を部隊とし、1部隊が1参加者として戦力ロールを振り、損害を受ける。人間以外の生き物や機械の集団も部隊にできる
  turn_length: @rule.mass.turn_length
  initiative: @rule.mass.initiative
  power_roll: @rule.mass.power_roll
  size: @table.mass.size
  modifiers: @rule.mass.modifiers
  position: @rule.mass.position
  stance: @rule.mass.stance
  damage: @rule.mass.damage
  morale: @rule.mass.morale
  fatigue: @rule.mass.fatigue
  special_ability: @rule.mass.special_ability
  magic: @rule.mass.magic
  pc: @rule.mass.pc
  aftermath: @rule.mass.aftermath
```

```toon
rule.mass.turn_length:
  name: 1ターンの長さ
  source_ref: ベーシックルール6.5節
  rule: その戦闘で最も大きい部隊の人数で、戦闘全体の1ターンの長さを決める。部隊ごとには変えない @table.mass.turn_length
  timed_events: 増援の到着、日没、天候の変化、効果が続く時間など、時間で決まる出来事はこの長さでターンに直して数える（増援が30分後なら、1ターン約20分の戦闘では2ターン後）
  mixed_scale: 大きい部隊に合わせると小さい部隊の動きは粗くなる。少人数の部隊はまとめて1部隊にするか、別の戦闘として切り出す（PCの突入班だけを個人の戦闘で解決する、など）
```

```toon
table.mass.turn_length:
  name: 1ターンの長さの目安
  source_ref: ベーシックルール6.5節
  individual: 数秒〜十数秒（個人の戦闘）
  "25人まで": 約1分
  "26〜100人": 約5分
  "101〜400人": 約20分
  "401人以上": 約1時間（数千人の会戦では数時間）
```

```toon
rule.mass.initiative:
  name: 大規模戦闘のイニシアチブ
  source_ref: ベーシックルール6.5節
  logic: 毎ターン、各陣営が 2d6 + 総指揮官の〈戦術〉レベル。大きい方がイニシアチブを取る
  commander: 総指揮官は、指揮者のうち〈戦術〉のレベルが最も高い者
  tie: 同点は振り直す
  order: 確定の順は個人の戦闘と同じ @rule.combat.commit
```

```toon
rule.mass.power_roll:
  name: 部隊の戦力ロール
  source_ref: ベーシックルール6.5節
  rolls: 人数に応じた回数（@table.mass.size）だけ振り、成功1回につき戦力1
  logic: 1回ごとに 2d6 + 兵のスキルレベル + 補正 >= 8
  critical: 大成功・大失敗の扱いは、個人の戦闘と同じく個別ルールに従う
  troop_skill: 部隊の兵（集団の構成員）の標準的な戦い方のスキル（槍兵なら〈近接武器〉、銃兵なら〈射撃〉）。腕がばらつくときは多くの兵が持つレベル
  troop_level: @table.mass.troop_skill
  non_human: 人間以外の部隊は、その生き物や機械1体の戦い方のスキルを使う
  simple: GMが多くの部隊を扱うときは、簡易戦力ロール（1d6 + 兵のスキル + 補正 >= 5）を同じ回数だけ振ってよい @rule.combat.simple_power_roll
```

```toon
table.mass.troop_skill:
  name: 人間の兵のスキルの目安
  source_ref: ベーシックルール6.5節
  "1": 寄せ集めや民兵
  "2": 訓練を受けた兵
  "3": 熟練兵や精鋭
  "4": 選り抜きの精鋭
```

```toon
table.mass.size:
  name: 部隊の人数とロールの回数・損害容量
  source_ref: ベーシックルール6.5節
  note: 損害容量は部隊が戦えなくなるまでに割り振れる損害の点数で、人間1人の耐久2（@rule.combat.durability）を出発点とする。行形式：人数 / 回数 / 容量
  "2〜5人": / 1回 / 容量2
  "6〜10人": / 2回 / 容量3
  "11〜25人": / 3回 / 容量4
  "26〜50人": / 4回 / 容量5
  "51〜100人": / 5回 / 容量6
  large: 101人以上は、人数が2倍になるごとに回数と容量をそれぞれ+1（200人で6回・容量7、400人で7回・容量8）
  group_bonus: 個別ルールの資料で「集団になると強くなる」などの調整がある生き物も、部隊では回数で人数を表すので、その調整は使わない
  non_human: 人間以外の部隊は、容量に「1体の耐久 - 2」を足す（最低1）。耐久3の大型の生き物6体は3+1=4、耐久1の小さな生き物20体は4-1=3。回数は表のとおり
```

```toon
rule.mass.modifiers:
  name: 部隊の補正
  source_ref: ベーシックルール6.5節
  apply: その部隊のすべてのロールに足す @table.mass.modifiers
  cap: 補正の合計は+2まで
  no_scale: 人数の差はロールの回数で表すので、規模の補正は付けない
  with_power_protection: 威力と防護（@rule.combat.power_protection）を使うときは、武器と防具と遮蔽物の差は威力と防護で表す。装備の補正と、柵や壁による地形の補正は付けない（高所などの補正は残す）
```

```toon
table.mass.modifiers:
  name: 部隊の補正の例
  source_ref: ベーシックルール6.5節
  modifiers[3]{kind,examples,modifier}:
    地形,高所、陣地、柵や壁の内側など,"+1"
    装備,相手より明らかに良い武器や防具,"+1"
    状態,疲れ切っている、飢えている、指揮者が倒れた、など,"-1"
```

```toon
rule.mass.position:
  name: 前線と後方
  source_ref: ベーシックルール6.5節
  declare: 毎ターン、戦力ロールの前に、前線と後方のどちらに置くかを宣言する
  rear: 後方の部隊は、離れた所からの攻撃（弓、銃、砲など）でだけ戦力に参加し、得た戦力は攻撃にしか使えない（防御に回せない）
  damage_target: 陣営の損害は前線の部隊に割り振る
  rear_damage: 後方の部隊に割り振れるのは、前線の部隊がすべて壊滅か敗走したとき、敵に回り込みや奇襲を許したとき（GMが判断）、範囲の広い攻撃（威力3以上の攻撃など。@table.combat.power）を受けたときだけ
  individual_rules: 個別ルールに前衛・後衛の決まりがあれば、それを前線・後方に読み替えて使ってよい
```

```toon
rule.mass.stance:
  name: 部隊のスタンスと特殊行動
  source_ref: ベーシックルール6.5節
  condition: 個別ルールで戦闘時のスタンスや特殊行動を定めているとき
  apply: 部隊ごとに宣言し、その部隊のすべてのロールに効く
  replace_roll: 戦力ロールの代わりに判定する行動は、その部隊のロールのうち1回をその判定に充てる
  single_target: 相手の参加者1人を指定する効果は、相手が部隊なら、その部隊のロール1回分に効く
  create: 突撃、側面攻撃、伏兵、制圧射撃などを特殊行動として作ってよい
```

```toon
rule.mass.damage:
  name: 部隊の損害の受け方
  source_ref: ベーシックルール6.5節
  narration: 損害1点ごとに、兵の一部が負傷や逃亡で戦えなくなったものとして描写する
  no_tags: 部隊には傷病タグを付けず、ターン終了時の状態変化確認（@rule.combat.turn_end）も行わない
  no_reduction: 防具や盾で損害を減らす仕組みを個別ルールで定めていても、部隊には使わない。装備の差は補正（または威力と防護 @rule.combat.damage_weight）で表す
  attrition: 損害が容量の半分（端数は切り上げ）に達した部隊は、次のターンからロールの回数が1回減る（最低1回）
  destroyed: 損害が容量に達した部隊は壊滅し、戦場から脱落する
  morale_trigger: 容量の半分に達したとき士気判定 @rule.mass.morale
```

```toon
rule.mass.morale:
  name: 士気判定
  source_ref: ベーシックルール6.5節
  trigger: 損害が容量の半分に達したとき、または疲労3になったとき（@rule.mass.fatigue）
  logic: 2d6 + 指揮者の〈戦術〉レベル + 関連する特徴の補正 >= 8
  no_leader: 指揮者がいない部隊は〈戦術-0〉として振る
  failure: 部隊は敗走し、戦場から離れる
  success: 部隊は戦い続ける
```

```toon
rule.mass.fatigue:
  name: 部隊の疲労
  source_ref: ベーシックルール6.5節
  engagement_time: 部隊ごとに、前線にいたターンの長さ（@table.mass.turn_length）を足して交戦時間として数える
  trigger: 交戦時間が2時間に達するごとに疲労が1段階上がる（2時間で疲労1、4時間で疲労2、6時間で疲労3）
  fatigue_1: 状態の補正-1。「疲れ切っている」の補正と同じもので重ならない @table.mass.modifiers
  fatigue_2: 疲労1の補正に加え、ロールの回数が1回減る（損耗による減少と重なるが、最低1回）
  fatigue_3: その場で士気判定（@rule.mass.morale）。失敗すると敗走。成功しても疲労2の不利はそのまま残る
  recovery: 後方で戦わずに過ごした時間が1時間に達するごとに1段階下がる。戦闘後は休息（@rule.daily.rest）を取ればなくなる
  pc: 部隊の疲労が上がるたびに、その部隊にいるPCは体調のストレスチェック @rule.stress.check
  scale: 疲労1までに、25人までの戦闘で約120ターン、26〜100人で約24ターン、101〜400人で約6ターン、401人以上で約2ターン。小さな戦闘ではまず起きない
  adjust: 2時間という区切りは目安であり、個別ルールで変えてよい
```

```toon
rule.mass.special_ability:
  name: 人間以外の特殊な能力
  source_ref: ベーシックルール6.5節
  rule: 再生、飛行、毒など、人間以外の生き物や機械が持つ特殊な能力は、GMが部隊の規模に合わせて調整したうえで部隊にも当てはめてよい
  example: 傷がすぐ治る生き物の部隊は、毎ターンの終わりに損害1点を回復する
```

```toon
rule.mass.magic:
  name: 大規模戦闘での魔法や異能
  source_ref: ベーシックルール6.5節
  rule: 個別ルールで定める
```

```toon
rule.mass.pc:
  name: PCが部隊にいるとき
  source_ref: ベーシックルール6.5節
  roll: PCは個人の戦力ロールを振らず、部隊のロールにPCの行動を描写として重ねる
  commander: PCが指揮者なら、イニシアチブと士気判定にそのPCの〈戦術〉を使う
  damage: PC個人の損害は、部隊が損害を受けたときにGMと相談して決める。部隊の損害とは別に、PCに損害や傷病タグを割り振ってよい
  power_protection: 威力と防護を使うときは、PC個人の損害にも当てはめる @rule.combat.damage_weight
  turn_end: PC個人に傷病タグがあれば、ターン終了時の状態変化確認を行う。1ターンが長くても確認は1ターンに1回 @rule.combat.turn_end
```

```toon
rule.mass.aftermath:
  name: 大規模戦闘の後
  source_ref: ベーシックルール6.5節
  troops: 敗走や壊滅で戦場を離れた兵がどれだけ戻るか、負傷者の療養（@rule.daily.recuperation）をどう扱うかは、GMが状況に合わせて決める
  pc: PC個人は通常の戦闘の後と同じに扱う
```

## 6.6 大規模戦闘の例

```toon
rule.mass.example:
  name: 大規模戦闘の例の要約
  source_ref: ベーシックルール6.6節
  setup: 銃のある時代の開拓地。盗賊団25人が村を襲い、村人は荷馬車と木の柵で囲いを作って自警団で迎え撃つ。最も大きい部隊が25人なので1ターンは約1分。部隊が少ないので全部隊を戦力ロールで振る。威力と防護（@rule.combat.power_protection）を使う
  militia: 村の自警団。小銃を持った村人20人、PCが指揮。前線。〈射撃-1〉、指揮はPC〈戦術-1〉。ロール3回、容量4。小銃（威力2）。防具なし、柵の陰で防護1
  bandits: 盗賊団25人。前線。〈射撃-2〉、指揮は頭目〈戦術-1〉。ロール3回、容量4。小銃（威力2）。防具なし、開けた畑で防護0
  turn_1: イニシアチブは村側5+1=6、盗賊団9+1=10で盗賊団。自警団（柵の補正は付けず補正0）は8成功・6失敗・10成功で任意2。盗賊団は10成功・6失敗・8成功で任意2。村側が攻撃1・防御1、盗賊団が攻撃2・防御0で確定。盗賊団に損害1（威力2-防護0=+2で2点、容量の半分）。自警団に損害1（+1で1点）。PCは無傷。盗賊団の士気判定7+1=8で成功、林へ下がる
  turn_2: 盗賊団は林の縁の木の陰（防護1）。ロールは2回に減っている。イニシアチブは村側8+1=9、盗賊団6+1=7で村側。自警団は7失敗・9成功・11成功で任意2。盗賊団は9成功・5失敗で任意1。盗賊団が攻撃1・防御0、村側が攻撃2・防御0で確定。盗賊団に損害2（+1で2点、合計4で壊滅）。自警団に損害1（合計2で半分）。PC本人が撃たれ、威力2-防護1=+1で1点、〈軽傷〉（柵の陰でなければ重症）。PCはターン終了時のチェック9-1=8で成功。自警団の士気判定9+1=10で成功
  aftermath: 頭目は逃げ延びた（また来るかはGMが決める）。自警団の損害2は村人の負傷として描写し療養で治す。遮蔽物の陰にいたかどうかで、両陣営の損害の重さが大きく分かれた
  without_power_protection: 剣と弓の世界なら威力と防護を使わずに遊べる。柵の内側の部隊に地形の補正+1を付け、損害は1点ずつ数える
```
