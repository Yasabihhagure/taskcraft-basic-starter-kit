# TaskCraft TRPG ベーシックルール TARS化：戦闘

担当範囲：第6節「戦闘」の6.1〜6.4節（手順、GM用簡易戦力ロール、戦闘の具体例、威力と防護）。大規模戦闘（6.5〜6.6節）は rule_mass_combat.md。出典：TaskCraftTRPG_ベーシックルール.md v1.7。
形式：TARS 1.0.0 / TOON。

## 6. 戦闘

```toon
rule.combat.overview:
  name: 戦闘の考え方
  source_ref: ベーシックルール第6節
  principle: 陣営ごとの総合戦力で解決する。個々の攻撃ごとに命中や損害を決めず、各陣営の戦力を確定し、損害は陣営内で自由に割り振る
  narrative: 誰が誰をかばったかといった状況を、割り振りの話し合いから生み出す
  map: 使ってもよいが推奨しない。大まかな位置関係の確認程度にとどめる（位置関係を明確にしすぎると、割り振りから生まれる描写の蓋然性が低くなる）
  flow: @rule.combat.flow
  individual_rules: @rule.combat.individual_rules
```

## 6.1 手順

```toon
rule.combat.flow:
  name: 戦闘の手順（1ターン）
  source_ref: ベーシックルール6.1節
  step_1: 参加者を決める @rule.combat.participants
  step_2: イニシアチブ @rule.combat.initiative
  step_3: 戦力ロール @rule.combat.power_roll
  step_4: 戦力の種類 @rule.combat.power_type
  step_5: 確定 @rule.combat.commit
  step_6: 損害 @rule.combat.damage
  step_7: 割り振り @rule.combat.allocation
  step_8: 魔法や異能を使った者のストレスチェック @rule.combat.magic_stress
  step_9: ターン終了時の状態変化確認 @rule.combat.turn_end
  end: @rule.combat.end
```

```toon
rule.combat.participants:
  name: 参加者
  source_ref: ベーシックルール6.1節
  rule: 各陣営で、戦闘に参加するキャラクターを選ぶ。参加しない者は後方で待機する
```

```toon
rule.combat.initiative:
  name: イニシアチブ
  source_ref: ベーシックルール6.1節
  logic: 各陣営が 2d6 + 陣営の参加者のうち〈戦術〉が最も高い1人のレベル を振る。大きい方がイニシアチブを取る
  tie: 同点は振り直す
  effect: 確定の順に効く @rule.combat.commit
```

```toon
rule.combat.power_roll:
  name: 戦力ロール
  source_ref: ベーシックルール6.1節
  logic: 参加者ごとに 2d6 + 関連スキルレベル >= 8 で戦力1を得る
  simple: GM用簡易戦力ロールを使ってよい @rule.combat.simple_power_roll
  critical: 戦力ロールで大成功・大失敗した場合の処理は個別ルールで定める @rule.combat.individual_rules
```

```toon
rule.combat.power_type:
  name: 戦力の種類
  source_ref: ベーシックルール6.1節
  rule: ベーシックルールでは、得た戦力はすべて任意戦力（攻撃と防御に自由に割り振れる）として扱う
  individual_rules: スタンスによる戦力の種類や補正は個別ルールで定める
```

```toon
rule.combat.commit:
  name: 確定
  source_ref: ベーシックルール6.1節
  order: イニシアチブを取れなかった陣営が先に、任意戦力を攻撃と防御に割り振って確定する。次にイニシアチブ側が確定する
```

```toon
rule.combat.damage:
  name: 損害
  source_ref: ベーシックルール6.1節
  logic: "自陣の損害 = max(0, 相手の攻撃戦力 - 自陣の防御戦力)"
  power_protection: 威力と防護を使うときは、損害1点の数え方が変わる @rule.combat.damage_weight
```

```toon
rule.combat.allocation:
  name: 損害の割り振り
  source_ref: ベーシックルール6.1節
  who: 損害は受ける側が自陣内で自由に割り振る
  equivalence: 割り振った損害1点は傷病タグの重さ1段階と等価 @rule.injury.tag
  points: @table.combat.damage_points
  light_stack: 軽傷タグはいくつでも重なる。既に軽傷の者に1点を割り振ると軽傷タグがもう1つ増える（重症にはならない）
  serious: 重症になるのは1回の割り振りで2点を受けたとき。重症の者にさらに1点を割り振ると即死
  turn_end_effect: 軽傷タグが増えると、ターン終了時の状態変化確認で体調が落ちやすくなる @rule.combat.turn_end
  durability: @rule.combat.durability
  cap: 1人に割り振れるのは即死する点数まで。残りは同じ陣営の別の者に割り振る。割り振る相手がいなければ残りは消える
  overkill: @rule.combat.overkill
```

```toon
table.combat.damage_points:
  name: 1回の割り振りで受けた点数（人間・耐久2）
  source_ref: ベーシックルール6.1節
  "1": 軽傷タグを1つ付ける
  "2": 重症タグを1つ付け、戦闘不能になる
  "3": 即死する
```

