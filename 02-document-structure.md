---
title: 2. 原稿の構成と設定
---
{% raw %}
[目次](index.html) | [English](en/02-document-structure.html)

# 2. 原稿の構成と設定

## 2.1 ファイルの区分

1冊の書籍は複数の `.md` ファイルで構成します。どのファイルを組版対象とし、どの区分に置くかは、設定ファイル（`.config/config.yml`）の `contents:` → `mdfiles:` で指定します。**一覧に登録されていない `.md` は組版されません。**

| 設定キー | 区分 | 章扉 | 見出しの書き始め | 番号 |
|---|---|---|---|---|
| `frontmatter_before_toc` | 前付け（目次の前） | なし | `##` | なし |
| `frontmatter_after_toc` | 前付け（目次の後） | なし | `##` | なし |
| `pre_mainmatter` | 序章 | あり | `#` | 序章（節以降も番号なし） |
| `mainmatter` | 本文 | あり | `#` | 第N章（部あり：第N部、第N章） |
| `appendix` | 付録 | あり | `#` | 付録A、B、… |
| `backmatter_before_index` | 後付け（索引の前） | なし | `##` | なし |
| `backmatter_after_index` | 後付け（索引の後） | なし | `##` | なし |

各キーにはファイルのリストを書き、書いた順に連結されます。`mainmatter` は省略できません。

```yaml
contents:
  mdfiles:
    frontmatter_before_toc:
      - "src/preface.md"
    pre_mainmatter:
    mainmatter:
      - "src/ch01.md"
      - "src/ch02.md"
    appendix:
      - "src/appendix.md"
    has_part: false
    toc_depth: 3
```

## 2.2 原稿に影響する設定項目

設定ファイルの全項目は書籍の組版設定であり本仕様の範囲外ですが、次の項目は原稿の書き方に影響します。

| 設定キー | 内容 | 既定値 | 影響を受ける記法 |
|---|---|---|---|
| `contents.mdfiles.has_part` | 「部」がある書籍か | `false` | 見出しレベルの対応、`@@@PART_NUM` |
| `contents.mdfiles.toc_depth` | 目次に載せる見出しの深さ | 3 | 目次、ナビゲーション |
| `contents.mdfiles.pre_mainmatter` | 序章に置くファイル | なし | 序章の見出し |
| `contents.color_mode` | 使える文字色の数（1、2、4） | 1 | 文字色 |
| `contents.latex.base_style` | 組版スタイル（`book_tate_1` で縦書き、`book_2`・`book_3`・`book_4`・`book_5`・`book_gothic_5`・`book_6`・`book_7`・`book_8` で横書きの別デザイン。`book_3`・`book_7`・`book_8` はカラーで、章ごとにキーカラーが変わる。`book_7`・`book_8` は技術書向けのゴシック。`book_4` は大学教科書向けの簡素なデザイン、`book_5`・`book_6` は技術書向けの白黒デザイン、`book_gothic_5` は `book_5` の本文ゴシック版） | `book_1` | 傍点、縦中横 |
| `contents.latex.accent_colors` | `book_3`・`book_7`・`book_8` のキーカラーのリスト（CMYK `"100,60,0,0"` か16進6桁。章ごと、部ありは部ごとに順に使う） | スタイルの既定色 | 見出し・ツメ・囲みの飾り |
| `contents.latex.figs_dir` | 画像フォルダ | `figs` | 図 |
| `contents.epub.base_style` | EPUBのCSS。`book_common` は、どのLaTeXスタイルにも合わせやすい白黒の簡素なデザイン | `book_1` | 見出しの見た目 |
| `contents.epub.tobira` | `true` で、番号つきの章の見出しを章扉（独立したファイル）にする（EPUB独自形式のみ） | `false` | 章の見出し |
| `contents.epub.eyecatch` | 見出しに付ける画像のセット名。`false` で画像なし（EPUB独自形式のみ） | `book_common` は `default`、ほかは画像なし | 章・節・項・小見出し |
| `contents.texts`（書籍用yml） | 「第」「章」「図」「表」などの定型文言の上書き | 既定の文言 | 見出し番号、キャプション接頭辞 |
| `contents.colors`（書籍用yml） | 文字色の色値の上書き | 既定の色 | 文字色 |

### 見出しレベルと「部」

`has_part: false`（部なし）と `true`（部あり）で、見出しレベルの意味が変わります。詳細は[3章](03-headings.html)を参照してください。

### 定型文言の上書き

