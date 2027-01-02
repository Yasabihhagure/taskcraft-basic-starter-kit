# TaskCraft TRPG ベーシックルール TARS化：日常生活・所持品と経済状態・スキルの成長

担当範囲：3.8節「所持品と経済状態」、第8節「日常生活とイテレーション」（生活判定、小行動を含む）、第9節「スキルの成長」。出典：TaskCraftTRPG_ベーシックルール.md v1.8。
形式：TARS 1.0.0 / TOON。

## 3.8 所持品と経済状態

```toon
rule.item.categories:
  name: 所持品のまとまり
  source_ref: ベーシックルール3.8節
  principle: 持ち物は1つずつ数えず、まとまりで内容を短く書く。お金は通貨ではなく経済状態で表す @table.economy.levels
  notation: 〈仕事道具：大工道具一式〉〈日用品〉〈武器：拳銃〉〈思い出の品：祖父の懐中時計〉
  individual_rules: 通貨や値段を細かく扱いたい世界では、個別ルールで定める
  categories: @table.item.categories
  effects: @rule.item.effects
```

```toon
table.item.categories:
  name: 所持品のまとまり
  source_ref: ベーシックルール3.8節
  categories[5]{name,contents,at_creation}:
    仕事道具,職業（生業）とスキルに必要な道具一式。何の道具かを書き添える,作成時、主な職業の仕事道具を1つ持つ
    日用品,衣服、寝具、食器、洗面道具など、暮らしに要る身の回りの品,作成時、誰でも持つ
    旅道具,野外で寝泊まりし、長く移動するための品（天幕、携帯食、水筒、雨具など）,旅や野外の暮らしをする職業なら作成時に持つ
    武器・防具,職業や経歴で持つ武器と防具。何かを書き添える。威力と防護を使うならその段階も書く（@rule.combat.power_protection）,職業や経歴による
    特別な品,家宝、形見、手紙、秘密の鍵など、物語の種になる品,作成時に1つまで
```

```toon
rule.item.effects:
  name: 所持品の効果
  source_ref: ベーシックルール3.8節
  no_tools: 仕事道具がないと、専門的な作業はできないか、判定に-1（GMが決める）
  no_daily_goods: 日用品がないと、休息で回復しない（野宿や着の身着のままの暮らし） @rule.daily.rest
  consumables: 消耗品（食料、弾、薬、燃料など）は原則として数えない。物語のうえで尽きそうなときにGMが場面として扱う。数えたい世界では個別ルールで定める
  quality: 良い品や質の悪い品はまとまりに書き添える（〈仕事道具：名工の大工道具〉）。良い道具を使う判定には、GMが状況補正+1を与えてよい
  poor_quality: 特に質の悪い道具（安物、古くて傷んだ品、間に合わせの品）を使う判定には、GMが状況補正-1を与えてよい（v1.5）
  borrow: 買う代わりに借りる・レンタルすることもできる @rule.economy.borrow
```

```toon
table.economy.levels:
  name: 経済状態と生活水準の補正
  source_ref: ベーシックルール3.8節
  note: 補正は療養と生活判定に足す（@rule.daily.recuperation @rule.daily.living_check）
  levels[5]{level,living,modifier}:
    極貧,その日の食べ物にも困る。住まいは無いか、雨風をしのぐのがやっと,"-2"
    貧しい,食べてはいけるが、余裕がない。安い住まい,"-1"
    普通,人並みに暮らせる。少しの蓄えがある,0
    裕福,暮らしに困らず、贅沢もできる。良い住まいと蓄え,"+1"
    富豪,屋敷や財産を持ち、人を雇える,"+1。使用人や財産で、物語のうえでできることが増える"
```

```toon
rule.economy.start:
  name: 作成時の経済状態
  source_ref: ベーシックルール3.8節
  standard: 普通
  choose: 職業や経歴、特徴に合わせて、GMと相談して貧しい〜裕福の間で決めてよい（〈良家の出〉なら裕福、〈借金がある〉なら貧しい、など）
  random: @table.economy.start_roll
  limit: 極貧と富豪から始めるのは、GMが認めたときだけ
```

