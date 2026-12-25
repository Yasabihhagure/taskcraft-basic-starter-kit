# TaskCraft TRPG ベーシックルール TARS化：行為判定とストレスチェック

担当範囲：第4節「行為判定」（4.1対抗判定を含む）、第7節「ストレスチェック」。出典：TaskCraftTRPG_ベーシックルール.md v1.7。
形式：TARS 1.0.0 / TOON。判定は logic キー、参照は @UID。

## 4. 行為判定

```toon
rule.check.action:
  name: 行為判定
  source_ref: ベーシックルール第4節
  trigger: 行為の成否が物語に影響するとき
  logic: 2d6 + スキルレベル + 特徴補正 + 状態補正 + 状況補正 >= 難易度
  state_modifier: 体調と精神の状態補正。判定に関係するときだけ足す（GMが決める） @rule.state.modifier
  situation: 状況補正は、道具、天候、相手の妨害、小行動（@rule.activity.definition）など、その場の事情による補正。GMが決める
  exception: 生活判定（@rule.daily.living_check）や上昇判定（@rule.skill.advance_check）のように、式を別に定めている判定は、その式に従う
  skill: @rule.character.skill_level
  trait_modifier: @rule.character.trait_modifier
  difficulty: @table.check.difficulty
  result: @rule.check.result
  critical: @rule.check.critical
  adjust: 難易度の数値は目安であり、個別ルールで調整してよい
```

```toon
table.check.difficulty:
  name: 難易度の目安
  source_ref: ベーシックルール第4節
  easy: 6 易しい。素人でも何とかなる
  normal: 8 標準。一人前なら大抵できる
  hard: 10 難しい。熟練者でも失敗し得る
  very_hard: 12 極めて難しい。達人級の仕事
```

```toon
rule.check.result:
  name: 判定結果の4段階
  source_ref: ベーシックルール第4節
  great_success: 追加の利益が得られる @rule.check.critical
  success: 補正後のロール >= 難易度
  failure: 補正後のロール < 難易度
  great_failure: 追加の不利益が生じる @rule.check.critical
```

```toon
rule.check.critical:
  name: 大成功と大失敗
  source_ref: ベーシックルール第4節
  great_success: 補正後のロール >= 12、または補正前のロール == 12
  great_failure: 補正前のロール == 2、または補正後のロール <= 2
  priority: 大成功と大失敗は難易度との比較より優先する。補正前12なら難易度に届かなくても大成功、補正前2なら補正で難易度に届いても大失敗
```

## 4.1 対抗判定

```toon
rule.check.opposed:
  name: 対抗判定
  source_ref: ベーシックルール4.1節
  trigger: キャラクターどうしが直接競うとき（競走、腕相撲、忍び込む者と見張りなど）
  logic: 競う者がそれぞれ 2d6 を振り、スキルレベル + 特徴補正 + 状態補正 + 状況補正 を足して比べる。難易度は使わない。補正は行為判定と同じ @rule.check.action
  skill: 各自の行為に合うスキルを使う。互いに違っていてもよい
  compare: まず結果を 大成功 > 通常（大成功でも大失敗でもない） > 大失敗 の順で比べる（@rule.check.critical）。同じ段階なら補正後のロールが大きい方が勝つ
  tie_contested: 一方が仕掛け、もう一方が防ぐ場面（忍び込む、嘘をつく、物を奪うなど）で比べても同じなら、状況は変わらず、仕掛けた側の負け
  tie_equal: 対等な競争で比べても同じなら、引き分け（同着）。決着が要るなら同点の者だけで振り直す
  effect: 大成功で勝った者は追加の利益を得る。大失敗した者には、勝敗にかかわらず追加の不利益が生じる
  many: 3人以上の競争は、全員が1回ずつ振り、compare の比べ方で順位を決める。同点は tie_contested か tie_equal に従う。1人の仕掛けを複数で防ぐときは、防ぐ側をチームとして扱う
  team: チームの競争は、代表者1人が振り、手伝う者1人につき+1（最大+3）を足す
  long: 長い勝負で実力の差を出したいときは、先に2勝した側の勝ち。引き分けは数えない
  with_difficulty: やり遂げること自体が難しい競争（崖登りの競争など）は、難易度も決め、同じロールで行為判定の成否も決める（大成功と大失敗は難易度との比較より優先）。失敗した者はやり遂げられず、成功した者の間で順位を決める。全員が失敗したら勝者なし
  simple: GMが手早く済ませたいときは、NPCは振らず、PCだけが行為判定を行う。難易度は、PCが仕掛ける側のときと対等な競争では 8 + NPCのスキルレベル + NPCの補正、PCが防ぐ側のときは 7 + NPCのスキルレベル + NPCの補正。NPCの補正は特徴、状態、状況の補正の合計。この判定の大成功は補正前のロールが12のときだけ。大失敗はふつうの行為判定と同じ
  work: 作業の競争は対抗判定ではなく、それぞれが同じ内容のタスクを進める。早さの勝負なら先に完了した方、出来の勝負なら最終品質の高い方が勝つ。同じなら引き分け @rule.task.progress
  combat: 相手を傷つける争いは戦闘で扱う @rule.combat.flow
```

## 7. ストレスチェック

```toon
rule.stress.check:
  name: ストレスチェック
  source_ref: ベーシックルール第7節
  trigger: 無理をしたとき。働きすぎ、魔法や異能の使用、損害を受けたとき、過酷な環境など
  target: 体調または精神 @rule.state.scale
  logic: 行為判定と同じ式（@rule.check.action）。関連する特徴やスキルがあれば補正
  difficulty: 標準8を基本とし、負荷に応じてGMが調整する @table.check.difficulty
  failure: 対象の状態が1段階悪化する @rule.state.transition
  great_failure: 体調と精神の両方が悪化してもよい
  used_by: @rule.combat.magic_stress @rule.combat.turn_end @rule.daily.no_rest @rule.mass.fatigue
```