```toon
rule.combat.durability:
  name: 耐久
  source_ref: ベーシックルール6.1節
  definition: 戦闘不能になるまでに割り振れる点数
  human: PCなど人間は耐久2（@table.combat.damage_points）
  non_human: 人間以外の生物の耐久は2とは限らない（雑魚は1、大型の生物は3以上など）
  condition: 人間でも体調によって変わり得る
  values: 具体的な値は個別ルールで定める
```

```toon
rule.combat.overkill:
  name: オーバーキル
  source_ref: ベーシックルール6.1節
  definition: 耐久を超えて即死まで割り振ること
  meaning: 1人に損害を集めて残りの仲間を守る選択。誰かが仲間をかばって倒れる場面になる
```

```toon
rule.combat.magic_stress:
  name: 魔法や異能を使った者のストレスチェック
  source_ref: ベーシックルール6.1節
  rule: 魔法や異能を使った者は、精神のストレスチェックを行う @rule.stress.check
```

```toon
rule.combat.turn_end:
  name: ターン終了時の状態変化確認
  source_ref: ベーシックルール6.1節
  check: 体調のストレスチェック @rule.stress.check
  light: 軽傷タグを持つ者のうち、そのターンに戦闘に参加したか損害を受けた者。軽傷タグ1つにつき-1。そのターンに受けた軽傷タグも数える。戦闘に参加せず損害も受けなかった者は判定しない
  serious: 重症タグを持つ者は毎ターン行う。軽傷タグもあるときは重症のチェックを1回だけ行い、軽傷タグの-1は付けない
  limit: 1人が1ターンに行う体調のチェックは、ここでは1回まで
  npc: 魔物やNPCに行うかどうかはGMが決めてよい（重要なNPCや強い魔物には行い、雑魚は省く、など）
  other: 出血や毒など、ターンの終わりに起きるそのほかの変化は個別ルールで定める
```

```toon
rule.combat.end:
  name: 戦闘不能と戦闘の終わり
  source_ref: ベーシックルール6.1節
  out: 戦闘不能になったキャラクターと、体調が行動不能になったキャラクターは戦闘に参加できない
  end: 陣営の全員が行動不能になるか、降伏・逃走すれば戦闘は終わる
```

```toon
rule.combat.individual_rules:
  name: 個別ルールで定める戦闘行動の詳細
  source_ref: ベーシックルール6.1節
  items: 戦闘時のスタンス（通常、防御重視、攻撃重視など）による戦力の種類や補正、戦力ロールの大成功・大失敗の処理、遠距離攻撃や魔法の扱い、前衛・後衛の区別
```

## 6.2 GM用簡易戦力ロール

```toon
rule.combat.simple_power_roll:
  name: GM用簡易戦力ロール
  source_ref: ベーシックルール6.2節
  condition: GMが多数のNPCを扱う場合や、戦闘を手早く済ませたい場合
  logic: 参加者ごとに 1d6 + 関連スキルレベル >= 5 で戦力1を得る
  same: 戦力の種類、確定、損害の割り振りは通常の手順と同じ
  mixed: PC側は通常の2d6戦力ロール、NPC側だけ簡易ロールにしてもよい。両陣営とも簡易ロールでもよい
  note: 簡易ロールは通常ロールより結果の振れ幅が大きい。重要な戦闘やPCの見せ場では通常ロールを勧める
```

## 6.3 戦闘の具体例

```toon
rule.combat.example:
  name: 戦闘の具体例の要約
  source_ref: ベーシックルール6.3節
  narration: 解決は戦力の数値で行うが、余裕があるなら各キャラクターの行動を言葉にすることを勧める（誰が前に出て、誰が誰をかばい、どんな魔法が放たれたか）
  setup: 戦士2人、魔法使い、僧侶のパーティーがゴブリン4匹と遭遇。全員の体調と精神は通常
  turn_1: PC側は全員が戦力ロールに成功して任意戦力4、ゴブリン4匹は任意戦力3。イニシアチブはPC側。ゴブリンは攻撃2・防御1、PC側は攻撃3・防御1で確定。PC側に損害1、ゴブリン側に損害2。GMはゴブリンAに損害2を集めて戦闘不能。PC側の損害1は戦士Bが引き受けて〈軽傷〉。魔法使いは精神のストレスチェックに成功。ターンの終わりに戦士Bが体調のストレスチェック（軽傷1つで-1）に成功
  turn_2: 戦士2人対ゴブリン3匹。PC側任意1、ゴブリン任意2。ゴブリンは攻撃2・防御0、PC側は任意1を防御に回すが損害1。戦士Aが〈軽傷〉。ターンの終わりに軽傷を持つ戦士2人がチェックし、戦士Aは失敗して体調が疲弊、戦士Bは成功
  aftermath: 以後も同様に進み、ゴブリンは1匹ずつ戦闘不能になる。戦闘後、僧侶が回復魔法で〈軽傷〉を治療し、大休憩で戦士Aの体調は通常に戻った
```