```toon
table.economy.start_roll:
  name: 作成時の経済状態（1d6）
  source_ref: ベーシックルール3.8節
  "1": 極貧
  "2-3": 貧しい
  "4-5": 普通
  "6": 裕福
```

```toon
table.economy.price:
  name: 値段の段階
  source_ref: ベーシックルール3.8節
  note: 品物やサービスの値段を、経済状態と同じ物差しの段階で表す
  levels[5]{level,examples}:
    極貧（ごく安い）,一食、安い消耗品、乗合の運賃
    貧しい（安い）,安い道具、古着、安宿の1週間
    普通,仕事道具一式、良い服、ふつうの武器、旅道具
    裕福（高い）,乗騎や乗り物、良い武器と防具、家具一式、高価な治療
    富豪（非常に高い）,家、店、船、大きな商い
```

```toon
rule.economy.purchase:
  name: 買い物
  source_ref: ベーシックルール3.8節
  at_or_below: 自分の経済状態以下の段階の品は判定なしで買える。同じ段階の品を1イテレーションに何度も買うなら、GMは2回目からを1段階上の品として扱ってよい
  one_above: 1段階上の品は買えるが、蓄えを使い切る。買うと経済状態が1段階下がる
  two_or_more_above: そのままでは買えない。借金、出資、分割払い、仲間と出し合う（同じ段階の者2人で1段階上として扱う）など、物語の工夫が要る
  bargain: 値引きの交渉は〈交渉〉か〈商売〉で判定（難易度8）。成功すれば、1段階上の品を買っても経済状態が下がらない @rule.check.action
  resources: タスクに必要な資源もこの値段の段階で表してよい @rule.task.elements
  borrow: 買う代わりに借りる・レンタルする @rule.economy.borrow
```

```toon
rule.economy.borrow:
  name: 借りる・レンタル
  source_ref: ベーシックルール3.8節（v1.5）
  borrow: 家族、知人、勤め先などから、ただで借りる。持ち主が快く貸すかどうかはGMが決め、渋るときは〈交渉〉で判定（難易度は相手との間柄で6〜8） @rule.check.action
  borrow_return: 借りた品は返す。壊したり、なくしたりしたら、その品の値段の段階で買って弁償するか、物語のうえで埋め合わせる
  borrow_quality: 古い品や、持ち主の癖が付いた品は、GMが質の悪い品（-1）や手間（タスクの作業量+1など）として扱ってよい @rule.item.effects
  rental: 店や業者から決まった期間だけ借りる（乗り物、衣装、道具、部屋など）。値段は買うときより1段階安い段階（極貧の品は極貧のまま）で、払い方は買い物と同じ @rule.economy.purchase
  rental_quality: 品質は標準で、補正は付かない
  rental_period: 期間が過ぎたら返す。延ばすならもう一度払う。汚したり壊したりしたときの追加の支払いは、GMが値段の段階で決める
  notation: 所持品に「（借り物）」と書き添え、返したら消す
```

```toon
rule.economy.change:
  name: 経済状態の変化
  source_ref: ベーシックルール3.8節
  keep: 職業別日常作業をしたイテレーションは、経済状態を保つ @rule.daily.work
  decline: 2イテレーション続けて収入になる仕事をしなかったら、1段階下がる。裕福と富豪は、財産から収入があるなら下がらない（GMが決める）
  rise: 大きな稼ぎや報酬は「経済状態を1段階上げる」のように段階で表す。職業別日常作業の大成功が2回たまったときは1段階上がる（@rule.daily.work）。昇進や商売の成功などの出来事があったときも、GMは1段階上げてよい
  floor: 極貧からさらに下がることはない。極貧のまま暮らすと、生活判定で体調や精神が悪くなりやすい（補正-2） @rule.daily.living_check
```

## 8. 日常生活とイテレーション

