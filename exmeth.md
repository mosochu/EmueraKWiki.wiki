[[PageOutline(start=3, depth=4, type=unordered)]]
=== 式中で使える関数
'''このページで解説する文法は必須ではありません。'''[[BR]]
'''ERBで出来る全てのことは「式中で使える関数」を使わなくとも（スクリプトが多少長くなるだけで）実行できます。'''[[BR]]
'''いままでの文法に不便を感じないのであれば「式中で使える関数」を使用する必要はありません。'''

「式中で使える関数」はEmuera ver 1.712で追加された新しい文法です。[[BR]]
これは多くのプログラミング言語で単に「関数」と呼ばれるものです。[[BR]]
eramaker basicでは@～～で定義しCALLで呼び出すものを「関数」と呼んでいるため、Emueraでは新しい「関数」を「式中で使える関数」と呼びます。[[BR]]
以下、誤解がない場合には「式中で使える関数」を単に関数と呼びます。[[BR]]
[[BR]]
また、他のページでは「式中で使える関数」を略して「式中関数」と呼ぶことがあります。[[BR]]
しかし、他のプログラミング言語における式中関数（匿名関数）やインライン関数とは無関係です。[[BR]]
組み込み関数ではない、ERB中で定義して使う「式中で使える関数」については[UserMeth ユーザー定義の式中関数]を参照してください。[[BR]]
[[BR]]

「式中で使える関数」は以下のように使います。
{{{
	A = ABS(A)
	IF STRLENS(STR:0) > A
		LOCALS:0 = %SUBSTRING(STR:0, A, 1)%
	ENDIF
}}}
これは、[[BR]]
Aの絶対値を求めてAに代入し、[[BR]]
STR:0の文字列長がAよりも大きいならば、[[BR]]
LOCALS:0にSTR:0のA番目の文字を代入する、[[BR]]
というスクリプトです。

上記のスクリプトは以下のように「式中で使える関数」を使わない形で置き換えることができます。
{{{
	ABS A
	A = RESULT
	STRLENS STR:0
	IF RESULT > A
		SUBSTRING STR:0, A, 1
		LOCALS:0 = %RESULTS:0%
	ENDIF
}}}
RESULTとRESULTSに中間の値が代入されることを除けば、上と全く同じ動作をします。


==== 凡例
以下の解説における記号の説明です。[[BR]]
例えば、
{{{
	int STRLENS(str s)
	str SUBSTRING(str s, int start = 0, int length = -1)
}}}
などのうち、最初のintやstrは戻り値の型を表します。[[BR]]
intであれば整数型、strであれば文字列型です。[[BR]]
以下のスクリプトは1行目は正常に動作しますが、2行目はエラーになります。
{{{
	A = STRLENS("abc")
	A = SUBSTRING("abc", 0, 1)
}}}
SUBSTRINGの戻り値はstr、つまり文字列型なので、整数型の変数Aに代入することはできません。
文字列型を返す関数は代入こそできないものの、その他の点では文字列変数と同じように扱うことができます。
{{{
	STR = %SUBSTRING("abc", 0, 1)%
}}}

次のSTRLENSやSUBSTRINGが関数の名前になります。

()の中の文字、"str s"などは引数を表しています。[[BR]]
引数が複数ある場合は,(カンマ)で区切られます。STRLENSには1つ、SUBSTRINGには3つの引数があります。

引数の最初の単語は引数の型です。[[BR]]
STRLENSの引数は文字列型(str)です。[[BR]]
SUBSTRINGは第1引数が文字列型(str)、第2引数と第3引数が整数型(int)です。[[BR]]

その次のstrやstart、lengthといった単語は引数の名前です。[[BR]]
引数の名前は解説文の中で使うための便宜上の名前であり、特に意識する必要はありません。

引数の名前の後ろの = 0 などはその引数が省略可能であることと、省略した場合のディフォルト値を表します。[[BR]]
以下のスクリプトはどの行も全て同じ意味になります。
{{{
	STR = SUBSTRING(RESULTS)
	STR = SUBSTRING(RESULTS, 0)
	STR = SUBSTRING(RESULTS, , -1)
	STR = SUBSTRING(RESULTS, 0, -1)
}}}
引数の省略の際に最後の引数ではなく途中の引数を省略する場合はSUBSTRING(RESULTS, , -1)のようにどの引数を省略したかがわかるように,を入れる必要があります。[[BR]]
ただし、どの引数を省略されたかが明らかな場合は不要です。[[BR]]
以下のスクリプトはどの行も全て同じ意味になります。
{{{
	;int RAND(int min = 0, int max)
	A = RAND(100)
	A = RAND( , 100)
	A = RAND(0, 100)
}}}

そのほか、
{{{
	int GETTIME()
}}}
は引数が無いことを表しています。この場合でもGETTIME()のように()は必須です（変数と区別するためです）

{{{
	int FINDCHARA(var key, ? value, int start = 0)
}}}
のうち、varは変数型を表します。ここにはTALENTなど変数を渡します。[[BR]]
?は複数の型を受け入れることを示します。[[BR]]
FINDCHARAでは第1引数に指定した変数によって第2引数に渡すべき型が変わります。

{{{
	int MAX(int n, int m...)
}}}
は引数がいくつでも良いことを表しています。
{{{
	M = MAX(A, B, C, D, E, F, G)
}}}
はA～Gの中で一番大きい数字をMに代入します。

==== 組み込み関数
基本的に同名の命令と同じ動作をしますが、RESULTやRESULTSへの代入は行われません。[[BR]]
また、一部には同名の命令と仕様が違うものがあります。[[BR]]

組み込み関数ではない、ERB中で定義して使う「式中で使える関数」については[UserMeth ユーザー定義の式中関数]を参照してください。[[BR]]
===== int GETCHARA(int no)
現在所有しているキャラの中にそのキャラがいるかを判定し、いればリスト上での位置（登録番号）を、いなければ-1を返します。[[BR]]
リスト全体から特定のキャラの有無を確認したい場合に使えます。