組版が出力に埋め込む定型文言（「第○章」の「第」「章」、図表キャプションの「図」「表」「リスト」と区切り文字、序章の表記など）は、書籍用ymlの `contents:` → `texts:` で上書きできます。

```yaml
contents:
  texts:
    numbering:
      chapter:
        prefix: Chapter
        suffix: ""
      pre_chapter: Prologue
    captions:
      figure: Fig.
      separator: ". "
```

上書きするのは、変えたいキーだけで構いません。値に `{ } : ：` を含む場合や、`yes`、`no` のように真偽値と紛らわしい場合は、引用符で囲みます。

## 2.3 ディレクトリの置き方

原稿からの相対パスで画像などを参照します。画像は通常、原稿と同じ階層の `figs/` 以下に置きます。ファイルを指す設定値は、原稿フォルダの中を指さなければなりません（[2.6](02-document-structure.html)）。

```text
book/
├─ .config/config.yml
├─ ch01.md
├─ ch02.md
└─ figs/
   ├─ cat.png
   └─ diagram.jpg
```

## 2.4 設定ファイルの分け方（原稿用と書籍用）

設定は、原稿リポジトリの `.config/config.yml`（**原稿用**）と、書籍ごとの**書籍用yml**の2つに分けて書けます。

- **原稿用**：書名、著者、判型、原稿ファイルの一覧、目次の深さなど、原稿そのものに関する設定。社外に公開してよい内容だけを書きます。書けるキーは決まっています。
- **書籍用yml**：ISBN、出版社、翻訳書の区分、お問い合わせページの有無、定型文言・色定義の上書きなど、書籍にするために必要な設定。社内で管理し、ビルド時に `--publish-config` で指定します。原稿用に書けるキーのすべてと、書籍用だけのキーを書けます。

どちらのファイルも、**書けるキーの一覧にないキーを書くとビルドエラー**になります（書き間違いが黙って無視されないようにするためです）。原稿用に社内向けの項目（出版社名やISBNなど）を書いた場合は、「書籍用ymlに書いてください」と案内されます。

書籍用ymlと原稿用に同じ項目があるときは、**書籍用ymlの値が優先**されます。リスト（奥付の日付や著者の並びなど）は項目ごと丸ごと置き換わり、要素ごとの追加にはなりません。値を空にしても「上書きしない」扱いになるので、空にしたいリストは `[]` と書きます。

```yaml
# 書籍用yml（ファイル名の例：9784798100000.yml）
meta_info:
  paper_isbn: 978-4-7981-0000-0
  ebook_isbn: 978-4-7981-0000-1
  publisher:
    name: 出版社名
    yomi: シュッパンシャメイ
  copyright:
    text: (c)2026 Example Co., Ltd.
    is_translate: false
okuduke_info:
  print_dates:
    - ["2026年10月15日", "初版第1刷発行"]
contents:
  has_otoiawase: true
```

書籍用ymlを指定したビルドでは、出版社名、そのフォーマットで使うISBN、著作権表記が必須です。足りないとビルドエラーになります。

書籍用ymlを指定しないビルド（同人誌や書籍化前の確認など）では、次のようになります。

- ISBN、発行人・発行所、著作権法の文言、お問い合わせの案内、乱丁・落丁の案内を載せない**簡易奥付**になります。お問い合わせの案内の代わりに、「本書はSAT Systemで制作されています。」の一文とURLが入ります（PDF・EPUBとも。自動で入るので原稿には書きません）。
- 出版社のお問い合わせページ、電子版の奥付（お礼とご案内のページ）・QRコード・ロゴは入りません。
- 出力ファイル名は、ISBNの代わりに `proof_日付_時刻`（例：`proof_20261105_1432`）になります。
- 固定レイアウトEPUBは作れません（書籍用ymlが必要です）。

## 2.5 最小の設定

原稿用の設定は、次の項目だけでビルドできます。

```yaml
meta_info:
  title:
    raw_text: "書名"
  authors:
    - name: "著者名"
  copyright:
    text: "(c)2026 著者名"
contents:
  mdfiles:
    mainmatter:
      - "main.md"
okuduke_info:
  authors:
    - ["著　者", "著者名"]
```

- 必須なのは、書名（`title.raw_text`）、著者（`meta_info.authors`。1人以上で `name` 付き）、本文のファイル（`mainmatter`。1つ以上）、奥付の著者欄（`okuduke_info.authors`。`[役割, 名前]` の並びで、同じ役割が続く行の役割は `null` にできる）です。足りないとビルドエラーになります。
- `copyright` は省略できます。省略すると奥付に載せません。

