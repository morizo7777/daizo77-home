---
title: "LSP なしで Free Pascal を書く Neovim 環境"
emoji: "⌨️"
type: "tech"
topics: ["pascal", "freepascal", "neovim", "lua"]
published: true
---

Free Pascal を Neovim で書いています。LSP は使わず、テンプレート、スニペット、辞書の3つで補っています。

この記事では、その環境を紹介します。Free Pascal を学んでいる理由は、「C言語風が苦手な私が、Lazarus なしで Free Pascal を学んでいる理由」という記事に書きました。

## LSP を使わない理由

最初は、Lazarus を入れて Pascal 用の LSP も試しました。でも、いまいちだったので、Lazarus と一緒にやめました。理由は2つあります。

- LSP を使うのに Lazarus が必要だった
- 書いている途中でエラーが出るのが、鬱陶しくて嫌だった

まだ書き終わっていないのだから、エラーになるのは当たり前です。エラーは、書き終えてから `fpc` でコンパイルしたときに、まとめて見れば十分だと思っています。

## テンプレート

新しい `.pas` ファイルを作ると、次の形が自動で入るようにしています。

```pascal
program Tmp;

{$mode objfpc}{$H+}{$R+}{$Q+}

uses
    SysUtils;

procedure main;
var
    // ここに変数を定義

begin
    // ここにメインロジックを定義

end;

begin
    main;
end.
```

処理を `main` という手続きに書いているのは、グローバル変数をできるだけ使いたくないからです。`main` の中で宣言した変数は、`main` の中でしか使えません。`main` は特別な名前ではなく、普通の手続き名です。

`{$R+}` は配列などの範囲外アクセスを、`{$Q+}` は整数のあふれを、実行時にエラーで知らせてくれる設定です。間違いに早く気づけるので、学習中は特に助かります。

なお、変数を1つも使わないときは、`var` の行を消さないとコンパイルエラーになります。

これを `~/.config/nvim/template.pas` に置き、`init.lua` に次のように書きます。実際の設定を、記事用に短くしたものです。

```lua
vim.api.nvim_create_autocmd("BufNewFile", {
  pattern = "*.pas",
  callback = function(args)
    local template = vim.fn.stdpath("config") .. "/template.pas"
    if vim.fn.filereadable(template) == 0 then
      return
    end
    local lines = vim.fn.readfile(template)
    -- 1行目のプログラム名を、ファイル名に合わせる
    lines[1] = "program " .. vim.fn.fnamemodify(args.file, ":t:r") .. ";"
    vim.api.nvim_buf_set_lines(args.buf, 0, -1, false, lines)
  end,
})
```

`nvim count_up.pas` で開くと、1行目が `program count_up;` になります。プログラム名に使えない `-` などは、ファイル名に入れないでください。

## スニペット

