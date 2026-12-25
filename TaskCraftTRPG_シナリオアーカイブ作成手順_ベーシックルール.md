# TaskCraft TRPG シナリオアーカイブ作成手順：ベーシックルール

現在の版：**v0.1**（2026-12-25）。対応する形式：`taskcraft-scenario` の formatVersion 1。

自分で作ったシナリオを、1つのzipファイル（シナリオアーカイブ）にまとめる手順です。アーカイブにすると、AI-GMに渡すファイルと画像がひとまとまりになり、ほかの人にも配れます。

シナリオの題材や組み立ての考え方は `TaskCraftTRPG_シナリオ作成ガイド_ベーシックルール.md` に、AI-GM用のファイルの書き方は `TaskCraftTRPG_AI向けTARS対応シナリオ作成ガイド_ベーシックルール.md` にあります。この手順は、シナリオが書き上がったところから始まります。

## 1. 流れ

1. 作業用のフォルダを作り、決まった名前でファイルを置く（第2章）
2. ファイルの中の、ほかのファイルを指す名前を直す（第3章）
3. `manifest.json` を書く（第4章）
4. zipにする（第5章）
5. 配る前に確かめる（第6章）

## 2. ファイルをそろえる

シナリオの題名のフォルダを作り、次の形に並べます。

```text
わたしのシナリオ/
├ manifest.json
├ README.md
├ AI-GM用プロンプト.md
├ meta_index.md
├ scenario.md
├ session_state_template.md
├ PCシート_人間用.md
├ PCシート_AI-GM用.md
├ タスクシート_人間用.md
├ タスクシート_AI-GM用.md
├ タスクカード_AI-GM用.md
└ images/
   ├ タスクフロー_プレイヤー用.png
   └ （立ち絵、風景、地図など）
```

AI向けのシナリオ作成ガイドの通りに作ったファイルは、名前の頭にシナリオ名が付いています。アーカイブでは、それを外します。

| 作成ガイドでの名前 | アーカイブでの名前 | 内容 |
|:---|:---|:---|
| `AI-GM用プロンプト.md` | 同じ | AI-GMの進行の指針。最初に読ませる |
| `＜名前＞_meta_index.md` | `meta_index.md` | シナリオの情報、外部参照、UIDの一覧 |
| `＜名前＞_scenario.md` | `scenario.md` | シナリオ本体（秘密を含む） |
| `＜名前＞_session_state.md` | `session_state_template.md` | 状態を記録するひな形。**名前の終わりが変わる** |
| `＜名前＞_PCシート_人間用.md`、`_AI-GM用.md` | `PCシート_人間用.md`、`PCシート_AI-GM用.md` | 作成済みPC |
| `＜名前＞_タスクシート_人間用.md`、`_AI-GM用.md` | `タスクシート_人間用.md`、`タスクシート_AI-GM用.md` | 工程の記録欄 |
| `＜名前＞_タスクカード_AI-GM用.md` | `タスクカード_AI-GM用.md` | タスクカード（作ったときだけ） |
| `＜名前＞_README.md` | `README.md` | 題名、人数、時間、使い方、ライセンス |
| `Images/` の画像 | `images/` に置く | **フォルダ名は小文字** |
| `＜名前＞_タスクフロー_プレイヤー用.png` | `images/タスクフロー_プレイヤー用.png` | プレイヤーに見せる流れの図（作ったときだけ） |

次のものは入れません。

- **GM用のタスクフロー図**。秘密が描いてあるので、プレイヤーに見せる画像と同じ場所に置かない。
- 人間用のシナリオ本文（Markdown、PDF）と、印刷用のタスクカード。人間のGMにも配りたいときは、別のzip（例：`わたしのシナリオ_人間GM用.zip`）にまとめる。
- 数値検証の記録、画像プロンプト、作図や試算のスクリプト、作業中のメモ。
- 遊んだときの状態ファイル。入れるのは、何も書き込んでいないひな形だけ。