```toon
rule.daily.iteration:
  name: イテレーション
  source_ref: ベーシックルール第8節
  period: 1週間（標準）
  levels: 時間の区切りは3段。イテレーションを行動（最大3つ）に分け、行動の中を細かく見たいときだけコマに分ける。コマで進めるあいだは、1コマごとに何をするかを選ぶ。3つの段は、それぞれ役割が違う
  lengths: 標準の長さは、イテレーションが1週間、行動が2〜3日、コマが2〜3時間。物語の進み方に合わせて、シナリオや個別ルールで変えてよい。行動1回が何コマに当たるかも変わる
  actions: 1イテレーションに最大3つの行動を実行できる。理想は作業2つと休息1つ
  action_length: 1回の行動は2〜3日（標準）
  monthly: 物語の時間の流れが長い場合や、給料が月払いの世界では、1か月を1イテレーションとしてもよい。行動の数（最大3つ）と考え方は同じで、1回の行動が約10日
  monthly_conversion: 収入、生活費、訓練の経験などの換算は個別ルールで定める
  action_types: @rule.daily.rest @rule.daily.recuperation @rule.daily.training @rule.daily.work
  end_of_iteration: @rule.daily.living_check @rule.daily.no_rest @rule.skill.growth
  between_actions: 行動と行動の合間に、行動の枠を使わない小行動を行える @rule.activity.definition
  time_slot: 旅の1日や行事は、行動の代わりに時間帯（コマ）で進めてよい @rule.daily.time_slot
  incapacitated: 体調が行動不能、または精神が気絶のキャラクターは休息と療養しか選べない @rule.state.incapacitated
```

```toon
rule.daily.rest:
  name: 休息
  source_ref: ベーシックルール第8節
  logic: 判定なし
  effect: 体調と精神が1段階回復する
  cap: 通常を超えて回復するかどうかは個別ルールで定める
  requirement: 日用品がないと休息で回復しない @rule.item.effects
```

```toon
rule.daily.recuperation:
  name: 療養
  source_ref: ベーシックルール第8節
  purpose: 傷病タグの回復を図る @rule.injury.tag
  logic: 行為判定。難易度は標準（8）。治療者の〈医学〉か〈薬学〉と、生活水準の補正（@table.economy.levels）を足す
  great_success: 2段階回復
  success: 1段階回復
  failure: 変化なし
  great_failure: 1段階悪化
```

```toon
rule.daily.training:
  name: 訓練
  source_ref: ベーシックルール第8節
  purpose: スキルの経験を得る @rule.skill.growth
  target: 訓練するスキルを1つ決める
  logic: 本人が 2d6 + 指導者の〈教導〉のレベル + 教材の補正 + 特徴補正 + 状態補正 >= 8
  excluded: 本人の、訓練するスキルのレベルは足さない
  materials: 教材の補正は、良い教本や設備があれば+1
  requirement: 指導者や教材が要るかどうかは、GMがスキルに合わせて決める
  great_success: 経験2
  success: 経験1
  failure: 変化なし
  great_failure: 体調か精神が1段階悪化
```

```toon
rule.daily.work:
  name: 職業別日常作業
  source_ref: ベーシックルール第8節
  definition: 職業に応じた日常の仕事
  logic: 2d6 + 主な仕事のスキルレベル + 特徴補正 + 状態補正 + 状況補正 >= 6
  adjust: 店や職場の事情で、シナリオや個別ルールが難易度を変えてよい
  economy: 結果にかかわらず、これをしたイテレーションは経済状態を保つ @rule.economy.change
  great_success: 大成功が2回たまるごとに経済状態が1段階上がる（上がったら回数は0に戻す）
  great_failure: 仕事上のトラブルが起き、GMが場面にする（収入は失わない）
  support: 手伝う者は1人につき+1（最大+3）。手伝った者も、そのイテレーションの収入になる仕事をしたことになる
```

```toon
rule.daily.no_rest:
  name: 休息しなかったイテレーション
  source_ref: ベーシックルール第8節
  condition: イテレーション中に一度も休息しなかった
  effect: ストレスチェックを行う @rule.stress.check
```

