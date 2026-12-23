---
title: "C言語風が苦手な私が、Lazarus なしで Free Pascal を学んでいる理由"
emoji: "📝"
type: "tech"
topics: ["pascal", "freepascal", "delphi", "debian", "初心者"]
published: true
---

Free Pascal を勉強しています。

きっかけは、正直もうはっきり覚えていません。たぶん、GC（ガベージコレクション）のない言語を探していて、候補のひとつとして名前が挙がったのだと思います。

そこに、2000年頃の Delphi の思い出が重なりました。

もうひとつ、C言語風の書き方がどうも好きになれない、というのもあります。良し悪しではなく、好みの話です。

基礎からメモリ管理、オブジェクト指向まで、C言語風ではない書き方でひと通り学べるのが、この言語の面白いところです。

この記事では、Debian で、Lazarus を使わずに Free Pascal を始める方法と、つまずいたところを書きます。

## Delphi でメモ帳を作ろうとした頃

Delphi の前に触っていたのは BASIC でした。

Delphi では、メモ帳のようなものを作ろうとしたことがあります。そのとき、次のようにドットでつないでプロパティを設定できるのを見ました。

```pascal
Memo1.Font.Size := 12;
```

「プロパティって、こういうものか」「オブジェクト指向の書き方って、こんな感じなんだ」と思ったのを覚えています。

## インストールと Hello World

Free Pascal には、Lazarus という開発環境があります。Delphi のように、画面を組み立てながらアプリを作れるものです。画面のあるアプリを作りたい人には便利だと思いますが、私は使っていません。

- 使い慣れた Neovim で書きたかった
- 画面を作るなら GTK4 を使いたいが、Lazarus は標準では対応していない