`README.md` は、プレイヤーが先に開くことがあります。秘密を書かず、「`PCシート_人間用.md` と `タスクシート_人間用.md` のほかは開かないこと」と書いておきます。

## 3. ファイルの中の参照を直す

名前を変えたので、文書の中でほかのファイルを指しているところも合わせます。エディターの一括置換を使うと早く済みます。`＜名前＞` は自分のシナリオ名です。上から順に行います。

| 探す文字 | 置き換える文字 |
|:---|:---|
| `＜名前＞_タスクフロー_プレイヤー用.png` | `images/タスクフロー_プレイヤー用.png` |
| `＜名前＞_session_state.md` | `session_state_template.md` |
| `Images/` | `images/` |
| `＜名前＞_`（ファイル名の頭に付いているもの） | なし（消す） |

最後の行は、1つずつ確かめながら置き換えます。画像の名前がシナリオ名で始まっているとき（例：`喫茶ことり_外観.png`）は、消すと画像の名前と合わなくなります。

置き換えたあと、次の2点を見ます。

- **入れなかったファイルを指す文**が残っていないか。GM用の図、数値検証、人間用の本文などを指していたら、文を消すか、どこにあるかを書く。用意していない画像を指す行も消す。
- **ルールの場所**が `../../TARS/` になっているか。アーカイブは、ルール一式の `Scenarios/＜題名＞/` に展開して使う。そこから2つ上のフォルダに `TARS/` がある。

## 4. manifest.json を書く

`manifest.json` は、シナリオの題名、PC、工程、ファイルの一覧を、プログラムが読める形で書いたものです。文字コードは UTF-8 にします。

次の例を写して、自分のシナリオに書き換えてください。

```json
{
  "format": "taskcraft-scenario",
  "formatVersion": 1,
  "id": "my-bakery",
  "title": "わたしのシナリオ",
  "version": "1.0.0",
  "author": "作者の名前",
  "license": "CC BY 4.0",
  "rules": "TaskCraft TRPG ベーシックルール v1.7",
  "maxPlayers": 2,
  "meta": "1〜2人（ソロ可）・3時間・ベーシックルール v1.7",
  "blurb": "町のパン屋を、開店の日までに仕上げる。戦闘なし。",
  "cover": "images/店_外観.png",
  "pcs": [
    {
      "economy": "普通",
      "name": "山田花",
      "note": "24歳・パン職人。〈料理〉の担い手"
    }
  ],
  "processes": [
    {
      "max": 3,
      "name": "工程1 改装",
      "qualityLabel": "居心地",
      "qualityMax": 3,
      "progress": 0,
      "quality": 0
    },
    {
      "max": 2,
      "name": "工程2 届け出",
      "qualityLabel": "",
      "qualityMax": 0,
      "progress": 0,
      "quality": 0
    }
  ],
  "files": []
}
```

### 4.1 全体の項目

| 項目 | 書くこと |
|:---|:---|
| `format` | `taskcraft-scenario` のまま変えない |
| `formatVersion` | `1` のまま変えない |
| `id` | シナリオを見分ける短い名前。半角の英小文字、数字、ハイフンで付ける。ほかのシナリオと重ならないようにし、版を上げても変えない |
| `title` | 題名。zipのファイル名も同じにする |
| `version` | シナリオの版。最初は `1.0.0`。配ったあとに直したら上げる |
| `author` | 作者名。公開してよい名前にする |
| `license` | ライセンス |
| `rules` | 使うルールの名前と版 |
| `maxPlayers` | プレイヤーの最大人数（数字） |
| `meta` | 人数、時間などを1行で |
| `blurb` | あらすじを1〜3文で。プレイヤーも読むので、秘密を書かない |
| `cover` | 表紙にする画像。`images/` から書く。秘密の描かれていない画像を選ぶ |
| `files` | 入れるファイルの一覧。`manifest.json` 自身は書かない。第5章のスクリプトを使うと、自動で入る |

### 4.2 pcs（作成済みPC）