`begin` と `end` を毎回打つのは少し手間なので、[LuaSnip](https://github.com/L3MON4D3/LuaSnip) に登録しています。一部を紹介します。

```lua
local ls = require("luasnip")
local function snip(trigger, desc, body)
  return ls.parser.parse_snippet({ trig = trigger, desc = desc }, body)
end

ls.add_snippets("pascal", {
  snip("for", "for 〜 to 〜 do",
    "for ${1:i} := ${2:1} to ${3:n} do\nbegin\n\t$0\nend;"),
  snip("proc", "procedure",
    "procedure ${1:Name}($2);\nbegin\n\t$0\nend;"),
  snip("try", "try 〜 finally 〜 end;",
    "try\n\t$1\nfinally\n\t$0\nend;"),
})
```

## 辞書

この環境の一番の工夫が、標準ライブラリの辞書です。[nvim-cmp](https://github.com/hrsh7th/nvim-cmp) の補完候補に、Free Pascal の標準ライブラリの名前を出しています。

Free Pascal は、標準ライブラリのソースも公開されています。その中から関数の宣言を抜き出せば、LSP がなくても補完の材料が作れます。

私が使っている辞書には、クラスやメソッド、プロパティ、予約語なども入っていて、全部で約3,600件あります。ここでは、仕組みが分かるように、関数と手続きだけに絞った短い版を紹介します。

### ソースから一覧を作る

まず、Free Pascal のソースを入れます。

```sh
sudo apt install fpc-source
```

次のスクリプトを `~/.config/nvim/dict/make-pascal-dict.sh` に置きます。

```bash
#!/usr/bin/env bash
# Free Pascal のソースから、関数と手続きの一覧（名前・ユニット・宣言）を作る
set -euo pipefail

SRC=${FPCSRC:-/usr/share/fpcsrc/3.2.2}
OUT=${1:-$HOME/.config/nvim/dict/pascal.tsv}
mkdir -p "$(dirname "$OUT")"

# $1: ユニット名  $2: ファイル
extract() {
  awk -v unit="$1" '
    { sub(/\r$/, ""); lc = tolower($0) }
    lc ~ /^[ \t]*implementation/ { exit }        # 宣言の部分だけを読む
    lc ~ /^(function|procedure)[ \t]+[a-z_]/ && /;/ {
      name = $2; sub(/[^A-Za-z0-9_].*/, "", name)
      gsub(/\{[^}]*\}/, ""); gsub(/[ \t]+/, " ")
      printf "%s\t%s\t%s\n", name, unit, $0
    }
  ' "$2"
}

{
  for f in "$SRC"/rtl/objpas/sysutils/*h.inc; do
    extract SysUtils "$f"
  done
  extract Math "$SRC/rtl/objpas/math.pp"
  extract StrUtils "$SRC/packages/rtl-objpas/src/inc/strutils.pp"
} | sort -u > "$OUT"

echo "$(wc -l < "$OUT") 件を $OUT に書き出しました"
```

`3.2.2` の部分は、入っているバージョンに合わせてください。`ls /usr/share/fpcsrc` で確認できます。

実行すると、`名前`、`ユニット`、`宣言` をタブで区切ったファイルができます。

```sh
bash ~/.config/nvim/dict/make-pascal-dict.sh
```

```
DupeString	StrUtils	Function DupeString(const AText: string; ACount: Integer): string;
Max	Math	function Max(a, b: Int64): Int64;inline; overload;
```

行の先頭から始まり、1行に収まっている宣言だけを拾う、簡単な作りです。そのため、すべての関数が入るわけではありません。

### 補完候補に出す

nvim-cmp では、補完の候補を出す「ソース」を自分で作れます。`init.lua` の、nvim-cmp を設定しているところに書きます。

```lua
local cmp = require("cmp")

local dict = vim.fn.stdpath("config") .. "/dict/pascal.tsv"
local items -- 最初に補完するときに読み込む

local function load_items()
  local by_name, result = {}, {}
  if vim.fn.filereadable(dict) == 0 then
    return result
  end
  for _, line in ipairs(vim.fn.readfile(dict)) do
    local name, unit, decl = line:match("^([^\t]*)\t([^\t]*)\t(.*)$")
    if name then
      local item = by_name[name]
      if not item then
        item = {
          label = name,
          kind = cmp.lsp.CompletionItemKind.Function,
          labelDetails = { description = unit },
          documentation = { kind = "markdown", value = "" },
        }
        by_name[name] = item
        table.insert(result, item)
      end
      -- 同じ名前の宣言（オーバーロード）は、説明にまとめる
      item.documentation.value = item.documentation.value
        .. "```pascal\n" .. decl .. "\n```\n" .. unit .. "\n"
    end
  end
  return result
end

local source = {}

function source:is_available()
  return vim.bo.filetype == "pascal"
end

function source:complete(_, callback)
  items = items or load_items()
  callback(items)
end

cmp.register_source("pascal_dict", source)
```

あとは、`cmp.setup` の `sources` に `pascal_dict` を足します。

```lua
sources = cmp.config.sources({
  { name = "luasnip" },
  { name = "pascal_dict" },
}, {
  { name = "buffer" },
}),
```

候補の右にはユニット名が、説明の窓には宣言が出ます。「この関数を使うには、`uses` に何を書けばいいのか」がその場で分かるので、調べる手間がかなり減ります。

`Max` のように、同じ名前で引数の型が違う関数（オーバーロード）は、1つの候補にまとめて、説明に全部並べています。

## まとめ

LSP のように、自分のコードの定義へ飛ぶことはできません。それでも、小さなプログラムを書いて学ぶには、これで足りています。

- テンプレートで、毎回同じ書き出しを省く
- スニペットで、`begin` と `end` を打つ手間を減らす
- 辞書で、標準ライブラリの名前を補う

LSP が合わない人や、LSP が使いにくい言語を書いている人の参考になればうれしいです。

