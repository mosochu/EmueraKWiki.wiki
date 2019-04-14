[[PageOutline(start=3, depth=4, type=unordered)]]
=== ヘッダーファイル
ERBフォルダの中には拡張子ERBのファイルのほか、拡張子ERHのファイルを置くことができます。[[BR]]
ERHファイルにはERBより先に処理すべき内容を記載します。[[BR]]
具体的には#DIM及び#DIMSによる広域変数の定義と#DEFINEによるマクロの定義です。[[BR]]
ヘッダー中に#DIM、#DIMSと#DEFINE以外の行を書いてはいけません。[[BR]]
[[BR]]
EmueraはERBフォルダ内に置かれた*.ERHを全て読んでいきます。[[BR]]
処理順はcsvフォルダ内のファイル→*.ERH→*.ERBの順なのでERHの効果はCSVフォルダ内の記述には及びません。[[BR]]
逆に、_rename.csvによる置換は*.ERHにも適用されます。[[BR]]
eramakerEXは*.ERHには_rename.csvを適用しないため、ERHファイルを用いるとeramakerEXとの互換性は失われます。

==== 広域変数の宣言
※[UserVars ユーザー定義の変数]も参照してください。[[BR]]
[[BR]]
ヘッダーファイルでは新しい変数を宣言することができます。[[BR]]
これはERB中で宣言するプライベート変数とは異なり、ERB中の全ての箇所から参照できる広域変数になります。[[BR]]
プライベート変数とは異なりDYNAMIC、STATICの区別はなく、REFを用いた参照型変数を宣言することもできませんが、CONSTを用いた定数は同様に宣言できます。[[BR]]
宣言できる変数は3次元変数までを宣言することができます。[[BR]]
要素数を指定しない場合、要素数1の配列になるので非配列変数のように使うこともできます。[[BR]]
変数宣言は以下のように#DIM又は#DIMSにより行います。[[BR]]
なお、#DIM HOGE,1,2のようにすると二次元配列になります。[[BR]]
{{{
<*.ERH>
	#DIM MY_INT
	#DIM MY_INT_ARRAY, 100
	#DIMS MY_STR
	#DIMS MY_STR_ARRAY, 100
}}}
ERH中で上のように定義しておくことで、ERB中では
{{{
<*.ERB>
	MY_INT = 100
	MY_INT_ARRAY:10 = MY_INT_ARRAY:10 + 45
	MY_STR = あああ
	PRINTFORML {MY_INT_ARRAY:10} %MY_STR%
}}}
のように変数として使用できます。[[BR]]
#DIMによる変数宣言の要素数の指定は数値で行う他に定数式でも指定できます。[[BR]]
ただし、*.ERB中の#DIMと異なりマクロが展開されないことに注意してください。[[BR]]

===== SAVEDATA キーワード
変数宣言時にSAVEDATAキーワードを加えることでセーブされる変数が宣言できます。[[BR]]
ただしSAVEDATAキーワードを用いてセーブ可能な多次元変数を宣言する場合、オプション「セーブデータをバイナリ形式で保存する」が有効になっている必要があります。[[BR]]
{{{
<*.ERH>
	#DIM SAVEDATA MY_INT_ARRAY, 100
	#DIMS SAVEDATA MY_STR_ARRAY, 100
}}}
このように宣言することでMY_INT_ARRAY、MY_STR_ARRAYの内容はDAYやMONEYなどの既存変数と同様にセーブされロードされます。[[BR]]
逆に言えばSAVEDATAキーワードを付けずに宣言した変数はセーブされず、ロード時には初期化されます。


===== CHARADATA キーワード
変数宣言時にCHARADATAキーワードを加えることでキャラクタ変数が宣言できます。[[BR]]
CHARADATAはSAVEDATAキーワードと同時に使用することができます。
{{{
<*.ERH>
	#DIM CHARADATA C_INT_ARRAY, 100
	#DIMS CHARADATA C_STR_ARRAY, 100
	#DIM CHARADATA SAVEDATA CS_INT_ARRAY, 100
}}}
上の例ではC_INT_ARRAY、C_STR_ARRAYはキャラクタ変数ですがセーブロードはされません。[[BR]]
CS_INT_ARRAYはキャラクタ変数であり、かつセーブもロードもされます。