Linux 版の Lazarus は長く GTK2 が標準でした。開発版では2026年7月に [GTK3 が標準になりました](https://forum.lazarus.freepascal.org/index.php/topic,74333.0.html)が、次の 5.0 はまだリリース候補の段階で（2026年12月時点）、使うのはためらいます。それに、GTK にはもう 4 があるので、今から使うなら 4 を使いたいところです。

Qt 版も選べますが、Qt は商用版とオープンソース版の二本立てです。何かの拍子に、2023年の Unity のように、利用条件が急に変わらないかと心配になってしまいます。オープンソース版を守る取り決めもあるので、心配しすぎかもしれません。どれも、あくまで私の好みの話です。

Lazarus がなくても、Free Pascal のコンパイラだけで始められます。

Debian なら、これだけです。

```sh
sudo apt install fp-compiler
```

:::message
いろいろな記事で Free Pascal と Lazarus がセットで紹介されていたので、私も最初は `fpc` パッケージと Lazarus を一緒に入れました。でも、画面用のライブラリが気に入らず、LSP もいまいちだったので、Lazarus は消しました。

`fpc` は全部入りのパッケージで、GTK2 関連のものも一緒に入ります。この記事の例を試すだけなら、コンパイラ中心の `fp-compiler` で十分です。どちらで入れても、使うコマンドは `fpc` です。
:::

エディタで `hello.pas` を作ります。

```pascal
{$mode objfpc}{$H+}
program Hello;

var
  i: Integer;
begin
  for i := 1 to 3 do
    WriteLn(i, ' 回目のこんにちは');
end.
```

コンパイルして実行します。

```sh
fpc hello.pas
./hello
```

```
1 回目のこんにちは
2 回目のこんにちは
3 回目のこんにちは
```

代入は `:=`、比較は `=` です。記号が分かれているので、見間違えにくくなっています。

:::message
1行目の `{$mode objfpc}{$H+}` は、最初はおまじないと思って大丈夫です。
これがないと `Integer` は16ビットになり、32767 までしか扱えません。クラスを使うためにも必要です。
:::

## つまずいたところ：書く順番

BASIC から来た私が分からなかったのが、**関数や手続きは、使う場所より前に書いておく**という決まりです。

次のコードはコンパイルできません。

```pascal
{$mode objfpc}{$H+}
program OrderNG;

procedure Greet;
begin
  SayHello;  // まだ出てきていない
end;

procedure SayHello;
begin
  WriteLn('こんにちは');
end;

begin
  Greet;
end.
```

```
ng.pas(6,3) Error: Identifier not found "SayHello"
```

「ちゃんと下に書いてあるのに、見つからないと言われる」わけです。当時は理由が分からず、ネットで質問して、ようやく知りました。

コンパイラは上から順に読んでいくので、`Greet` を読んでいる時点では、まだ `SayHello` を知りません。

直し方は2つあります。

1. `SayHello` を `Greet` より上に書く
2. `forward` で「あとで書きます」と先に知らせる

基本は1つ目で十分です。2つ目はこう書きます。

```pascal
{$mode objfpc}{$H+}
program OrderOK;

procedure SayHello; forward;

procedure Greet;
begin
  SayHello;
end;

procedure SayHello;
begin
  WriteLn('こんにちは');
end;

begin
  Greet;
end.
```

`forward` が必要になるのは、2つの手続きが互いに呼び合うような場合です。

## もうひとつのつまずき：グローバル変数を書く場所

グローバル変数を書く場所も、分からずに苦労しました。次のコードはコンパイルできません。

```pascal
{$mode objfpc}{$H+}
program GlobalNG;

procedure ShowCount;
begin
  WriteLn(Count);  // まだ出てきていない
end;

var
  Count: Integer;

begin
  Count := 10;
  ShowCount;
end.
```

```
gng.pas(6,11) Error: Identifier not found "Count"
```

理由は、手続きのときと同じです。`ShowCount` を読んでいる時点では、コンパイラはまだ `Count` を知りません。グローバル変数が使えるのは、**宣言した場所より下だけ**です。

どの手続きからも使いたいなら、冒頭、つまり手続きや関数より前に書きます。

```pascal
{$mode objfpc}{$H+}
program GlobalOK;

var
  Count: Integer;

procedure ShowCount;
begin
  WriteLn(Count);
end;

begin
  Count := 10;
  ShowCount;
end.
```

分かってしまえば単純ですが、私は AI に指摘してもらうまで気づけませんでした。

ただ、どこからでも使えるということは、どこからでも書き換えられるということでもあります。気づかないうちに別の場所で値を変えてしまうと、原因を探すのが大変です。

## グローバル変数を避けるために、main 手続きを作る

そこで私は、あえて `main` という手続きを作っています。**グローバル変数をできるだけ使いたくない**からです。

```pascal
{$mode objfpc}{$H+}
program MainDemo;

procedure ShowCount(n: Integer);
begin
  WriteLn(n);
end;

procedure main;
var
  Count: Integer;
begin
  Count := 10;
  ShowCount(Count);
end;

begin
  main;
end.
```

最後の `begin` 〜 `end.` に直接処理を書くと、そこで使う変数はグローバル変数になります。`main` の中で宣言すれば、その変数は `main` の中でしか使えません。他の手続きに値を渡したいときは、引数で渡します。

`main` は特別な名前ではなく、自分で付けた普通の手続き名です。この記事の他の例では、短くするために `main` を省いています。

## Lazarus なしでも、ドットの書き方はできる

Delphi で見たプロパティは、ターミナルだけの Free Pascal でも試せます。

```pascal
{$mode objfpc}{$H+}
program NoteDemo;

type
  TNote = class
  private
    FText: string;
  public
    property Text: string read FText write FText;
  end;

var
  Note: TNote;
begin
  Note := TNote.Create;
  try
    Note.Text := 'こんにちは';
    WriteLn(Note.Text);
  finally
    Note.Free;
  end;
end.
```

`Note.Text` は変数のように見えますが、`property` を通して中の `FText` を読み書きしています。

最後の `Note.Free` は、使い終わったオブジェクトの後片付けです。GC がないので、`Create` したものは自分で `Free` します。ただし、すべてが手動というわけではなく、この例の `string` や動的配列は自動で解放されます。

## 向いている人、向いていない人

向いていそうな人：

- プログラミングの基礎を、落ち着いて学びたい人
- `{ }` より `begin` と `end` のほうが読みやすいと感じる人
- Python のように、インデントでブロックを表す書き方が好きになれない人
- 昔 Delphi や Pascal に触ったことがある人

Pascal では、インデントがずれてもプログラムの動作は変わりません。ブロックの終わりも `end` で目に見えるので、コピーして貼ったときに字下げが崩れても、意味は同じままです。

向いていなさそうな人：

- すぐ仕事につなげたい人
- 今どきのライブラリを使って、早く何かを作りたい人
- 日本語の新しい情報がたくさんほしい人

## まとめ

Free Pascal は、今の主流とは言えない言語です。それでも、変数や条件分岐、ループといった基礎から、メモリ管理、オブジェクト指向まで、ひとつの言語で順番に学べます。

これができる言語は、メジャーなものの中には意外と見当たりません。Python や Java は GC があるので、メモリの解放を自分で書く機会がほとんどありません。C言語はメモリ管理を学べますが、クラスがありません。両方そろっているのは C++ ですが、覚えることが多く、書き方もC言語風です。

C言語風の書き方がしっくりこない。でも、メモリ管理もオブジェクト指向も学んでみたい。そんな人は、一度 Free Pascal に触ってみてください。

普段の書く環境は、「LSP なしで Free Pascal を書く Neovim 環境」という記事で紹介します。
