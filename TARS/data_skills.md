# TaskCraft TRPG ベーシックルール TARS化：標準スキル一覧

担当範囲：3.6節「標準スキル一覧」（8分類41スキル）。出典：TaskCraftTRPG_ベーシックルール.md v1.2。
スキルの取得は @rule.character.skill_points、成長は @rule.skill.growth を参照。
スキルは分類ごとに表形式 `skills[N]{name,description}:` で書く（name は〈スキル名〉）。

## 3.6 標準スキル一覧

```toon
rule.skill.standard_list:
  name: 標準スキル一覧
  source_ref: ベーシックルール3.6節
  definition: ベーシックルールで使うスキルの標準の名前と内容。道具や技術の名前ではなく、することで分けてある
  adjust: 時代や世界に合わないスキルは外し、要るスキルは足してよい
  new_skill: 一覧にない技術が必要になったときは、GMの許可を得て新しいスキルを作ってよい。作る前に、読み替えられるスキルがないか確かめる
  field: @rule.skill.field
  world_specific: 魔法、異能、超科学など、世界ごとの法則に関わるスキルは個別ルールで定める
  categories: 戦い、体と移動、知識、人との関わり、医療、作る・直す・暮らす、商売と組織、専門家のスキル
  tables: @table.skill.combat @table.skill.body @table.skill.knowledge @table.skill.social @table.skill.medical @table.skill.craft @table.skill.commerce @table.skill.special
  creature_skills: @rule.skill.creature_note
```

```toon
rule.skill.field:
  name: 分野を書き添えるスキル
  source_ref: ベーシックルール3.6節
  notation: 〈近接武器：刀剣-2〉〈操縦：自動車-1〉のように分野を添えて取る
  separate: 分野が違えば別のスキルとして扱う
  near_field: 近い分野で判定するときは、GMが認めればレベルを1下げて使ってよい（〈操縦：自動車-2〉で大型の貨物車を運転するならレベル1として振る）
```

```toon
table.skill.combat:
  source_ref: ベーシックルール3.6節「戦い」
  skills[7]{name,description}:
    〈格闘〉,素手で戦う。殴る、蹴る、組み付く、投げる
    〈近接武器〉,刃物、鈍器、槍など、手に持って振るう武器で戦う。分野を書き添えてもよい（〈近接武器：刀剣〉など）
    〈射撃〉,弓、弩、銃など、離れた所から射る・撃つ武器で戦う。狩りにも使える。分野を書き添えてもよい（〈射撃：弓〉〈射撃：銃〉など）
    〈投擲〉,石、投げ槍、手榴弾などを投げて当てる
    〈重火器〉,大砲、重機関銃、爆発物など、据え付けたり複数人で扱ったりする武器を使う。爆発物を仕掛ける、外す
    〈戦術〉,戦いの流れを読み、人を指揮する。イニシアチブ（@rule.combat.initiative）、大規模戦闘の指揮と士気判定（@rule.mass.initiative @rule.mass.morale）に使う
    〈警備〉,見張り、巡回、不審者の発見と取り押さえ
```

```toon
table.skill.body:
  source_ref: ベーシックルール3.6節「体と移動」
  skills[5]{name,description}:
    〈運動〉,走る、跳ぶ、登る、泳ぐ。体を使った動き全般
    〈隠密〉,忍び歩き、隠れる、尾行する、スリを働く
    〈操縦〉,乗騎や乗り物を操る。分野を書き添える（〈操縦：馬〉〈操縦：船〉〈操縦：自動車〉〈操縦：飛行機〉など）
    〈生存〉,野外で寝泊まりし、飢えや寒さ、危険の中で生き延びる。火起こし、水や食料の確保、旅の段取り
    〈探索〉,場所や物を調べる。痕跡を追う、罠や隠された物を見つける
```

```toon
table.skill.knowledge:
  source_ref: ベーシックルール3.6節「知識」
  skills[5]{name,description}:
    〈学問〉,学んで得た知識。分野を書き添える（〈学問：歴史〉〈学問：数学〉〈学問：生物〉など）
    〈語学〉,母語でない言葉を話し、読み書きする。言語の名前を書き添える
    〈地理〉,土地、道、地域の事情を知っている。道を選ぶ、目的地までの日数を見積もる
    〈宗教〉,教えや儀式、祭礼、死者の弔い方の知識
    〈鑑定〉,品物の真贋、価値、素性を見極める
```

```toon
table.skill.social:
  source_ref: ベーシックルール3.6節「人との関わり」
  skills[8]{name,description}:
    〈交渉〉,説得、値切り、取引、聞き込み
    〈洞察〉,相手の本心や嘘を見抜く、場の空気を読む
    〈礼儀作法〉,上流の場や儀礼の場で、ふさわしく振る舞う
    〈芸能〉,歌、楽器、踊り、語り、演技で人を楽しませる
    〈教導〉,人に教える。訓練の判定の補正になる @rule.daily.training
    〈接客〉,客をもてなす。店や宿、酒場で働く
    〈変装〉,姿や声、身分を偽る
    〈開錠〉,錠前や警報の仕掛けを外す、罠を外す
```

```toon
table.skill.medical:
  source_ref: ベーシックルール3.6節「医療」
  skills[3]{name,description}:
    〈医学〉,診察と治療。療養の判定の補正になる @rule.daily.recuperation
    〈薬学〉,薬を見分け、調合する。解毒もできる。療養の判定の補正になる @rule.daily.recuperation
    〈応急手当〉,止血、包帯、骨折の固定など、その場での手当て
```

```toon
table.skill.craft:
  source_ref: ベーシックルール3.6節「作る・直す・暮らす」
  skills[8]{name,description}:
    〈工作〉,木工、金属加工、裁縫など、手で物を作る、直す。分野を書き添えてもよい（〈工作：鍛冶〉〈工作：裁縫〉など）
    〈機械〉,機械、乗り物、仕掛けを整備し、直し、組み立てる
    〈建築〉,家や橋を建てる、土木工事
    〈芸術〉,絵、彫刻、文章、意匠など、見せるための物を作る
    〈農業〉,畑を耕し、作物を育てて収穫する。家畜の世話も含む
    〈料理〉,料理を作る、食材を保存する
    〈家事〉,掃除、洗濯、家の切り盛り
    〈労働〉,荷運びなど、特別な技術の要らない力仕事を長く続ける
```

```toon
table.skill.commerce:
  source_ref: ベーシックルール3.6節「商売と組織」
  skills[4]{name,description}:
    〈商売〉,仕入れ、販売、相場を読む
    〈事務〉,帳簿、文書の作成、記録の整理
    〈管理〉,人と作業を割り振り、計画を立てる。タスクの分割に使う @rule.task.split
    〈行政〉,役所の仕事、法や決まりの運用、町や組織の運営
```

```toon
table.skill.special:
  source_ref: ベーシックルール3.6節「専門家のスキル」
  skills[1]{name,description}:
    〈専門技能〉,上の分け方に収まらない専門家の技術。分野を書き添える（〈専門技能：錬金術〉〈専門技能：電子工学〉〈専門技能：宇宙航法〉など）
```

```toon
rule.skill.creature_note:
  name: 動物や機械の戦い方のスキル
  source_ref: ベーシックルール3.6節
  rule: 動物や機械の戦力ロールに使うスキル（〈牙〉〈爪〉〈体当たり〉など）は一覧に含めない。その生き物や機械なりの戦い方を表す名前を付ける
```