省略したときの既定値は次のとおりです。

| 項目 | 既定値 |
|---|---|
| `layout.paper_size` | `A5`（`A5`・`B5Sei`・`B5Hen`・`A4`・`Shiroku`。大文字小文字は区別しない） |
| `layout.direction` | `ltr` |
| `language` | `ja` |
| `title.text_with_ruby` | `raw_text` と同じ |
| `title.text_yomi`、`authors[].yomi` | なし（読みのメタデータを出さない） |
| `authors[].role` | `著` |
| `subtitle` | なし（付けるときは `pos` と `raw_text` を指定） |
| `mdfiles.has_part` | `false`（部なし） |
| `latex.base_style`、`epub.base_style` | `book_1` |
| `latex.has_tsume` | `false`（ツメなし） |
| `latex.has_index` | `true`（索引語が1件もなければ索引は作られない） |
| `epub.cover_image` | なし（カバーなしのEPUB） |
| `latex.figs_dir` | `figs` |

## 2.6 書籍用ymlなしのビルドの制限

書籍用ymlを指定しないビルドでは、外部から預かった原稿でもビルド環境でコードが動かないよう、次の制限があります。書籍用ymlを指定したビルドには、この制限はありません。

- 原稿に直接書いたLaTeX（`\` で始まる命令、`{=latex}` のブロック、`@@IF_PDF_ALL` の中の生のLaTeX）は命令として働かず、**文字として出力**されます。`@@IF_PDF_ALL` そのものは、図版の切り替えなどにこれまでどおり使えます。
- 索引 `\index{}` は使えます。ただし中身に `\`、`{`、`}`、`^`、`~` は使えず（ビルドエラー）、`& % $ # _` は自動でエスケープされるので、手書きの `\` エスケープは不要です。`@`（よみ）、`!`（サブ項目）は索引の記法としてそのまま使えます。`|` の後ろに書く書式名は `textbf`、`textit`、`(`、`)` だけで、それ以外はビルドエラーです。中身には文字だけを書き、強調・リンク・引用符は入れられません。
- 数式（`$...$`、`$$...$$`）は書けます。ただし使える命令は、分数・根号・ギリシャ文字・総和・積分・括弧・書体・行列など、数式に必要なものに限られます。それ以外の命令が入っているとビルドエラーです。
- 原稿に書いたHTMLタグ（`<div>`、`<img>`、`<script>` など）はビルドエラーです。コードブロック・インラインコードの中、`<https://…>`・`<mailto:…>`・`<user@example.com>` 形式のリンク、数式の中は対象外です。閉じていないコードブロックの中は、コードとは見なされません。`<` を文字として書くときは `&lt;` と書くか、コードに入れます。
- `{…}` の属性として書けるのは、`#id`、`.クラス`、`color=`、`cap=`、`::: {.pagemode name="…"}` の `name=`（英数字とハイフンだけ）だけです。`onclick=` や `style=` など、それ以外の属性はビルドエラーです。
- リンクのURLに使えるのは、`http:`、`https:`、`ftp:`、`mailto:`、`tel:`、スキームのない相対パス、`#` から始まるページ内リンクだけです。`javascript:`、`data:`、`file:` などのリンクはビルドエラーです。
- 本文の先頭に書いたYAMLメタデータブロック（`---` で囲んだ設定）は無効です。
- 設定値（書名・著者名・著作権表記・奥付の文字列）に `\`、`$`、`%` などを書いても、文字として扱われます。ルビ、小文字 `@〜@`、改行 `%BR%` は使えます。`<` と `>` は使えません。
- `contents` → `latex` → `custom_style`（任意のLaTeXを読み込む設定）は使えません。
- 画像のパス（`![](パス)`、表の代替画像 `{{パス}}`）は、原稿フォルダ内の相対パス（`figs/cat.png` のような形で、`..` を含まないもの）に限ります。絶対パス、`..`、URL（`http:` など）、`data:` はビルドエラーです。原稿フォルダの外を指すリンク（シンボリックリンク・ジャンクション）もビルドエラーです。
- ファイルやフォルダを指す設定値は、原稿フォルダの中を指さなければなりません。使える文字は英数字・日本語と `.` `/` `_` `-` だけで、`..`、絶対パス、`\`、`;` などは使えません。本文のファイルは `.md` だけです。
{% endraw %}