| 項目 | 書くこと |
|:---|:---|
| `name` | PCの名前 |
| `economy` | 開始時の経済状態の段階（`貧しい`、`普通` など）。書かないときは `""` |
| `note` | 年齢、職業、得意なことを短く |

### 4.3 processes（工程）

| 項目 | 書くこと |
|:---|:---|
| `name` | 工程の番号と名前 |
| `max` | 作業量（進捗がいくつで完了するか） |
| `progress` | 開始時の進捗。ふつうは `0` |
| `qualityLabel` | 品質の呼び名（`居心地`、`味` など）。品質のない工程は `""` |
| `qualityMax` | 品質の最大値。品質のない工程は `0` |
| `quality` | 開始時の品質。`0` にしておく |

同梱の2本では、品質が1から始まる工程でも、`quality` は `0` と書いてあります。開始時の品質の正本は `scenario.md` とタスクシートなので、そちらに必ず書いてください。人数や選択で作業量が変わる工程は、`max` に基本の値を書き、変わる条件は `scenario.md` に書きます。

### 4.4 書き方で間違えやすいところ

- 数字は `"` で囲まない（`"max": 3`）。文字は囲む。
- 項目の間には `,` を置き、最後の項目のあとには置かない。
- フォルダの区切りは `/` にする（`images/店_外観.png`）。`\` は使わない。

## 5. zipにする

`manifest.json` が、zipを開いてすぐの場所に来るようにします。フォルダごと圧縮すると一段深くなるので、**フォルダの中身を選んで**圧縮します。

### 5.1 スクリプトで作る（おすすめ）

Python 3.8以上があれば、次のスクリプトで、ファイルの一覧作り、点検、圧縮がまとめて済みます。追加のソフトは要りません。`make_archive.py` という名前で、シナリオのフォルダの**外**に保存します。

```python
import json, re, sys, zipfile
from pathlib import Path

sys.stdout.reconfigure(encoding="utf-8")
root = Path(sys.argv[1]).resolve()
REQUIRED = ["README.md", "AI-GM用プロンプト.md", "meta_index.md", "scenario.md",
            "session_state_template.md", "PCシート_人間用.md", "PCシート_AI-GM用.md",
            "タスクシート_人間用.md", "タスクシート_AI-GM用.md"]
KEYS = ["format", "formatVersion", "id", "title", "version", "author", "license",
        "rules", "maxPlayers", "meta", "blurb", "cover", "pcs", "processes"]
errors, warnings = [], []

mpath = root / "manifest.json"
m = json.loads(mpath.read_text(encoding="utf-8-sig"))
files = sorted((p.relative_to(root).as_posix() for p in root.rglob("*")
                if p.is_file() and p != mpath), key=lambda f: ("/" in f, f))

errors += [f"ファイルがない: {f}" for f in REQUIRED if f not in files]
errors += [f"manifest.json に項目がない: {k}" for k in KEYS if k not in m]
if m.get("format") != "taskcraft-scenario" or m.get("formatVersion") != 1:
    errors.append("format か formatVersion が違う")
if m.get("cover") not in files:
    errors.append(f"表紙の画像がない: {m.get('cover')}")
for p in m.get("processes", []):
    for k in ("max", "qualityMax", "progress", "quality"):
        if type(p.get(k)) is not int:
            errors.append(f"工程「{p.get('name')}」の {k} が数字でない")
for f in files:
    if re.search(r"GM用\.(png|svg|jpe?g|webp)$", f):
        errors.append(f"GM用の図が入っている: {f}")
    if not f.startswith("images/") and not f.endswith(".md"):
        warnings.append(f"ふつうは入れないファイル: {f}")
    if f.endswith(".md"):
        text = (root / f).read_text(encoding="utf-8-sig")
        if "Images/" in text:
            errors.append(f"{f}: Images/ が残っている（images/ に直す）")
        for r in sorted(set(re.findall(r"images/[^\s`()（）、。|「」]+?\.(?:png|jpe?g|webp|svg)", text))):
            if r not in files:
                errors.append(f"{f}: 画像がない: {r}")