{{{ comment
===== int GETCHARA(int no, int flag = 0)
===== int GETSPCHARA(int no)
現在所有しているキャラの中にそのキャラがいるかを判定し、いればリスト上での位置（登録番号）を、いなければ-1を返します。[[BR]]
リスト全体から特定のキャラの有無を確認したい場合に使えます。[[BR]]
GETCHARAはCFLAG:0が0のキャラを、GETSPCHARAはCFLAG:0が0でないキャラを検索します。[[BR]]
1734fよりGETCHARAについては第2引数に0以外を入れることにより非SP・SPキャラ両方を検索するようにできます。[[BR]]
この場合において、非SP・SPキャラが両方ともいる場合には非SPキャラの位置を返します。
}}}

===== int FINDCHARA(var key, ? value, int start = 0, int end = ※)
===== int FINDLASTCHARA(var key, ? value, int start = 0, int end = ※)
キャラクタ変数keyとその値valueを指定し、変数がその値であるキャラクタの登録番号を返します。[[BR]]
見つからなかった場合は-1を返します。[[BR]]
複数見つかった場合、FINDCHARAは最初にヒットしたキャラを、[[BR]]
FINDLASTCHARAは最後にヒットしたキャラを結果とします。[[BR]]
start以上end未満の登録番号のキャラを検索範囲とします。[[BR]]
endを省略した場合、start以降のすべてキャラが検索範囲です。[[BR]]
ただし、検索範囲がキャラクタ数の範囲を超える場合はエラーとなります。
{{{
	X = -1
	WHILE 1
		X = FINDCHARA(CFLAG:10, 123, X + 1)
		SIF X < 0
			BREAK
		PRINTFORML %NAME:X%
	WEND
}}}
上記のスクリプトはCFLAG:10が123であるキャラクタの名前を全て表示します。[[BR]]
キャラクタ変数はNOのような非配列変数でも、NAMEのような文字列変数でもかまいません。[[BR]]
変数に文字列型変数を指定した場合、第2引数valueも文字列型でなければなりません。

===== str CSVNAME(int no)
===== str CSVCALLNAME(int no)
===== str CSVNICKNAME(int no)
===== str CSVMASTERNAME(int no)
CSVで定義されたNAME、CALLNAME、NICKNAME、MASTERNAMEを直接呼び出す関数です。[[BR]]
第一引数noがキャラ番号(NOの方)です。[[BR]]

===== str CSVCSTR(int no, int index)
===== int CSVBASE(int no, int index)
===== int CSVABL(int no, int index)
===== int CSVTALENT(int no, int index)
===== int CSVMARK(int no, int index)
===== int CSVEXP(int no, int index)
===== int CSVRELATION(int no, int index)
===== int CSVJUEL(int no, int index)
===== int CSVEQUIP(int no, int index)
===== int CSVCFLAG(int no, int index)
CSVで定義された値を直接呼び出す関数です。[[BR]]
第一引数noがキャラ番号、第二引数indexが各変数のインデックスです。[[BR]]
CSVCSTRの戻り値は文字列型、その他は整数型です。

===== int EXISTCSV(int no)
対応するキャラが定義されているかどうかをチェックします。[[BR]]
定義されていれば1、されていなければ0を返します。[[BR]]
ADDCHARA noがエラーにならずに実行できるかどうかを調べることができます。

{{{ comment
===== str CSVNAME(int no, int flag = 0)
===== str CSVCALLNAME(int no, int flag = 0)
===== str CSVNICKNAME(int no, int flag = 0)
===== str CSVMASTERNAME(int no, int flag = 0)
CSVで定義されたNAME、CALLNAME、NICKNAME、MASTERNAMEを直接呼び出す関数です。[[BR]]
第一引数noがキャラ番号(NOの方)、第二引数flagがSPキャラフラグ(省略した場合は0、非SPキャラ)です。[[BR]]
flag == 0のとき、通常キャラのNAME(CALLNAME、NICKNAME、MASTERNAME)を取得します。[[BR]]
flag != 0以外ならSPキャラのNAME(CALLNAME、NICKNAME、MASTERNAME)を取得します。 

===== str CSVCSTR(int no, int index, int flag = 0)
===== int CSVBASE(int no, int index, int flag = 0)
===== int CSVABL(int no, int index, int flag = 0)
===== int CSVTALENT(int no, int index, int flag = 0)
===== int CSVMARK(int no, int index, int flag = 0)
===== int CSVEXP(int no, int index, int flag = 0)
===== int CSVRELATION(int no, int index, int flag = 0)
===== int CSVJUEL(int no, int index, int flag = 0)
===== int CSVEQUIP(int no, int index, int flag = 0)
===== int CSVCFLAG(int no, int index, int flag = 0)
CSVで定義された値を直接呼び出す関数です。[[BR]]
第一引数noがキャラ番号、第二引数indexが各変数のインデックス、第三引数flagがSPキャラフラグ(省略した場合は0、非SPキャラ)です。[[BR]]
CSVCSTRの戻り値は文字列型、その他は整数型です。

===== int EXISTCSV(int no, int flag = 0)
対応するキャラが定義されているかどうかをチェックします。[[BR]]
定義されていれば1、されていなければ0を返します。[[BR]]
第一引数noがキャラ番号(NOの方)、第二引数flagがSPキャラフラグ(省略した場合は0、非SPキャラ)です。[[BR]]
ADDCHARA no(またはADDSPCHARA no)がエラーにならずに実行できるかどうかを調べることができます。
}}}