===== GLOBAL キーワード
変数宣言時にGLOBALキーワードを加えることでグローバル変数が宣言できます。[[BR]]
GLOBALはSAVEDATAキーワードと同時に使用することができます。
{{{
<*.ERH>
	#DIM GLOBAL G_INT_ARRAY, 100
	#DIMS GLOBAL G_STR_ARRAY, 100
	#DIM GLOBAL SAVEDATA GS_INT_ARRAY, 100
}}}
グローバル変数は通常のセーブロード時にはロードも初期化もされません。[[BR]]
この性質のため、異なるセーブデータ間でのデータの共有に使うことができます。[[BR]]
GLOBALとSAVEDATAキーワードを同時に使用した場合、SAVEGLOBAL, LOADGLOBAL命令によってglobal.savファイルに読み書きされる変数となります。

[[BR]]
その他、初期値や定数化などの詳細は[UserVars ユーザー定義の変数]を参照してください。

==== マクロの定義
ここでいうマクロとはERBコード中の文字列を、あらかじめ定義した別の文字列へ置換する機能です。[[BR]]
マクロと名前は付いていますがEmueraの実行中にF1～F12キーで使えるキーボードマクロとは関係ありません。[[BR]]
この機能はCやC++の#defineを参考に作られています。[[BR]]
ERHファイル中でマクロを定義することで全てのERBファイル内のコードに適用されます。[[BR]]

===== 基本的な使い方
マクロは典型的には以下のように定義します。
{{{
<*.ERH>
	#DEFINE <置換元識別子> <置換先式>
}}}
これでERB中で<置換元識別子>が<置換先式>に置換されます。
例えば、.ERH中で
{{{
<*.ERH>
	#DEFINE FIVE 5
}}}
と定義しておくと、.ERB中のFIVEという文字列が5に置換されます。
例えば
{{{
<*.ERB>
	X = FIVE
}}}
は
{{{
(展開後)
	X = 5
}}}
と展開されます。[[BR]]
[[BR]]
マクロには行末コメントをつけることもできます。[[BR]]
セミコロン以降はコメントとして無視されます。[[BR]]
セミコロン以降はマクロに含まれず、展開されることはありません。[[BR]]
{{{
<*.ERH>
	#DEFINE FIVE 5 ;コメント
<*.ERB>
	X = FIVE + FIVE
(展開後)
	X = 5 + 5
}}}
[[BR]]
マクロの展開はほぼ文字列そのままで行われることに注意してください。
{{{
<*.ERH>
	#DEFINE SIX           1 + 5
	#DEFINE NINE          8 + 1
<*.ERB>
	X = SIX * NINE
}}}
はXに6*9、すなわち36が代入されると思うかもしれませんが、実際には
{{{
(展開後)
	X = 1 + 5 * 8 + 1
}}}
と展開されるので掛け算が優先されて X = 42 になります。[[BR]]
[[BR]]
マクロは"～～"など定数文字列にも展開できますし、変数や関数、式にもできます。[[BR]]
#DEFINEの右側の文字列がそのまま展開されると考えればだいたいのところは理解できるでしょう。
{{{
<*.ERH>
	#DEFINE HOGE        "ほげほげ"
	#DEFINE PIYO        A
	#DEFINE FUGA        DA:10
	#DEFINE HOGERA      LOCAL + MY_FUNC(X, Y)
<*.ERB>
	X = STRLEN(HOGE)
	Y = PIYO + 5
	FUGA:20 += PIYO
	LOCAL = HOGERA

	@MY_FUNC(ARG, ARG:1)
	#FUNCTION
		～略～
(展開後)
	X = STRLEN("ほげほげ")
	Y = A + 5
	DA:10:20 += A
	LOCAL = LOCAL + MY_FUNC(X, Y)

	@MY_FUNC(ARG, ARG:1)
	#FUNCTION
		～略～
}}}
[[BR]]
マクロは文字列そのままで展開されるという仕様上、置換先を完結した式ではなく演算子や式の一部とすることもできます。[[BR]]
ただしこのような使い方は推奨しません。[[BR]]
よほど慎重に使わないとコードの可読性を著しく損ねることになります。[[BR]]
{{{
<*.ERH>
	#DEFINE PLUS       +
	#DEFINE FIVEPLUS   5 +
<*.ERB>
	X = 1 PLUS 2
	Y = FIVEPLUS 2
(展開後)
	X = 1 + 2
	Y = 5 + 2
}}}