```toon
rule.daily.living_check:
  name: 生活判定
  source_ref: ベーシックルール第8節
  timing: イテレーションの終わりに1回。行動の枠（最大3つ）は使わない。冒険やシナリオで日数が進んだイテレーションも行う。体調が行動不能、または精神が気絶のキャラクターも行う
  logic: 2d6 + 生活水準の補正 + 関連する特徴の補正 >= 6
  living_modifier: 経済状態で決まる（極貧-2、貧しい-1、普通0、裕福と富豪+1） @table.economy.levels
  trait: 〈楽観的〉〈頑丈〉〈病弱〉〈心配性〉など、暮らしの中での心身の強さに関わる特徴。+1か-1まで @rule.character.trait_modifier
  excluded: スキルは足さない。体調と精神の状態補正も足さない
  great_success: 体調と精神が1段階回復。上限は好調（休息では届かない好調まで上がれる）
  success: 体調と精神が1段階回復。上限は通常
  failure: 変化なし
  great_failure: 体調か精神が1段階悪化（どちらかは、そのイテレーションの暮らしぶりに合わせてGMが決める）
  critical: 大成功・大失敗は @rule.check.critical。補正後2以下も大失敗なので、極貧（-2）では補正前4以下で悪化する
  injury: 生活判定は傷病タグを治さない。傷病タグは療養で治す @rule.daily.recuperation
  example: 経済状態が普通の職人は、体調が疲弊していた。生活判定で7+0=7となり成功し、体調は通常に戻った。精神は通常だったので変わらない
```

```toon
rule.daily.time_slot:
  name: 時間帯で進める場面
  source_ref: ベーシックルール第8節「時間帯で進める場面」（v1.5、v1.8）
  condition: 旅の1日、祭り、泊まりがけの行事のように、数時間ごとに状況が変わる場面。行動（2〜3日）の代わりに時間帯で細かく進めてよい
  unit: 時間帯のひと区切りを「コマ」と呼ぶ。1コマは2〜3時間が目安。区切り方（朝・昼・午後・夕方・夜など）と、何コマで場面が終わるかは、シナリオかGMが決める。眠っている時間はふつうコマに数えない
  short_slot: 数時間の出来事を細かく見せたいとき（飲み会の一席、緊急の対応）は、1コマを30分などに短くしてよい。作業量は、短くした1コマを単位として、何回分の仕事になるかで決める。疲れによるストレスチェックをいつ、何回行うかは、シナリオで決める @rule.stress.check
  per_slot: キャラクター1人は1コマに次のどれか1つを行う：タスクの進捗判定を主要担当者として1回（経過時間は1コマ。@rule.task.progress）／ほかの者の進捗判定の手伝い（サポート）／小行動を1つ（@rule.activity.procedure）／移動、食事、休憩など判定のない行為
  action_slot: コマで進めた日々は、まとめて行動1回（2〜3日）に当たる。1泊2日の旅なら、そのイテレーションの行動の1つを使ったものとして数える。数時間の場面だけをコマで進めるときや、1か月のイテレーションで山場の1日だけをコマで進めるときは、行動に数えなくてもよい（シナリオかGMが決める） @rule.daily.iteration
  night: 眠って夜を越しても、それだけでは休息にならない。夜の寒さや寝不足で状態が悪くなることはある（@rule.stress.check）。休息は行動の枠で取る @rule.daily.rest
  limit: 小行動の大きな効果（経験、状態の回復・上昇）の回数の制限は、そのイテレーションの中で数える
  living_check: 生活判定はイテレーションの終わりに行う @rule.daily.living_check
```

## 8. 小行動

```toon
rule.activity.definition:
  name: 小行動
  source_ref: ベーシックルール第8節「小行動」
  definition: 数時間で済むちょっとした行為。練習や勉強、料理、趣味、手紙、人と会うことなど、タスクにするほどではないが、キャラクターの暮らしと人柄を表す行為を扱う
  action_slot: イテレーションの行動の枠を使わない @rule.daily.iteration
  purpose: 仕事の合間に、キャラクターがどんな時間を過ごすかを見せる
  procedure: @rule.activity.procedure
  examples: @table.activity.examples
  mood_boost: @rule.activity.mood_boost
  creation: @rule.activity.creation
```