## 6.4 威力と防護（任意ルール）

```toon
rule.combat.power_protection:
  name: 威力と防護
  source_ref: ベーシックルール6.4節
  status: 任意ルール。銃や爆発物、装甲を持つ車両や機械が出る世界で使う。剣と弓の世界で武具の差を細かく扱わないなら使わなくてよい
  scope: 個人の戦闘にも大規模戦闘（@rule.mass.damage）にも使える
  power: 武器ごとに0〜4 @table.combat.power
  protection: 防具・装甲の段階 + 遮蔽物の段階（合計4まで） @table.combat.armor @table.combat.cover
  cover: @rule.combat.cover
  damage: @rule.combat.damage_weight
  exclusive: 防具や盾で損害を減らす仕組みを個別ルールで別に定めている場合は、どちらか一方だけを使う
  individual_rules: 弾薬の管理や、武器ごとの細かい違い（射程、連射、命中しやすさなど）は個別ルールで定める
```

```toon
table.combat.power:
  name: 威力
  source_ref: ベーシックルール6.4節
  "0": 素手、棒きれなどの即席の武器
  "1": 刃物、鈍器、槍、弓、弩、拳銃
  "2": 小銃、散弾銃、機関銃などの小火器
  "3": 重機関銃、手榴弾などの爆発物、対物火器
  "4": 大砲、対戦車火器、航空機からの攻撃
```

```toon
table.combat.armor:
  name: 防具・装甲の段階
  source_ref: ベーシックルール6.4節
  "0": 平服
  "1": 革や金属の鎧、防刃衣、拳銃弾を止める程度の防弾衣
  "2": 小銃弾を止める防弾衣（防弾板入り）、装甲服
  "3": 軽装甲の車両
  "4": 戦車などの重装甲
```

```toon
table.combat.cover:
  name: 遮蔽物の段階
  source_ref: ベーシックルール6.4節
  light: +1 軽い遮蔽：茂み、木の柵、薄い壁、車の陰。姿は隠せるが、弾は抜けることがある
  hard: +2 堅い遮蔽：石や煉瓦の壁、土嚢、塹壕、城壁
  fortified: +3 強固な陣地：掩体壕、厚いコンクリートの防御施設
```

```toon
rule.combat.cover:
  name: 遮蔽物の扱い
  source_ref: ベーシックルール6.4節
  declare: そのターンにその陰にいる者にだけ効く。陰に入るかどうかは戦力ロールの前に宣言する
  restriction: 陰にいる者は、そのターン、近接攻撃と、前進や回り込みのように身をさらして動く行動をしない
  ranged_only: 離れた所からの攻撃（射撃、投擲、砲撃など）に効く。遮蔽物を越えてきた相手との近接戦には効かない。近接攻撃で得た攻撃戦力による損害は、遮蔽物を数えない防護で扱う
  heavy: 威力3以上の攻撃（爆発物や砲撃）には、軽い遮蔽は効かない
  degrade: 遮蔽物の段階より威力が2以上高い攻撃で損害を受けたターンが終わると、GMはその遮蔽物を1段階下げてよい
```

```toon
rule.combat.damage_weight:
  name: 損害の重さ
  source_ref: ベーシックルール6.4節
  power_of_attack: 攻撃戦力は、それを得た参加者の武器の威力を持つ
  cancel: 防御戦力は、威力の低い攻撃戦力から打ち消す
  remaining: 打ち消されずに残った攻撃戦力が損害になり、損害1点ごとに元の攻撃戦力の威力を持つ
  count: 割り振るとき「威力 - 受ける者の防護」の差で数える @table.combat.power_difference
  who: 割り振るのは通常どおり受ける側。重い損害をどの者に受けさせるかも受ける側が選ぶ（防護の高い者が前に立って重い損害を受け止める）。割り振れる相手がいない損害は消える @rule.combat.allocation
  example: 人間（耐久2）が生身で小銃に撃たれると損害1点で重症・戦闘不能。遮蔽物の陰なら同じ1点でも軽傷。生身で砲撃を受けると損害1点で即死し得る
  mass: 大規模戦闘では部隊にも防護を付ける。部隊の防護は兵の標準的な防具の段階 + 部隊がいる陣地の遮蔽物の段階。部隊の損害容量に入る点数も同じ表で数える @rule.mass.damage
```

```toon
table.combat.power_difference:
  name: 威力−防護による損害1点の扱い
  source_ref: ベーシックルール6.4節
  rows[5]{difference,count}:
    "+4以上","3点として数える"
    "+2〜+3","2点として数える"
    "-1〜+1","1点のまま（通常）"
    "-2","2点で1点と数える。1点だけを割り振っても傷にならない"
    "-3以下",その者には割り振れない
```