===== マクロの多重展開
マクロを含むマクロを定義することができます。
そのようなマクロはERBのロード時にマクロが適用できなくなるまで多重展開されます。[[BR]]
{{{
<.ERH>
	#DEFINE FIVE_1 5
	#DEFINE FIVE_2 FIVE_1 + FIVE_1
	#DEFINE FIVE_3 FIVE_2 + FIVE_2
<.ERB>
	X = FIVE_3
(展開後)
	X = 5 + 5 + 5 + 5
}}}
展開を一定回数繰り返してもマクロが残っている場合、Emueraは自己参照又は循環参照マクロの疑いありとして処理を打ち切り、エラー終了します。[[BR]]
以下のような自己参照又は循環参照するマクロを作ってしまわないように気をつけてください。
{{{
<.ERH>
	#DEFINE HOGE HOGE
	#DEFINE PIYO FUGA + 1
	#DEFINE FUGA PIYO + 2
<.ERB>
;エラーになる
	X = HOGE
	Y = PIYO
}}}

===== プリプロセッサ
ある名称のマクロが定義されているかどうかによって複数の行を実行するかどうか、分岐することができます。[[BR]]
{{{[IF XXX]行と[ENDIF]行の間の行はXXXがDEFINEされている場合のみ実行されます。}}}
例えば以下のように使います
{{{
<*.ERB>
	[IF HOGE]
		PRINTL HOGEが定義されている
	[ELSEIF PUYO]
		PRINTL HOGEが定義されていない
		PRINTL PUYOが定義されている
	[ELSE]
		PRINTL HOGEもPUYOも定義されていない
	[ENDIF]
}}}

この目的のため、空のマクロ（置換先のないマクロ）も定義できます。
{{{
<*.ERH>
	#DEFINE HOGE
}}}

===== マクロの制限
マクロが展開されるのは基本的に式中のみです。[[BR]]
{{{
<*.ERH>
	#DEFINE FIVE 5
<*.ERB>
	PRINT FIVE
}}}
は単に"FIVE"の文字がPRINTされるだけです。[[BR]]
これは PRINT X がXの値ではなくXという文字をPRINTするだけなのと同じです。[[BR]]
[[BR]]
マクロの置換先は代入演算子及び、代入演算子を含む式にすることはできません。[[BR]]
以下のマクロ定義はエラーになります。
{{{
<*.ERH>
;エラーになる
	#DEFINE HOGE =
	#DEFINE PUGE X = 1
}}}
マクロの置換先は式の部分でも可能だと書きましたが、括弧の対応だけはマクロの中で完結している必要があります。
以下のマクロ定義はエラーになります。
{{{
<*.ERH>
;エラーになる
	#DEFINE HOGE ( X +
	#DEFINE PUGE Y )
<*.ERB>
	Z = HOGE PUGE
}}}
[[BR]]
マクロの置換先を命令にすることはできません。[[BR]]
以下のマクロ定義はエラーになります。
{{{
<*.ERH>
	#DEFINE MY_PRINTL     PRINTL
<*.ERB>
	MY_PRINTL これはPRINTLです
(展開後)
	;エラーになる
}}}
[[BR]]
前記の通り、マクロは*.ERBにのみ適用され、*.csvと*.ERHには適用されません。[[BR]]
また*.ERB内でもプリプロセッサ、属性名、及び行頭の記号には適用されません。[[BR]]
![SKIPSTART]など、#DIMや#FUNCTIONなど、@EVENTFIRSTなどの@の部分、は置換対象外です。[[BR]]
例えば#DEFINE HOGE SKIPSTART　としても、![HOGE]でコメント化開始とはなりません。[[BR]]
ただし、#以降の文字列であっても#DIMの変数名などは置換対象になります。[[BR]]
例えば下記のコードは
{{{
<*.ERH>
	#DEFINE HOGE MY_INT
	#DEFINE FIVE 5
<*.ERB>
	@FUNC
	#DIM HOGE, FIVE
	HOGE:0 = 10
(展開後)
	@FUNC
	#DIM MY_INT, 5
	MY_INT:0 = 10
}}}
のように展開されるので正常に動作します。