```toon
rule.activity.procedure:
  name: 小行動の回数と判定
  source_ref: ベーシックルール第8節「小行動」
  count_daily: 行動1回の合間に1人1つまで（1イテレーションに最大3つ）。プレイヤーは「この日の夜は何をするか」を短く宣言し、GMは手早く処理する
  count_monthly: 1か月のイテレーションでも、行動の合間に1つずつ（最大3つ）。1回の小行動は、その期間に何度か通ったり続けたりしたことを表すと考えてよい
  count_outside_iteration: 旅や泊まり込みの仕事など、イテレーションの外で日数が進む場面では、1日の終わりに1人1つまでを目安とする
  count_time_slot: 時間帯で進める場面では、1コマに1人1つまで。小行動をしたコマは、タスクの判定や手伝いはできない @rule.daily.time_slot
  check: 小行動ごとに決めたスキルで行為判定を行う @rule.check.action。判定のない小行動もある
  logic: 2d6 + 関連スキルレベル + 特徴補正 + 状況補正 >= 6
  difficulty: 6を基本とし、難しいものだけ8
  no_skill: スキルを持っていなくても、GMが認めれば補正なしで振ってよい @rule.character.skill_level
  effect_size: 小行動の効果はタスクより小さい。基本は「次の1回の関連する判定に状況補正+1」
  effect_duration: そのイテレーションの終わりまで有効。使ったら消える
  stacking: 同じ判定に小行動の+1を重ねることはできない
  major_effect_limit: 経験を得る、体調や精神を回復させる・上げる、といった大きな効果は、それぞれ1人につき1イテレーションに1回まで
  great_failure: 道具を傷める、食材を無駄にする、悪い噂が立つなど、小さな失敗をGMが演出する。表に書いたもの以外は、数値の不利益は付けない
  cost: お金のかかる小行動は、値段の段階で払う @table.economy.price @rule.economy.purchase
  vs_task: 大きな成果が欲しいときは、行動の枠を使ってタスクとして行う
  small_task: シナリオで、趣味の作品や人との関係のような小さなタスクを定め、小行動でその進捗を進めることにしてもよい。その場合は、小行動の判定をそのタスクの進捗判定として扱い（@rule.task.progress）、難易度はそのタスクの基本難易度とする
```

```toon
table.activity.examples:
  name: 小行動の例
  source_ref: ベーシックルール第8節「小行動」
```

# 小行動／スキル／成功／大成功
practice 自主練習／戦いや体を使うスキル／次の戦力ロールか、体を使う判定に+1／そのスキルに経験1
study 勉強・読書／〈学問〉〈語学〉など／次の訓練の判定か、知識の判定に+1／そのスキルに経験1
hobby 趣味に打ち込む／趣味に合うスキル（〈芸術〉〈工作〉〈運動〉など）／次の精神のストレスチェックに+1／精神が1段階上がる（通常を超えてよい）
performance 演奏・歌・語り／〈芸能〉／聞いた仲間の、次の精神のストレスチェックに+1／聞いた仲間の精神が1段階上がる（通常を超えてよい）
cooking 料理／〈料理〉／食べた仲間（4人まで）の、次の体調のストレスチェックに+1／加えて、食べた仲間の次の生活判定に+1
maintenance 手入れ・修繕／〈工作〉〈機械〉／傷んだ道具や乗り物のうち、簡単な傷み1つを直す（どの傷みが簡単かはGMが決める）／加えて、その道具を使う次の判定に+1
gossip 噂話・聞き込み／〈交渉〉／噂を1つ得る／依頼や手がかりを1つ得る
prayer 祈り・瞑想／〈宗教〉／次の精神のストレスチェックに+1／精神が1段階上がる（通常を超えてよい）
letter 手紙・連絡／〈事務〉か〈芸術〉／家族や知人との関係を保つ／返事が届き、GMが小さな助け（情報、品物、紹介など）を与える
gambling 遊び・賭け事／〈交渉〉／気晴らしになる。次の精神のストレスチェックに+1／勝ちが込む。このイテレーションの買い物1回を、1段階安い品として扱える。大失敗では負けが込み、次の生活判定に-1
animal_care 動物の世話／〈農業〉〈操縦〉など／動物や乗騎を使う次の判定に+1／加えて、その動物の怪我や疲れを1段階癒やす
companionship 語らい・交友／判定なし／大切な人との場面を演じる。GMは次の関連する判定に+1を与えてよい／―
state_cap 小行動の大成功で体調や精神が上がるときは、通常を超えて、最上段（体調は絶好調、精神は高揚）まで上がってよい
limit 経験を得る大成功と、状態が上がる大成功は、それぞれ1人につき1イテレーションに1回まで（@rule.activity.procedure）

