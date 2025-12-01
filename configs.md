midoriの設定をいじる場合は、midori.settingをいじればいいです。

ここではmidori.settingの仕様を載せてます。

ちなみに、四則演算記号などにrequire,replaceと書いていますが、

これはmidoriをjsにコンパイルする際にmidori内でrequireと一致する構文を見つけたとき、

jsとして解釈できるreplaceの形式に置き換えますよという意味です。

xarg,yargは左の引数、右の引数を意味します。

# setting

## notation

mathematicalは、documentで述べた省略記法が有効な設定です。

strictにすると、省略記法は使えなくなります。

## minMathematicalFuncLength
minMathematicalFuncLengthは関数名の最小の長さです。

デフォルトで2ですが、これはf(x)のような関数を使えないことを意味します。

x*(x+1)のような式をx(x+1)として書くために、この制限があります。

## number
type:Literal

require:Number

replace:c32.const(Number,0)

## abs
type:UniqueExpression

require:|xarg|

replace:c32.abs(xarg)

## der
type:function

require:function'(call)

replace:c32.der(function)(call)

## constants

定数は配列でいくらでも与えられます。

constants:[{identifier:"constantname",value:replace},...]

例えば虚数単位は

{identifier:"i",value:c32.const(0,1)}

## functions

関数は配列でいくらでも与えられます。

constants:[{name:"js内での関数名",replace:"midori内で置き換わる名前"},...]

たとえばMath.sin(x)をsin(x)として使いたいとき、

{name:"Math.sin",replace:"sin"}

とします。

## sum
type:BinaryExpression

operator:+

require:"xarg+yarg"

replace:"c32.sum(xarg,yarg)"

## sub
type:BinaryExpression

operator:-

require:"xarg-yarg"

replace:"c32.sub(xarg,yarg)"

## mul
type:BinaryExpression

operator:*

require:"xarg*yarg"

replace:"c32.mul(xarg,yarg)"

## quot
type:BinaryExpression

operator:/

require:"xarg/yarg"

replace:"c32.quot(xarg,yarg)"

## pow
type:BinaryExpression

operator:^

require:"xarg^yarg"

replace:"c32.pow(xarg,yarg)"

## mod
type:BinaryExpression

operator:%

require:"xarg%yarg"

replace:"c32.mod(xarg,yarg)"

## sqrt
type:UnaryExpression

operator:$

require:"xarg$"

replace:"c32.sqrt(xarg)"

## fact
type:UnaryExpression

operator:!

require:"xarg!"

replace:"c32.fact(xarg)"

## conjugate
type:UnaryExpression

operator:~

require:"xarg~"

replace:"c32.conjugate(xarg)"

## angle
type:UnaryExpression

operator:°

require:"xarg°"

replace:"c32.Arg(xarg)"

## gt
type:BinaryExpression

operator:>

require:"xarg>yarg"

replace:"xarg[0]>yarg[0]"

## ge
type:BinaryExpression

operator:>=

require:"xarg>=yarg"

replace:"xarg[0]>=yarg[0]"

## lt
type:BinaryExpression

operator:<

require:"xarg<yarg"

replace:"xarg[0]<yarg[0]"

## le
type:BinaryExpression

operator:<=

require:"xarg<=yarg"

replace:"xarg[0]<=yarg[0]"

## eq
type:BinaryExpression

operator:= or ==

require:"xarg=yarg"

replace:"xarg[0]==yarg[0]"

## dot
type:BinaryExpression

operator:・

require:"xarg・yarg"

replace:"c32v.dot(xarg,yarg)"