for w in warnings:
    print("注意:", w)
if errors:
    print("\n".join("直すところ: " + e for e in errors))
    sys.exit("zipは作っていません")

m["files"] = files
mpath.write_text(json.dumps(m, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")
out = root.parent / f"{m['title']}.zip"
if out.exists():
    sys.exit(f"同じ名前のzipがあります。移すか消してから、もう一度動かしてください: {out}")
with zipfile.ZipFile(out, "w", zipfile.ZIP_DEFLATED) as z:
    for f in files + ["manifest.json"]:
        info = zipfile.ZipInfo.from_file(root / f, f)
        info.create_system = 3  # 日本語のファイル名が化けるのを防ぐ
        info.compress_type = zipfile.ZIP_DEFLATED
        z.writestr(info, (root / f).read_bytes())
print(f"できました: {out}（{len(files) + 1}ファイル）")
```

動かし方は次の通りです。

```text
python make_archive.py わたしのシナリオ
```

「直すところ」が出たら、直してからもう一度動かします。うまくいくと、シナリオのフォルダと同じ場所に `わたしのシナリオ.zip` ができます。このとき、`manifest.json` の `files` も書き換わります。題名に `?` や `:` など、ファイル名に使えない文字があるときは、`title` から外してください。

### 5.2 手作業で作る

1. `manifest.json` の `files` に、入れるファイルをすべて書く（例：`"scenario.md"`、`"images/店_外観.png"`）。
2. シナリオのフォルダを開き、中のファイルと `images` フォルダをすべて選ぶ。
3. 圧縮する。Windowsでは、右クリックのメニューからZIPファイルへの圧縮を選ぶ。
4. できたzipの名前を、題名と同じにする。

## 6. 配る前に確かめる

スクリプトが調べるのは、ファイルの有無と書式だけです。中身は自分の目で確かめます。

1. **展開する**：ルール一式の `Scenarios/＜題名＞/` に展開し、`manifest.json` がそのフォルダのすぐ下にあることと、ファイル名が化けていないことを見る。
2. **画像を1枚ずつ開く**：名前と中身が合っているか、秘密が描かれていないかを見る。案内図の名前でGM用の図が入っていた、という取り違えが実際にあった。名前だけの点検では見つからない。
3. **秘密の置き場所を見る**：`README.md`、`PCシート_人間用.md`、`タスクシート_人間用.md`、`manifest.json` に秘密が書かれていないか。
4. **AI-GMで始めてみる**：AIに `Scenarios/＜題名＞/AI-GM用プロンプト.md` を読ませ、最初の場面まで進める。読めないファイルやルールがないかを見る。
5. **個人情報を見る**：本名、メールアドレス、自分のパソコンのフォルダの場所が残っていないか。
6. **権利を確かめる**：画像や文章を配ってよいか。ベーシックルールは CC BY 4.0 なので、ルールの文章を写したり直したりして入れたときは、`README.md` にクレジットを書く（例：「TaskCraft TRPG ベーシックルール（やさび(Yasabi)）／CC BY 4.0」）。

アーカイブを読み込むアプリを使うときは、そのアプリでも読み込めるかを確かめてください。この手順は、同梱のシナリオ2本のアーカイブの形に合わせて書いたもので、アプリごとの決まりまでは扱っていません。

## 7. 直して配り直すとき

1. 作業用のフォルダのファイルを直す。zipの中を直接書き換えない。
2. `manifest.json` の `version` を上げる。誤字などの小さな直しは3つ目の数字（`1.0.1`）、場面や数値の変更は2つ目（`1.1.0`）を上げる。`id` は変えない。
3. 新しい版のルールに合わせたときは、`rules`、`meta`、`README.md`、`meta_index.md`、`AI-GM用プロンプト.md` の版の表記をそろえる。
4. 前のzipを別の場所に移し、第5章からやり直す。

---
ライセンス：CC BY 4.0（クレジット表記：TaskCraft TRPG シナリオアーカイブ作成手順（やさび(Yasabi)））
