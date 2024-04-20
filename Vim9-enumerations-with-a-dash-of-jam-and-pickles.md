Having read `:help enum` (supported since `v9.1.0219`) and  
getting the hang of it after playing with some code, one may  
still wonder about a thing or two.

Let me try to answer a few questions by referencing some  
[ported examples](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099) from [the source code](https://github.com/jbloch/effective-java-3e-source-code) published for _Effective  
Java_, 3rd Edition, _and_ resorting to my own concoction  
otherwise.

<details>

<summary>How do I encapsulate behaviour in <code>enum</code> values?</summary>

Store a `Funcref` in an instance variable and invoke it with  
an instance method.

[Example 1](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_34-vim-L4-L28):

```
enum PayType
    WEEKDAY((minsWorked: number, payRate: number): number =>
		    minsWorked <= PayType.MINS_PER_SHIFT
	? 0
	: ((minsWorked - PayType.MINS_PER_SHIFT) * payRate / 2)),
    WEEKEND((minsWorked: number, payRate: number): number =>
		    minsWorked * payRate / 2)

    const _OvertimePayer: func(number, number): number

    def new(OvertimePayer: func(number, number): number)
	this._OvertimePayer = OvertimePayer
    enddef

    def Pay(minsWorked: number, payRate: number): number
	const basePay: number = minsWorked * payRate
	return (basePay + this._OvertimePayer(minsWorked, payRate))
    enddef

    def string(): string
	return this.name
    enddef

    static const MINS_PER_SHIFT: number = 8 * 60
endenum
```

[Example 2](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_38-vim-L12-L28):

```
enum BasicOperation implements Operation
    PLUS(((x: float, y: float): float => x + y), "+"),
    MINUS(((x: float, y: float): float => x - y), "-"),
    TIMES(((x: float, y: float): float => x * y), "*"),
    DIVIDE(((x: float, y: float): float => x / y), "/")

    const Op: func(float, float): float
    const _symbol: string

    def new(this.Op, symbol: string)
	this._symbol = symbol
    enddef

    def string(): string
	return this._symbol
    enddef
endenum
```

When there are no multiple implementations to begin with and  
this indirection would prove extraneous, simply encapsulate  
the logic in an instance method instead.

[Example 3](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_34-vim-L30-L52):

```
enum PayrollDay
    MONDAY(PayType.WEEKDAY),
    TUESDAY(PayType.WEEKDAY),
    WEDNESDAY(PayType.WEEKDAY),
    THURSDAY(PayType.WEEKDAY),
    FRIDAY(PayType.WEEKDAY),
    SATURDAY(PayType.WEEKEND),
    SUNDAY(PayType.WEEKEND)

    const _payType: PayType

    def new(payType: PayType)
	this._payType = payType
    enddef

    def Pay(minutesWorked: number, payRate: number): number
	return this._payType.Pay(minutesWorked, payRate)
    enddef

    def string(): string
	return this.name
    enddef
endenum
```

</details>


<details>

<summary>How do I forward-declare an <code>enum</code> (or a <code>class</code>)?</summary>

Declare an `interface` with variables (methods) that duplicate  
`enum` value API variables (methods) and have this `interface`  
implemented by that `enum`.

<details>

<summary>An <code>enum</code> example.</summary>

Example 4A (`common.vim`):

```
vim9script

# Mimic ":help enum-ordinal".
export interface Position
    var positional: number
endinterface

# Claim ":help enum-ordinal".
export interface Order
    var ordinal: number
endinterface

# Claim ":help object-string()".
export interface Text
    def string(): string
endinterface

export def ReverseCompareByOrdinal(a: Order, b: Order): number
    return (b.ordinal - a.ordinal)
enddef

export def CompareByPositional(a: Position, b: Position): number
    return (a.positional - b.positional)
enddef
```

Example 4B (`month.vim`):

```
vim9script

import './common.vim'

# See https://en.wikipedia.org/wiki/Roman_calendar#Legendary_10-month_calendar
enum Month implements common.Position, common.Order, common.Text
    JANUARY(11), FEBRUARY(12), MARCH(1),
    APRIL(2), MAY(3), JUNE(4),
    JULY(5), AUGUST(6), SEPTEMBER(7),
    OCTOBER(8), NOVEMBER(9), DECEMBER(10)

    const positional: number

    def string(): string
	const head: string = this.name[0 : 2]
	return head[0] .. tolower(head[1 : 2])
    enddef
endenum

enum NoMonth implements common.Text
    ONLY

    def string(): string
	return ""
    enddef
endenum

# Since neither "Month" nor "NoMonth" are exported, we need to upcast their
# values to a common exported type these enums implement, and we have but
# "common.Text".

export const NO_MONTH: common.Text = NoMonth.ONLY

export const RETROGRADE_FROM_WINTER_SOLSTICE: list<common.Text> = copy(Month.values)
#   ->sort((a: Month, b: Month) =>
#	common.ReverseCompareByOrdinal(<common.Order>a, <common.Order>b))
    ->sort(common.ReverseCompareByOrdinal)

export const FROM_SPRING_EQUINOX: list<common.Text> = copy(Month.values)
#   ->sort((a: Month, b: Month) =>
#	common.CompareByPositional(<common.Position>a, <common.Position>b))
    ->sort(common.CompareByPositional)

export const ALPHABETICAL: list<common.Text> = copy(Month.values)
    ->sort()
```

Example 4C (`test.vim`):

```
vim9script

import './month.vim'

echo month.RETROGRADE_FROM_WINTER_SOLSTICE
echo month.FROM_SPRING_EQUINOX
echo month.ALPHABETICAL
echo get(month.ALPHABETICAL, 13, month.NO_MONTH)

for month_ in (month.ALPHABETICAL + [month.NO_MONTH])
    echo month_.string()
endfor
```

</details>


<details>

<summary>A <code>class</code> example.</summary>

(The difference listing for [the second revision](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099/revisions) of the gist  
showcases how to introduce an `interface` to this end.)

[Example 5A](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_45-vim-L21-L24):

```
interface Packable
    var suit: Suit
    var rank: Rank
endinterface
```

Do not `:defcompile` functions that have forward references!

[Example 5B](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_45-vim-L38-L48):

```
def NewDeck(): list<Packable>
    var result: list<Packable> = []

    for suit in Suit.values
	for rank in Rank.values
	    add(result, Card.new(suit, rank))
	endfor
    endfor

    return result
enddef
```

[Example 5C](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_45-vim-L52-L64):

```
class Card implements Packable
    const suit: Suit
    const rank: Rank

    def new(this.suit, this.rank)
    enddef

    def string(): string
	return printf("%s of %sS", string(this.rank), string(this.suit))
    enddef

    static const NEW_DECK: list<Packable> = NewDeck()
endclass
```

</details>

</details>


<details>

<summary>How do I express a <code>null_enum_value</code>?</summary>

There are options.

One approach is to declare an additional `enum` value for this  
very representation (a value with its `enum-ordinal` number of  
zero can stand out well).  Give it a name that would spell  
out its purpose (`INVALID`, `NONE`, `OTHER`, etc.) and carefully  
accommodate `enum-values` so that there are API methods with  
which this value is filtered out.  (Note that the original  
Java example prefers brevity and sticks with `null`, but calls  
it out as poor practice in its accompanying text.)

[Example 6](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_37-vim-L4-L28):

```
enum PhaseV1
    OTHER, SOLID, LIQUID, GAS
endenum

enum TransitionV1
    OTHER(	PhaseV1.OTHER,	PhaseV1.OTHER),
    MELT(	PhaseV1.SOLID,	PhaseV1.LIQUID),
    FREEZE(	PhaseV1.LIQUID,	PhaseV1.SOLID),
    BOIL(	PhaseV1.LIQUID,	PhaseV1.GAS),
    CONDENSE(	PhaseV1.GAS,	PhaseV1.LIQUID),
    SUBLIME(	PhaseV1.SOLID,	PhaseV1.GAS),
    DEPOSIT(	PhaseV1.GAS,	PhaseV1.SOLID)

    const from: PhaseV1
    const to: PhaseV1

    def new(this.from, this.to)
    enddef

    static def From(from: PhaseV1, to: PhaseV1): TransitionV1
	return transitionsV1
	    ->get(from.name, {})
	    ->get(to.name, TransitionV1.OTHER)
    enddef
endenum
```

[Example 7](https://gist.github.com/zzzyxwvut/2710e866e8f759a24a562a758cc35099#file-ej_v3_37-vim-L67-L84):

```
    for ph in slice(PhaseV1.values, 1)
	transitionsV1[ph.name] = {}
    endfor

    for tr in slice(TransitionV1.values, 1)
	const from: dict<TransitionV1> = get(transitionsV1, tr.from.name, {})
	from[tr.to.name] = tr
    endfor

    for from in PhaseV1.values
	for to in PhaseV1.values
	    const tr: TransitionV1 = TransitionV1.From(from, to)

	    if tr != TransitionV1.OTHER
		add(resultV1, printf("%s to %s : %s", from.name, to.name, tr.name))
	    endif
	endfor
    endfor
```

Another approach is to have a common `interface` implemented  
by _two_ `enum`s.  One `enum` would be a usual `enum` with relevant  
values, the other `enum` would only have a single value that  
serves as [`null`](https://en.wikipedia.org/wiki/Null_object_pattern).  Neither `enum` would be exportable, only  
their values upcast to this `interface` would be available,  
along with the `interface`, elsewhere.

`Month` and `NoMonth` `enum`s from Example 4B (see above) can  
serve as an example.


When either approach seems to be rather extravagant, there  
is always a plain `null_object`.

</details>


<details>

<summary>How many <code>enum</code> values can be declared?</summary>

More than 65535 `enum` values can be instantiated.

</details>