```toon
rule.activity.mood_boost:
  name: 気分を高める小行動
  source_ref: ベーシックルール第8節「気分を高める小行動」
  principle: 宴会や祭り、湯浴みは、仲間と一緒に体調や精神を「通常」より上に引き上げられる機会である。判定がないか、成功するだけで状態が上がる
  table: @table.activity.mood_boost
  limit: 気分を高める小行動で状態が上がるのは、1人につき1イテレーションに1回まで。小行動の大成功による回復と合わせて数える
  decline: 上がった状態は、ほかの状態と同じく、ストレスチェックの失敗などで下がる @rule.stress.check
```

```toon
table.activity.mood_boost:
  name: 気分を高める小行動の一覧
  source_ref: ベーシックルール第8節「気分を高める小行動」
```

# 小行動／条件・費用／判定／成功／大成功／大失敗
feast 宴会・打ち上げ／仕事の達成、祭り、勝利などのきっかけがあること。費用は参加者それぞれが払う（居酒屋程度なら貧しい、ごちそうなら普通の段階の品として、@table.economy.price）／主催する1人が〈接客〉〈料理〉〈芸能〉〈交渉〉のどれかで判定。難易度8／参加者全員の精神が1段階上がる（上限は高揚）／加えて、体調も1段階上がる（上限は好調）／飲みすぎや喧嘩で、参加者全員が翌日に体調のストレスチェックを行う
festival 祭り・行楽／祭りの時期や、行楽の機会があること。費用は自由／なし／精神が1段階上がる（上限は好調）／―／―
bathing 湯浴み・温泉／浴場や温泉のある土地。公衆浴場なら極貧、温泉宿に泊まるなら普通の段階／なし／体調が1段階上がる（上限は好調）／―／―

```toon
rule.activity.creation:
  name: 小行動の作り方
  source_ref: ベーシックルール第8節「小行動の作り方」
  skill: 小行動に合ったスキルを1つか2つ選ぶ
  difficulty: 6を基本とし、難しいものだけ8
  effect: 「次の1回の関連する判定に+1」を基本とする。状態の回復や上昇、経験、経済状態や買い物に関わる効果は、大成功のときや特別な条件のときに限り、回数の制限に含める
  individual_rules: 個別ルールでは、世界に合わせて小行動の表を詳しく定めてよい（例：異世界ファンタジー個別ルール第13章。個別ルールのプラグインは別のシステムで、単独で完結している）
```

## 9. スキルの成長

```toon
rule.skill.growth:
  name: 経験
  source_ref: ベーシックルール第9節
  gain: スキルを使った判定で大成功すると、そのスキルに経験1。訓練でも経験を得られる @rule.daily.training
  threshold: 経験が現在のレベル×10（レベル0は5）に達したら、イテレーション終了時に上昇判定 @rule.skill.advance_check
  max_level: 5を超えない
  requirement: 標準スキル一覧（@rule.skill.standard_list）のスキルには習得の条件はない。個別ルールでは、習得に条件のあるスキル（魔法、異能など）を定めてよい
  adjust: 経験の必要量と上昇判定の難易度は、個別ルールで調整してよい
```

```toon
rule.skill.advance_check:
  name: スキルレベル上昇判定
  source_ref: ベーシックルール第9節
  logic: 2d6 + 学習に関係する特徴の補正 >= 8 + 現在レベル
  excluded: スキルレベルと状態補正は足さない
  success: レベル+1
  always: 成否にかかわらず経験は0に戻る
```