===== int GETNUM(var key, str name)
各csvで定義されている名称からその数値を取得します。[[BR]]
例えば、abl.csvで"2,技巧"が定義されていれば、GETNUM(ABL, "技巧")は2を返します。[[BR]]
定義されていない場合は-1を返します。[[BR]]
csvと変数の対応は[exetc Emueraの拡張文法#一般]のページの「文字列による配列変数の要素の指定」に準じます。

===== int STRLENS(str s)
引数strに指定された文字列の長さを測定し、返します。[[BR]]
長さはSHIFT-JISでのバイト数です。つまり全角文字を2文字と数えます。 

===== int STRLENSU(str s)
引数strに指定された文字列の長さを測定し、返します。[[BR]]
長さは単純に文字の数です。つまり全角文字も1文字と数えます。 

===== str SUBSTRING(str s, int start = 0, int length = -1)
sに指定された文字列の部分文字列を返します。[[BR]]
startが0でない場合、指定された位置以降の文字列を返します。[[BR]]
lengthが負の値でない場合、指定された長さの文字列を返します。[[BR]]
いずれもSHIFT-JISでのバイト数です。つまり全角文字を2文字と数えます。

===== str SUBSTRINGU(str s, int start = 0, int length = -1)
SUBSTRINGのUnicode版です。違いは全角文字も1文字と数えることです。

===== str CHARATU(str s, int position = 0)
以下、私家改造版更新履歴より、
{{{
文字列中の任意の文字数目の文字を取得する式中関数CHARATU追加
　書式：CHARATU(<参照文字列>, [取得文字位置])
　内容：文字列の指定した位置の文字を取得する
　　　　処理系はユニコードとなります
}}}

===== int STRFIND(str str, str find, int start = 0)
同名の命令とほぼ同じです。[[BR]]
strの中からfindの文字列を探し、見つかった場所の0から始まるインデックスを返します。[[BR]]
インデックスは全角文字を2文字と数えます。 

見つからなかった場合、-1を返します。[[BR]]
startが指定された場合、startで指定されたインデックスから検索を開始します。[[BR]]
startが指定されても、戻り値はstartからのインデックスではなく、全体のインデックスであることに注意してください。[[BR]]
例えば以下のような結果になります。
{{{
	PRINTFORML {STRFIND("abcabc", "b")}
	PRINTFORML {STRFIND("abcabc", "b", 2)}
;結果
1
4
}}}

===== int STRFINDU(str str, str find, int start = 0)
以下、私家改造版更新履歴より、
{{{
STRFINDのユニコード版STRFINDU実装
　書式：STRFINDU(<検索対象>, <検索する文字列>{, <開始インデックス>})
　内容：STRFINDのユニコード版、返り値の文字の位置と開始インデックスがユニコードでのカウントになっている
}}}


===== int STRCOUNT(str input, str match)
以下、私家改造版更新履歴より、
{{{
文字列中の指定部分文字列の数を取得する命令STRCOUNT追加
　書式：STRCOUNT <検索対象文字列>, <検索文字列>
        STRCOUNT(<検索対象文字列>, <検索文字列>)
　　返り値、ヒットした数
　　ちなみに内部的には正規表現処理なので、検索文字列の書式はC#の正規表現の仕様に準じる
}}}

===== str UNICODE(int value)
引数の値に対応したunicodeの文字を返す命令です。[[BR]]
例えば、以下のスクリプトは白抜きのハートマークを10個表示します。[[BR]]
ただし、この関数ではサロゲートペアを扱うことはできません。[[BR]]
また、フォントが対応していなければ表示できません。
{{{
UNICODE 0x2661
PRINTFORMW %UNICODE(0x2661) * 10%
}}}

なお、EmueraのUnicode対応は完全ではないことに注意してください。[[BR]]
例えばEmueraはサロゲートペアを使用した場合、正確な動作は保証できません。

===== int ENCODETOUNI(str value, int position = 0)
以下、私家改造版更新履歴より、
{{{
ENCODETOUNIの式中関数版を追加
　書式：ENCODETOUNI(<参照文字列>{, [対象文字位置]})
　内容：文字列の対象位置の文字をユニコードのコード値に変換して返す
　　　　位置は省略可でその場合は0（先頭）を対象とします
}}}

===== str REPLACE(str source, str match, str newvalue)
以下、私家改造版更新履歴より、
{{{
文字列置換命令REPLACE実装
　書式：REPLACE(<置換対象文字列>, <置換対象パターン>, <置換後の文字列>)
　内容：置換対象文字列を置換対象パターンで検索し、ヒットしたら置換後の文字列で置き換える
　　内部処理は思いっきり正規表現です。第２引数はC#の正規表現の仕様に準じて動作します。
　　そのため、()や[]、$、/.*+等の正規表現で用いられる記号はエスケープ必須となります
}}}

===== str ESCAPE(str value)
以下、私家改造版更新履歴より、
{{{
文字列を正規表現用にエスケープする式中関数ESCAPEを追加
　書式：ESCAPE([文字列])
　内容：文字列が正規表現中で平文となるように、引数中の文字列の正規表現メタ文字をエスケープして返す
}}}

===== int VARSIZE(str name, int dim = 0)
同名の命令と少し挙動が違います。[[BR]]
nameで指定した変数の配列のサイズ（要素数）を返します。[[BR]]
同名の命令と異なり、
{{{
	X = VARSIZE("FLAG")
}}}
のような形で文字列として指定する必要があります。[[BR]]
また、DITEMTYPEやTAなどの多次元配列変数のサイズを取得する場合、第2引数により次元を指定する必要があります（一番左の要素から順に、0, 1, 2となる）。[[BR]]
多次元配列変数の要素数を一度に取得する場合についてはVARSIZE命令の方を用いてください。

===== int GETTIME()
同名の命令がRETURNに代入する値と同じです。[[BR]]
現在の日時・時刻を数値で返します。[[BR]]
現在日時が2009年3月28日13時5分23秒678ミリ秒であれば、"20090328130523678"を返します。

===== str GETTIMES()
同名の命令がRETURNSに代入する値と同じです。[[BR]]
現在の日時・時刻を文字列で返します。[[BR]]
現在日時が2009年3月28日13時5分23秒678ミリ秒であれば、"2009年03月28日 13:05:23"を返します。

===== int GETMILLISECOND()
西暦0001年1月1日からの経過時間をミリ秒単位で返します。[[BR]]
GETTIME()の結果と異なり単純な加減算ができるので経過時間などを調べるには適しています。

===== int GETSECOND()
西暦0001年1月1日からの経過時間を秒単位で返します。
GETTIME()の結果と異なり単純な加減算ができるので経過時間などを調べるには適しています。 

===== int CHKFONT(str fontname)
引数の名前のフォントがインストールされていれば1を、されていなければ0を返します。[[BR]]
SETFONTの前に呼んでください。

===== int POWER(int x, int y)
同名の命令とほぼ同じです。[[BR]]
xのy乗を返します。

===== int RAND(int min = 0, int max)
同名の変数とほぼ同じです。[[BR]]
RAND(X)はRAND:Xと全く同じ動作をします。[[BR]]
乱数生成器は全く同じで、RANDOMIZEやINITRANDによって乱数を制御できます。[[BR]]
RAND関数では2つの引数を指定することができ、2つ指定された場合は1つ目の引数が乱数の最小値として使われます。[[BR]]
この関数は0～18446744073709551615(2の64乗-1)の間で生成した乱数をmax-minで割った余りにminを加えて返します。[[BR]]
したがって、maxはminより大きい（同じではだめ）値である必要があります。[[BR]]
max-minが符号付64ビット整数(9223372036854775807)の最大値を超える場合にエラーになります。[[BR]]
また、max-minが非常に大きい場合（1京くらい？）、余りを求める方法による偏りが無視できなくなります。

===== int ABS(int n)
指定された数値の絶対値を返します。

===== int SIGN(int n)
指定された数値の符号を返します。[[BR]]
負の値なら-1、0なら0、正の値なら1を返します。

===== int MAX(int n, int m...)
指定された数値のうち、最大の数値を返します。[[BR]]
引数は1つ以上、いくつでも指定できます。

===== int MIN(int n, int m...)
指定された数値のうち、最小の数値を返します。[[BR]]
引数は1つ以上、いくつでも指定できます。

===== int LIMIT(int value, int min, int max)
valueの値を返します。ただし、valueがminより小さいならminを、maxより大きいならmaxを返します。[[BR]]
例えばAに X - Y を代入したいが、代入後の値が0以上100以下であってほしい場合、通常は以下のように書きます。
{{{
A = X - Y
SIF A < 0
	A = 0
SIF A > 100
	A = 100
}}}
LIMIT関数を使うとこれを一行にまとめることができます。
{{{
A = LIMIT(X - Y, 0, 100)
}}}

===== int INRANGE(int value, int min, int max)
valueの値がmin以上max以下であれば1を、valueがminより小さい、またはmaxより大きいなら0を返します。[[BR]]

===== int SQRT(int n)
指定された数値の平方根を返します。[[BR]]
端数は切り捨てます。

===== int GETBIT(int n, int m)
指定された数値nのm番目のビットを返します。[[BR]]
mに指定できる値は0～63までで、範囲外の数値を指定するとエラーになります。[[BR]]
mが定数の場合、例えば5であれば、
{{{
	A = GETBIT(X, 5)
	B = (X & 1p5) != 0
}}}
AとBは同じ結果になります。

===== int CBRT(int value)
===== int LOG(int value)
===== int LOG10(int value)
===== int EXPONENT(int value)
以下、私家改造版更新履歴より
{{{
数学関数を式中関数として追加
　　CBRT（三重根）
　　LOG（自然関数）
　　LOG10(常用対数）
　　EXPONENT（指数関数）
　　書式は全部：関数名(引数)
}}}
Emueraでは小数を扱うことができないため、使用の際には工夫を必要とします。

===== str GETFONT()
現在使用しているフォントの名前を取得します。[[BR]]
これはSETFONT命令で指定した名前と同じです。[[BR]]
SETFONT命令が行われていない時はemuera.configで指定されている標準のフォントの名前を取得します。

===== int GETCOLOR()
現在使用している文字色コードを取得します。[[BR]]
戻り値は16進数で0xRRGGBBとなります。[[BR]]
例えばオレンジ色(R,G,B) = (255, 128, 0)であれば0xFF8000(10進数で16744448)を返します。[[BR]]
色と数字の対応はweb colorについて解説しているWebサイトを参考にするとよいでしょう。[[BR]]
1.731での変更により、SETCOLOR命令もSETCOLOR 0xFF8000のような形式で指定できるようになりました。

===== int GETDEFCOLOR()
コンフィグで指定している文字色コードを取得します。[[BR]]
基本的な仕様はGETCOLORと同様です。[[BR]]

===== int GETBGCOLOR()
現在使用している背景色コードを取得します。[[BR]]
基本的な仕様はGETCOLORと同様です。[[BR]]

===== int GETDEFBGCOLOR()
コンフィグで指定している背景色コードを取得します。[[BR]]
基本的な仕様はGETCOLORと同様です。[[BR]]

===== int GETFOCUSCOLOR()
コンフィグで指定している選択中文字色コードを取得します。[[BR]]
基本的な仕様はGETCOLORと同様です。[[BR]]

===== int GETSTYLE()
現在のフォントのスタイル（太字、斜線など）を取得します。[[BR]]
これはSETSTYLE命令で指定した値と同じです。[[BR]]
SETSTYLE命令が行われていない時は0を返します。

===== str CURRENTALIGN()
現在のALIGNMENTを取得します。[[BR]]
返値はALIGNMENT命令で指定した文字列と同じです（大文字）。[[BR]]
ALIGNMENT命令が行われていない時は初期値のLEFTを返します。

===== int CURRENTREDRAW()
現在のREDRAW状態を取得します。[[BR]]
返値は通常時は1、REDRAW命令を用いて描画を抑制した時は0になります。

===== str TOSTR(int value, str format = "")
数値を文字列に変換する命令です。[[BR]]
変換したい数字を第一引数に、変換の書式を文字列で第二引数に指定します。[[BR]]
第二引数は省略できますが、省略した場合はPRINTFORMの{}内などと同じように単に文字列になります。[[BR]]
この関数は内部でC#のInt64.!ToString()関数を呼んでおり、C#と同じ書式指定ができます。
{{{
A = 438765
PRINTSL TOSTR(A)
PRINTSL TOSTR(A, "x")
PRINTSL TOSTR(A, "X")
PRINTSL TOSTR(A, "D8")
PRINTSL TOSTR(A, "X8")
PRINTSL TOSTR(A, "00000000")
PRINTSL TOSTR(A, "########")
PRINTSL TOSTR(A, "#,###")
PRINTSL TOSTR(A, "0000万0000")

;結果
438765　//標準
6b1ed　//"x" 16進数(小文字)
6B1ED　//"X" 16進数(大文字)
00438765　//"D8" 10進数 + 8桁
0006B1ED　//"X8" 16進数 + 8桁
00438765　//"00000000" 10進数 + 8桁
438765　//"########" 10進数
438,765　//"#,###" 3桁ごとに","
0043万8765　//"0000万0000" 8桁 + 4桁目に"万"
}}}
第二引数が適切でない場合、エラーになります。[[BR]]
これ以上の詳細はC#の数値書式指定文字列について解説しているWebサイトを参考にして下さい。

===== int GETPALAMLV(int value, int maxLV)
===== int GETEXPLV(int value, int maxLV)
第1引数valueで指定した値とPALAMLV又はEXPLVの値を比較し、LVを返します。[[BR]]
第2引数は調査する最大のLVを表します。[[BR]]
"RESULT = GETPALAMLV(A, B)"の結果は
{{{
	RESULT = -1
	REPEAT B
		IF A < PARAMLV:(COUNT + 1)
			RESULT = COUNT
			BREAK
		ENDIF
	REND
	IF RESULT == -1
		RESULT = B
	ENDIF
}}}
と同じです。

===== str TOUPPER (str value)
===== str TOLOWER (str value)
===== str TOHALF (str value)
===== str TOFULL (str value)
引数の文字列に特定の変換をかけた結果を返す関数です。[[BR]]
TOUPPERはアルファベットを大文字にした結果を返し、TOLOWERは小文字化した結果を返します。[[BR]]
TOHALFは全角文字を半角にしますが、対応する半角文字がない全角文字はそのままです。[[BR]]
TOFULLは半角文字を全角にします。

===== int SUMARRAY(var array, int start = 0, int end = ※)
配列の値の総和を返す関数です。[[BR]]
arrayに総和を求めたい1次元数値型配列を指定し、start以上end未満の要素の範囲を合計します。[[BR]]
endを省略した場合、配列の最後までを合計します。[[BR]]
RESULT = SUMARRAY(X, A, B)の結果は
{{{
	RESULT = 0
	FOR COUNT, A, B
		RESULT += X:COUNT
	REND
}}}
と同等です。[[BR]]
加算される値はX:(B - 1)まででX:Bが加算されないことに注意してください。[[BR]]
arrayに指定できるものは数値型1次元配列変数のみで文字列変数や多次元配列は指定できません。[[BR]]
arrayにCFLAGなどのキャラクタ配列を指定した場合、指定されたキャラについてのみ合計します。

===== int MATCH(var array, ? value, int start = 0, int end = ※)
arrayで指定した配列変数の中にvalueと一致する要素がいくつあるかを返す関数です。[[BR]]
valueはarrayと同じ型である必要があります。[[BR]]
arrayに検索対象となる1次元配列を指定し、start以上end未満の要素の範囲で検索します。[[BR]]
endを省略した場合、配列の最後までを対象とします。[[BR]]
RESULT = MATCH(X, Y, A, B)の結果は
{{{
	RESULT = 0
	FOR COUNT, A, B
		IF X:COUNT == Y
			RESULT += 1
		ENDIF
	REND
}}}
と同等です。（X、Yの代わりに文字列配列と文字列式を指定しても動作します）[[BR]]
arrayに指定できるものは1次元配列変数のみで多次元配列は指定できません。[[BR]]
arrayにCFLAGなどのキャラクタ配列を指定した場合、指定されたキャラについてのみ数え上げます。

===== int MAXARRAY(var array, int start = 0, int end = ※)
===== int MINARRAY(var array, int start = 0, int end = ※)
配列の値の最大又は最小値を返す関数です。[[BR]]
arrayに検索対象となる1次元配列を指定し、start以上end未満の要素の範囲で検索します。[[BR]]
endを省略した場合、配列の最後までを対象とします。[[BR]]
RESULT = MAXARRAY(X, A, B)の結果は
{{{
	RESULT = X:A
	FOR COUNT, A, B
		IF X:COUNT > RESULT
			RESULT = X:COUNT
		ENDIF
	REND
}}}
と同等です。[[BR]]
arrayに指定できるものは数値型1次元配列変数のみで文字列変数や多次元配列は指定できません。[[BR]]
arrayにCFLAGなどのキャラクタ配列を指定した場合、指定されたキャラについてのみ検索します。

===== int SUMCARRAY(var carray, int start = 0, int end = CHARANUM)
===== int CMATCH(var carray, ? value, int start = 0, int end = CHARANUM)
===== int MAXCARRAY(var carray, int start = 0, int end = CHARANUM)
===== int MINCARRAY(var carray, int start = 0, int end = CHARANUM)
キャラクタ間を走査するSUMARRAY、MATCH、MAXARRAY、MINARRAYのバリエーションです。[[BR]]
arrayはキャラクタ配列変数でなければなりません。[[BR]]
start, endはキャラクタ登録番号で指定します。[[BR]]
例えば"RESULT = SUMCARRAY(CFLAG:2, A, B)"は以下のようも書けます。[[BR]]
（BはCHARANUMより小さくなければなりません）
{{{
	RESULT = 0
	FOR COUNT, A, B
		RESULT += CFLAG:COUNT:2
	REND
}}}

===== int ISNUMERIC(str value)
文字列を数値としてパース可能か（TOINTで値を取れるか）を判断します。[[BR]]
引数を数値として解釈できる場合、1を返します。それ以外の場合、0を返します。

===== int TOINT(str value)
引数文字列を数値化して返します。ただし、半角数字で構成された文字列のみ数値化できます。[[BR]]
引数を数値として解釈できない場合、0を返します。全角数字の場合も同様です。

===== int CHKDATA(int value)
引数で示される番号のファイルのデータの情報を返し、またRESULT:0,RESULTS:0に代入します。
返り値は以下の値をとります。0の場合のみそのファイルをロードすることができます。[[BR]]
 * 0 - このファイルはロード可能です。
 * 1 - 指定されたファイルは存在しません。 
 * 2 - ゲームのコードが違います。(gamebase.csvの"コード"の値が違うデータ)
 * 3 - バージョンが違います。(gamebase.csvの"バージョン"の値が異なり、許容されるバージョンでもないデータ) 
 * 4 - 上記以外の問題があるファイルです。 
返り値が0のとき、RESULTS:0にはセーブデータのコメント（@SAVEINFOのPUTFORMで入力した文字列、またはSAVEDATAの第２引数）が代入されます。[[BR]]
返り値が0以外のとき、RESULTS:0には"セーブデータのバーションが異なります"などのエラーメッセージが代入されます。[[BR]]
また、CHKDATAを呼んだタイミングがRESULT:0に値を代入する途中でない場合（RESULT:0 = CHKDATA(LOCAL)など）、[[BR]]
RESULT:0にはセーブデータのタイムスタンプ（2009年3月28日13時5分23秒678ミリ秒であれば、RESULT = 20090328130523678）が代入されます。[[BR]]


===== int CHKCHARADATA(str filename)
datフォルダ内の"chara_*.dat"で示されるファイル名のデータの情報を返します。[[BR]]
戻り値はロード可能な場合は0、何らかの理由により不可能な場合は非0です。[[BR]]
また、ロード可能な場合はRESULTS:0にセーブデータのメモを代入し、不可能な場合はその理由をRESULTS:0に代入します。

===== int FIND_CHARADATA(str filename)
LOADCHARAの対象となり得るファイルをdatフォルダの中から探索しファイル名(chara_*.datの*の部分)をRESULTSに代入します。[[BR]]
戻り値はヒット数（発見されたファイル数）です。[[BR]]
引数はchara_*.datの*の部分を指定できます。[[BR]]
例えばFIND_CHARADATA("*あなた*")であれば、chara_*あなた*.datを探し、chara_001あなた.datやchara_あなたABC.datがヒットします。[[BR]]
引数を省略した場合、"*"を指定したことになりchara_*.datを探します。[[BR]]
なお、chara_.dat(*が空文字列)はLOADCHARAで指定できないのでヒットしません。[[BR]]
ヒット数がRESULTSの要素数を超えた場合はエラーにはなりませんが超えた分のファイル名は代入されません。[[BR]]

===== int SAVENOS()
コンフィグ"表示するセーブデータ数"で指定された数を取得します。標準は20です。

===== int PRINTCPERLINE()
コンフィグ"PRINTCを並べる数"で指定された数を取得します。標準は3です。

===== int LINEISEMPTY()
現在PRINTしている行が空行かどうかを判断する式中関数です。[[BR]]
この関数を呼び出した時点で「PRINTL 」を行おうとした場合、[[BR]]
その結果がただの空行になる場合には1が、そうでない場合は0が返ります。[[BR]]
PRINTC系で条件に応じたボタンを順次書き連ねる場合に、最後にこの関数を使用することで、[[BR]]
表示されるボタンがあるかないかを判別し、なければ専用の表示をするといったことが可能です

===== int GROUPMATCH(? key, ? value1, ? value2...)
?はすべて同じ型であること[[BR]]
以下、私家改造版更新履歴より、
{{{
変数の値の複数からの一致確認命令GROUPMATCH実装
　書式：GROUPMATCH(<値1>, <値2>，{<値3>,...})
　内容：値2から値N（任意の数）までの値に値1と同じ値のものが何個あるかを返す、ない場合は当然0
}}}

===== int NOSAMES(? value1, ? value2...)
?はすべて同じ型であること[[BR]]
以下、私家改造版更新履歴より、
{{{
指定した値群が全て異なる値かをチェックする命令NOSAMES実装
　書式：NOSAMES(<値1>, <値2>{, <値3>, ...})
　内容：引数に渡した値が「全て異なる」ものであれば1を返す、そうでなければ0を返す
}}}

===== int ALLSAMES(? value1, ? value2...)
?はすべて同じ型であること[[BR]]
以下、私家改造版更新履歴より、
{{{
指定した値群が全て同じ値かをチェックする命令ALLSAMES実装
　書式：ALLSAMES(<値1>, <値2>{, <値3>, ...})
　内容：引数に渡した値が「全て同じ」であれば1を返す、そうでなければ0を返す
}}}

===== int ISSKIP()
SKIPDISPのフラグが0以外（PRINT等の出力を無視）なら1を、そうでなければ0を返します

===== (int MOUSESKIP)
この関数はEmuera1.810でMESSKIPに統合されました。[[BR]]
MESSKIPを使用してください。[[BR]]
この関数はかつて以下のような処理をしていました。
{{{
右クリックが押されてWAITスキップの状態になっているなら1を、そうでなければ0を返します
マクロ処理時のスキップ中は0を返します。
マクロ処理のスキップと右クリックが競合した場合はマクロを優先し0を返します
}}}
現在ではEscキーによるスキップと右クリックによるスキップを区別せずに1を返します。

===== int MESSKIP()
WAITスキップの状態になっているなら1を、そうでなければ0を返します[[BR]]

===== str CONVERT(int value, ※)
※には2,8,10,16のみが入ります。[[BR]]
第一引数を2,8,10,または16進数で表現した文字列を返す

===== str MONEYSTR(int value, str format = "")
以下、私家改造版更新履歴より、
{{{
式中関数MONEYSTRの引数を拡張
　書式：MONEYSTR([数値]{, [書式指定子]})
　内容：引数で与えられた数値に対して、設定されたお金の単位を付けた文字列を返す
　　　　単位の前置・後置も自動的に処理します
　　　　第2引数はTOSTR()関数と同様の数値の文字列化における変換書式指定子となります
}}}

===== int FINDELEMENT (var array, ? value, int start = 0, int end = ※, int flag)
===== int FINDLASTELEMENT (var array, ? value, int start = 0, int end = ※, int flag)
配列中の特定範囲から特定の要素の位置を取得する関数です。[[BR]]
valueはarrayと同じ型である必要があります。[[BR]]
start、endで指定された配列要素の検索範囲にvalueで指定された内容と同じ要素があれば、その位置を返します。[[BR]]
endを省略した場合、配列の最後までを対象とします。[[BR]]
複数ある場合はFINDELEMENTは最初にヒットしたものを、[[BR]]
FINDLASTELEMENTは最後にヒットしたものを返します。ヒットしない場合は-1を返します。[[BR]]
検索対象が文字列型の場合はREPLACEと同様に正規表現を使えます。[[BR]]
flagは検索対象が文字列型の場合のみ有効で、0であれば文字列の一部が一致でもOKとし、[[BR]]
0以外であれば文字列と完全に一致した場合のみOKとします。[[BR]]

arrayに指定できるものは1次元配列変数のみで多次元配列は指定できません。[[BR]]
arrayにCFLAGなどのキャラクタ配列を指定した場合、指定されたキャラについてのみ数え上げます。

===== str BARSTR(int value, int max, int length)
与えられた引数と同一の引数のBAR命令で表示される文字列と同じ物を取得します。[[BR]]

===== int COLOR_FROMNAME(str colorname)
与えられた引数を色名として判定し0xRRGGBB形式の数値として返します。[[BR]]
該当する色名が存在しない場合、-1を返します。

===== int COLOR_FROMRGB(int r, int g, int b)
与えられたR,G,B値を0xRRGGBB形式の数値として返します。[[BR]]
引数が0-255の範囲外の場合、エラーになります。

===== INRANGEARRAY
===== INRANGECARRAY
以下、私家改造版更新履歴より、
{{{
　○配列内の指定した範囲内の数値を持つ要素数を取得するINRANGEARRAY、INRANGECARRAY追加
　　　書式：INRANGEARRAY([対象一次元数値配列変数], [範囲最小値]、[範囲最大値+1]{, [配列位置初値], [配列位置終値+1]})
　　　内容：最小値 <= 値 < 最大値をとる値を持つ配列中の要素の数を返す

　　　書式：INRANGECARRAY([対象数値型キャラクタ配列変数], [範囲最小値]、[範囲最大値+1]{, [探索キャラ位置初値], [探索キャラ配列位置終値+1]})
　　　内容：キャラクタ配列変数について指定した配列をキャラクタで回して、要素、最小値 <= 値 < 最大値をとる値を持つ要素数を取得する
}}}

===== str GETLINESTR(str letter)
以下、私家改造版更新履歴より、
{{{
○CUSTOMDRAWLINE、DRAWLINEFORMの表示文字列を取得する式中関数GETLINESTR追加
　　　書式：GETLINESTR(<文字列>)
　　　内容：引数文字列をCUSTOMDRAWLINE、DRAWLINEFORMに渡した時に表示される文字列を返す
　☆注意・必ず読んでください☆
　　　この変数及び式中関数が返す文字列の長さが「1行に表示できる文字列長」に対応することは『全く保証されません』
　　　そう思い込んで処理を書いてうまく動かなくてもそれはEmueraのバグではありませんし、この件について当方は一切の責任を負いません
}}}
===== int PRINTCLENGTH()
以下、私家改造版更新履歴より、
{{{
　○PRINTCの文字数を取得するPRINTCLENGTH追加
　　　書式：PRINTCLENGTH()
　　　内容：コンフィグのPRINTCの文字数の値を返す
}}}

===== str STRFORM(str value)
与えられた文字列をPRINTFORMなどと同様の書式付文字列とみなし、展開後の文字列を返します。[[BR]]

===== int GETCONFIG(str value)
===== str GETCONFIGS(str value)
コンフィグ及びreplace.csvの設定項目を整数または文字列で取得します。[[BR]]
取得できる項目は以下の通りです。
{{{
	GETCONFIG("オートセーブを行なう")
	GETCONFIG("単位の位置")
	GETCONFIG("ウィンドウ幅")
	GETCONFIG("PRINTCを並べる数")
	GETCONFIG("PRINTCの文字数")
	GETCONFIG("フォントサイズ")
	GETCONFIG("一行の高さ")
	GETCONFIG("表示するセーブデータ数")
	GETCONFIG("販売アイテム数")
	GETCONFIG("COM_ABLE初期値")
	GETCONFIG("文字色")
	GETCONFIG("背景色")
	GETCONFIG("選択中文字色")
	GETCONFIG("履歴文字色")
	GETCONFIG("PBANDの初期値")
	GETCONFIG("RELATIONの初期値")

	GETCONFIGS("フォント名")
	GETCONFIGS("お金の単位")
	GETCONFIGS("起動時簡略表示")
	GETCONFIGS("DRAWLINE文字")
	GETCONFIGS("システムメニュー0")
	GETCONFIGS("システムメニュー1")
	GETCONFIGS("時間切れ表示")
	GETCONFIGS("BAR文字1")
	GETCONFIGS("BAR文字2")
	GETCONFIGS("描画インターフェース")
}}}


===== str HTML_POPPRINTINGSTR()
現在PRINT中で改行待ちの文字列バッファをHtml形式で取得し、バッファを空にします[[BR]]
pタグはつかないのでALIGNMENT命令によるalignは反映されません。[[BR]]

===== str HTML_GETPRINTEDSTR(int lineNo)
表示済みのラインのうちlineNoで指定した行の内容をhtml形式の文字列として取得します。[[BR]]
行の数え方はLINECOUNTやCLEARLINE命令と同じです。

===== str HTML_ESCAPE(str value)
対象の文字列をHtml向けにエスケープ（文字参照に変換）します。[[BR]]
アンエスケープにはHTML_TOPLAINTEXT関数を使用します。

===== str HTML_TOPLAINTEXT(str value)
対象のhtml文字列をプレーンテキストに変換します。[[BR]]
具体的には、文字列からhtmlタグを削除し文字参照を展開します。[[BR]]

===== int SAVETEXT(str text, int fileNo{, int force_savdir, int force_UTF8})
textで指定したテキストを、ファイル名textXX.txt（例えばfileNoが2ならtext02.txt）に保存します。[[BR]]
この命令はテキストにヘッダーなどを付け加えたり変更したりすることなく文字列そのままを保存します。[[BR]]
この命令は通常はオプション設定の影響を受け、savフォルダ内に作成されたり、UTF-8で保存されます。[[BR]]
第3引数に非0を指定した場合、オプションを無視して強制的にsavフォルダ内に保存します。savフォルダは必要に応じて作成されます。[[BR]]
第4引数に非0を指定した場合、オプションを無視して強制的にUTF-8エンコードで保存します。[[BR]]
成功した場合非0が、失敗した場合0を返します。[[BR]]
短い時間中に同一ファイルに書き込むことを繰り返した場合、ウイルス対策ソフト等の影響で書き込みに失敗する可能性がありますので成否のチェックは重要です。[[BR]]

===== str LOADTEXT(int fileNo{, int force_savdir, int force_UTF8})
LOADTEXT命令版はtextXX.savを読み取りその結果を返します。[[BR]]
第2引数に非0を指定した場合、オプションによらずsavフォルダ内のファイルを探します。[[BR]]
第3引数に非0を指定した場合、UTF-8エンコードで保存されているものとして読み取ります。[[BR]]
失敗した場合、空文字列を返します[[BR]]

===== int GETKEY(int vkey)
キーボード及びマウスボタンの状態を返します。[[BR]]
引数で指定されるキーが押されていれば1、押されていなければ0を返します。[[BR]]
この関数はEmueraのウインドウがアクティブのときのみ1を返し、アクティブ状態でなければキー状態にかかわらず0を返します。[[BR]]
キーコードの数値と実際のキーの対応に関してはマイクロソフト社が提供するMSDNのGetKeyState()の項を参照してください。[[BR]]

===== int GETKEYTRIGGERED(int vkey)
GETKEYと同様にキーボード及びマウスボタンの状態を返します。[[BR]]
GETKEYは現在押されているかどうかを取得するのに対し、GETKEYTRIGGEREDは押された直後のみ1を返します。[[BR]]
すなわち継続して押し続けている場合はGETKEYは1を返しますが、GETKEYTRIGGERDは最初のみ1を返し以降は0を返します。[[BR]]
この関数はEmueraのウインドウがアクティブのときのみ1を返し、アクティブ状態でなければキー状態にかかわらず0を返します。[[BR]]
キーコードの数値と実際のキーの対応に関してはマイクロソフト社が提供するMSDNのGetKeyState()の項を参照してください。[[BR]]

===== int CLIENTWIDTH ()
===== int CLIENTHEIGHT ()
クライアント領域（ウィンドウの描画領域）の現在の幅または高さを取得します。[[BR]]
この数値にはウィンドウ枠やメニューバー、スクロールバー、テキスト入力領域の幅や高さを含みません。[[BR]]
CLIENTHEIGHTはユーザーによってゲーム中に変更される可能性があることに注意して下さい。[[BR]]

===== int MOUSEX()
===== int MOUSEY()
マウスカーソルの現在のX座標またはY座標を取得します。[[BR]]
座標はクライアント領域の左下位置を(0,0)とする相対位置であり、右方向がx軸の正、下方向がy軸の正です。[[BR]]
カーソルがクライアント領域内にある場合MOUSEYは負の値を返すことに注意してください。[[BR]]
クライアント領域の広さはCLIENTWIDTH、CLIENTHEIGHT関数によって取得できます。[[BR]]
（クライアント領域左上を基準とするY座標が必要なら、MOUSEY()+CLIENTHEIGHT()によって取得できます）[[BR]]
この関数はEmueraのウインドウがアクティブでなくても、また、マウスカーソルがウインドウ外であっても正常に動作します。[[BR]]

===== int ISACTIVE()
Emueraのウインドウの状態を返します。[[BR]]
アクティブであれば1、アクティブでなければ0を返します。[[BR]]

===== int SPRITECREATED(str spriteName)
指定した名称のスプライトが作成済みであるなら1を、未作成又は廃棄済みであるなら0を返します。[[BR]]

===== int SPRITEWIDTH(str spriteName)
===== int SPRITEHEIGHT(str spriteName)
指定した名称のスプライトの幅または高さを取得します。[[BR]]
スプライトが未作成又は廃棄済みであるなら0を返します。[[BR]]

===== int SPRITEPOSX(str spriteName)
===== int SPRITEPOSY(str spriteName)
指定した名称のスプライトの相対位置のX、Yを取得します。[[BR]]
スプライトが未作成又は廃棄済みであるなら0を返します。[[BR]]
相対位置のX、Yが0なのか未作成又は廃棄済であるのかの区別には別途SPRITECREATEDを呼び出してください。[[BR]]

===== int SPRITESETPOS(str spriteName, int posx, int posy)
指定した名称のスプライトの相対位置のX、Yを設定します。[[BR]]
成功した場合は非0を、指定したスプライトが未作成又は廃棄済み等の理由で失敗した場合には0を返します。[[BR]]

===== int SPRITEMOVE(str spriteName, int movex, int movey)
指定した名称のスプライトの相対位置のX、Yに指定した値を加算します。[[BR]]
成功した場合は非0を、指定したスプライトが未作成又は廃棄済み等の理由で失敗した場合には0を返します。[[BR]]





