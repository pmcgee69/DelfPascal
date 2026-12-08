# Delf: the features, each in a few lines
Every example below is a whole program in [`features/`](features/); what it prints is from running it (delfc, then Delphi 13's dcc64). The frame is left off here: `{$APPTYPE CONSOLE}`, the program line, `Readln`.

## Three levels: Delphi, Delf migrating, Delf

One file can be at any of three levels, and moves up when its owner chooses:

| Level | The file | Delf's features | Rules plain Delphi breaks | Output |
|---|---|---|---|---|
| **Delphi** | `.pas`, `.dpr` | no | not checked | the file as it is |
| **Delf, migrating** | `.delf` with `{ delf: migrate }` on its first lines | all | **warnings**: it builds | rewritten |
| **Delf** | `.delf` | all | **errors** | rewritten |

Rename a Delphi file to `.delf` with the marker, and it builds the same day, with every Delf feature to use; take the marker out when the warnings are gone. Each program below is run at all three levels.

### A constant passed where it can change

Delphi lets an inline constant reach a `var` parameter, and the constant changes.

```pascal
procedure Bump(var X: Integer);
begin
  Inc(X);
end;

begin
  const Limit: Integer = 10;
  Bump(Limit);                            // a constant, changed
  Writeln(Limit);
end.
```

| Level | delfc says | Then |
|---|---|---|
| **Delphi** | (nothing) | builds, prints `11` |
| **Delf, migrating** | warning: Limit is const, so it can't be passed to var parameter X of Bump, which may change it (Delphi lets an inline constant through: experiment 63); declare it with var if it changes | builds, prints `11` |
| **Delf** | error: Limit is const, so it can't be passed to var parameter X of Bump, which may change it (Delphi lets an inline constant through: experiment 63); declare it with var if it changes | doesn't build |

[`features/levels/02-const-to-var.delf`](features/levels/02-const-to-var.delf)

## Compile-time: work done while building

Some work needn't be done each time the program runs: it can be done once, while building, and the answer written into the program. Zig calls it comptime, C++ `constexpr`, Rust `const fn`. Delf's first case is a table: `DelfTabulate(F)` runs `F` on every value of its parameters' types.

### A table made by running your own function

You write `Dist` once, as the definition. The directive asks delfc to run it for every pair of colours while building and write the answers down as a constant.

```pascal
type
  TColour = (Red, Orange, Yellow, Green, Blue, Violet);

// the steps round the colour wheel from A to the next B
function Dist(A, B: TColour): Integer;
begin
  Result := (Ord(B) - Ord(A) + 5) mod 6 + 1;
end;

// run at build time: a .inc holding the 6 x 6 table, remade when Dist changes
{$inc const StepsTo = DelfTabulate(Dist)}

begin
  Writeln(StepsTo[Red][Blue], ' ', StepsTo[Violet][Red], ' ', StepsTo[Green][Green]);
end.
```

delfc writes the directive's line as an include, the directive kept as a comment:

```pascal
{$I 01-tabulate.StepsTo.tab.inc} // {$inc const StepsTo = DelfTabulate(Dist)}
```

and, beside the source, `01-tabulate.StepsTo.tab.inc`:

```pascal
{ DelfTabulate(Dist) in 01-tabulate.delf: made by delfc, not by hand, and remade when the text it's made from changes (hash 2c3697489176b952) }
const StepsTo: array[TColour] of array[TColour] of Integer = (
  (6, 1, 2, 3, 4, 5),
  (5, 6, 1, 2, 3, 4),
  (4, 5, 6, 1, 2, 3),
  (3, 4, 5, 6, 1, 2),
  (2, 3, 4, 5, 6, 1),
  (1, 2, 3, 4, 5, 6));
```

which prints

```
4 1 6
```

**How it works.** delfc takes the text before the directive, adds a main block that calls `Dist` for every pair and prints the answers, compiles that with dcc and runs it; the answers become the constant. The first line of the `.inc` holds a hash of the text it was made from: while the text is the same, the next build uses the `.inc` as it is, with no compiler run; when `Dist` changes, the next build makes it again. The `.inc` goes in version control with the source, so a build on another machine needs nothing new.

**In the editor**, nothing is run. Hovering over the directive shows the first lines of the table, or says the table is older than `Dist` and a build will remake it; Find Declaration on `StepsTo` opens the `.inc` at the constant.

**So far:** in programs; parameters of enums, subranges, `Boolean` and `Byte`; results of integers, Booleans, characters, strings and enums; up to 65,536 entries.

[`features/comptime/01-tabulate.delf`](features/comptime/01-tabulate.delf)

## The language: what Delf source can say

### Bindings and the arrow

`X ← e` is `const X := e`: most local values are never reassigned, so the arrow is the short form. A tuple binds each name.

```pascal
begin
  Total ← 17;                             // const Total := 17, its type inferred
  (Q, R) ← (Total div 5, Total mod 5);    // a tuple binds each name
  const Name := 'delf';
  Writeln(Name, ': ', Total, ' = 5 * ', Q, ' + ', R);
end.
```

prints

```
delf: 17 = 5 * 3 + 2
```

[`features/language/01-bindings.delf`](features/language/01-bindings.delf)

### Lambdas and function types

`λX -> e`, and `(Integer -> Integer)` as a parameter type.

```pascal
// (Integer -> Integer): a function type, written as it reads
function Twice(const F: (Integer -> Integer); X: Integer): Integer;
begin
  Exit( F(F(X)) );
end;

begin
  Writeln(Twice(λX -> X + 3, 10));
  Writeln(Twice(λX -> X * X, 3));
end.
```

prints

```
16
81
```

[`features/language/02-lambdas.delf`](features/language/02-lambdas.delf)

### Tuples

A function can return two values; a tuple can be taken apart where it is declared, and assigned to swap.

```pascal
function MinMax(const Xs: TArray<Integer>): (Integer, Integer);
begin
  var (Lo, Hi) := (Xs[0], Xs[0]);
  for var X in Xs do
  begin
    if X < Lo then Lo := X;
    if X > Hi then Hi := X;
  end;
  Exit( (Lo, Hi) );
end;

begin
  const (Lo, Hi) := MinMax([4, 9, 1, 7]);
  var (A, B) := (Lo, Hi);
  (A, B) := (B, A);                       // a swap, no temporary
  Writeln(Lo, ' ', Hi, ' / ', A, ' ', B);
end.
```

prints

```
1 9 / 9 1
```

[`features/language/03-tuples.delf`](features/language/03-tuples.delf)

### Generic routines, their types inferred

A free generic routine, no class around it; `T` read from the arguments.

```pascal
// a free generic routine: no class to hold it
function Last<T>(const Xs: TArray<T>): T;
begin
  Exit( Xs[High(Xs)] );
end;

begin
  const Ns: TArray<Integer> = [3, 4, 5];
  const Ss: TArray<string> = ['a', 'b'];
  Writeln(Last(Ns), ' ', Last(Ss));       // T = Integer, then string: from the arguments
end.
```

prints

```
5 b
```

[`features/language/04-generic-inference.delf`](features/language/04-generic-inference.delf)

### Sum types and `match`

A type that is one of several cases, each with its own fields. A `match` must cover every case.

```pascal
type
  TShape =
    | Circle(R: Double)
    | Rect(W: Double; H: Double);

// every case covered, or delfc names the one missing
function Area(const S: TShape): Double;
begin
  Exit( match S of
          | Circle(R)  : Pi * R * R
          | Rect(W, H) : W * H
        end );
end;

begin
  Writeln(Area(Rect(2, 3)):0:1, ' ', Area(Circle(1)):0:2);
end.
```

prints

```
6.0 3.14
```

[`features/language/05-sum-types.delf`](features/language/05-sum-types.delf)

### `Optional<T>` and narrowing

No sentinel for "not found". `if … is Present(I)` gives the value a name where it is known to be there.

```pascal
// no -1 for "not found": the absence is in the type
function Find(const Xs: TArray<Integer>; X: Integer): Optional<Integer>;
begin
  for const (I, Y) in Xs.Enumerate do
    if Y = X then
      Exit( Present(I) );
  Exit( Absent );
end;

begin
  const Xs: TArray<Integer> = [5, 8, 13];
  if Find(Xs, 8) is Present(I) then       // narrowing: I is the index, here only
    Writeln('8 at ', I);
  Writeln(Find(Xs, 9).OrDefault(-1));
  const Tens := if Find(Xs, 13) is Present(I) then I * 10 else 0;
  Writeln(Tens);
end.
```

prints

```
8 at 1
-1
20
```

[`features/language/06-optional.delf`](features/language/06-optional.delf)

### Guards, and matching on a pair

`when` after a pattern; a `match` on two values at once.

```pascal
type
  TToken =
    | Num(Value: Integer)
    | Name(Text: string);

function Size(const T: TToken): string;
begin
  Exit( match T of
          | Num(V) when V < 0          : 'negative'     // a guard
          | Num(V) when V < 10         : 'digit'
          | Num(_)                     : 'number'
          | Name(S) when Length(S) > 4 : 'long name'
          | Name(_)                    : 'name'
        end );
end;

// a match on a pair: one arm per combination
function Order(const A, B: TToken): Integer;
begin
  Exit( match (A, B) of
          | (Num(X),  Num(Y))  : X - Y
          | (Num(_),  Name(_)) : -1
          | (Name(_), Num(_))  : 1
          | (Name(S), Name(T)) : Ord(S > T) - Ord(S < T)
        end );
end;

begin
  Writeln(Size(Num(-3)), ', ', Size(Num(7)), ', ', Size(Name('delphi')));
  Writeln(Order(Num(2), Name('a')), ' ', Order(Name('b'), Name('a')));
end.
```

prints

```
negative, digit, long name
-1 1
```

[`features/language/07-patterns.delf`](features/language/07-patterns.delf)

### Matching strings and classes

A string `match`; a class `match`, the object bound to its narrowed type, no cast.

```pascal
uses
  System.Classes;

function IsKeyword(const S: string): Boolean;
begin
  Exit( match S of
          | 'begin', 'end', 'if', 'then' : True
          | _                            : False
        end );
end;

// a class: the narrowed object bound to a name, no cast
function Describe(const O: TObject): string;
begin
  Exit( match O is
          | TStrings(L) when L.Count = 0 : 'no lines'
          | TStrings(L)                  : 'lines from ' + L[0]
          | _                            : 'not text'
        end );
end;

begin
  Writeln(IsKeyword('then'), ' ', IsKeyword('delf'));
  var L := TStringList.Create;
  L.Add('alpha');
  Writeln(Describe(L), ' / ', Describe(TObject.Create));
  L.Free;
end.
```

prints

```
TRUE FALSE
lines from alpha / not text
```

[`features/language/08-match-strings-classes.delf`](features/language/08-match-strings-classes.delf)

### Ranges, and every value of a type

`[1..1000]` after `for … in` is a range, not a set (sets stop at 255); `[TLight]` is every value of an ordinal type.

```pascal
type
  TLight = (Red, Amber, Green);

begin
  var Sum := 0;
  for var I in [1..1000] do               // a range, not a set of 0..255
    Inc(Sum, I);
  Writeln(Sum);
  for var L in [TLight] do                // every value of the type
    Write(L.Name, ' ');
  Writeln;
end.
```

prints

```
500500
Red Amber Green
```

[`features/language/09-ranges.delf`](features/language/09-ranges.delf)

### `Enumerate` and `Zip`

The index with the value; two arrays side by side.

```pascal
begin
  const Names: TArray<string> = ['ann', 'bob'];
  const Ages: TArray<Integer> = [31, 27];
  for const (I, N) in Names.Enumerate do
    Writeln(I, ': ', N);
  for const (N, A) in Zip(Names, Ages) do
    Writeln(N, ' is ', A);
end.
```

prints

```
0: ann
1: bob
ann is 31
bob is 27
```

[`features/language/10-enumerate-zip.delf`](features/language/10-enumerate-zip.delf)

### Any free routine as a method

`N.Twice` is `Twice(N)`, so calls chain left to right, on enums too.

```pascal
type
  TLight = (Red, Amber, Green);

function Twice(const X: Integer): Integer;
begin
  Exit( 2 * X );
end;

function After(L: TLight): TLight;
begin
  Exit( TLight((Ord(L) + 1) mod 3) );     // range-checked: 3 would raise
end;

begin
  var N := 5;
  Writeln(N.Twice.Twice);                 // Twice(Twice(N)): any free routine, as a method
  Writeln(Red.After.After.Name);
end.
```

prints

```
20
Green
```

[`features/language/11-ufcs.delf`](features/language/11-ufcs.delf)

### Partial application and sections

`_` is a hole: `Add(5, _)` is a function of one argument, `_ > 0` a test, `.ToString` each value's own.

```pascal
function Add(const X, Y: Integer): Integer;
begin
  Exit( X + Y );
end;

begin
  const Ns: TArray<Integer> = [1, -4, 8, 7, 0];
  const AddFive := Add(5, _);             // partial application
  Writeln(AddFive(3));
  Writeln(Ns.Filter(_ > 0).Map(2 * _).Sum);           // sections
  Writeln(Ns.Pairwise(_ - _).Map(.ToString).Join(' '));  // .ToString: each value's own
end.
```

prints

```
8
32
5 -12 1 7
```

[`features/language/12-holes.delf`](features/language/12-holes.delf)

### Lazy sequences

Read left to right; nothing runs until the end asks for it, so an endless source is fine when something stops it.

```pascal
function IsPrime(const N: Integer): Boolean;
begin
  if N < 2 then Exit( False );
  var D := 2;
  while D * D <= N do
  begin
    if N mod D = 0 then Exit( False );
    Inc(D);
  end;
  Exit( True );
end;

begin
  // From(2) is endless: nothing runs until the end asks, and Take(10) stops it
  Writeln(From(2).Filter(IsPrime).Take(10).Map(.ToString).Join(' '));
  Writeln(Iterate(1, λx -> x * 2).TakeWhile(λx -> x < 100).Map(.ToString).Join(','));
  Writeln(Range(1, 100).Sum);
end.
```

prints

```
2 3 5 7 11 13 17 19 23 29
1,2,4,8,16,32,64
5050
```

[`features/language/13-lazy-sequences.delf`](features/language/13-lazy-sequences.delf)

### The array library

`Pairwise`, `Rotate` (a view), `Iota`, `Sort`, `RevSort`, and a span: part of an array without a copy.

```pascal
begin
  const Temps: TArray<Integer> = [12, 15, 14, 19];
  Writeln(Temps.Pairwise(λ(a, b) -> b - a).Map(.ToString).Join(' '));  // neighbours
  for const C in 'delphi'.ToCharArray.Rotate(3) do      // a view from 3 on, no copy
    Write(C);
  Writeln;
  Writeln(Iota(5).Map(.ToString).Join(' '));
  Writeln(Temps.Sort.Map(.ToString).Join(' '), ' / ', Temps.RevSort.Map(.ToString).Join(' '));
  Writeln(Temps.Take(2).Sum);                           // a span: part of the array, not a copy
end.
```

prints

```
3 -1 5
phidel
0 1 2 3 4
12 14 15 19 / 19 15 14 12
27
```

[`features/language/14-library.delf`](features/language/14-library.delf)

### `<T: enum>`

A routine over any enumeration, written once, copied per enum used (no RTTI). A number made an enum is range-checked.

```pascal
type
  TLight = (Red, Amber, Green);

// any enumeration: a copy per enum used, no RTTI
procedure ShowAll<T: enum>;
begin
  for var V := Low(T) to High(T) do
    Write(V.Name, ' ');
  Writeln;
end;

begin
  ShowAll<TLight>;
  ShowAll<Boolean>;
  var N := 7;
  try
    Writeln(TLight(N).Name);              // a number made an enum is range-checked
  except
    on E: ERangeError do
      Writeln(E.Message);
  end;
end.
```

prints

```
Red Amber Green 
False True 
7 is out of range for TLight
```

[`features/language/15-enum-generics.delf`](features/language/15-enum-generics.delf)

### Writing values: `{}`

Each `{}` is the next value, shown by its type. `Writelns(N)` writes N line ends.

```pascal
type
  TLight = (Red, Amber, Green);

begin
  // each {} the next value, shown by its type: an enum by name, a tuple by its parts
  Writeln( ('{} is {}. {} or not {}', Amber, True, (2, 'b'), 3.5) );
  Writelns(2);                            // two line ends
  Writeln('done');
end.
```

prints

```
Amber is True. (2, b) or not 3.5


done
```

[`features/language/16-show-and-format.delf`](features/language/16-show-and-format.delf)

### Shortcut properties

`property Name: string;` declares its field and reads and writes it.

```pascal
type
  TPerson = class
  public
    property Name: string;                // gains its field FName, read and write
    property Born: Integer;
  end;

begin
  var P := TPerson.Create;
  P.Name := 'Niklaus';
  P.Born := 1934;
  Writeln(P.Name, ', ', P.Born);
  P.Free;
end.
```

prints

```
Niklaus, 1934
```

[`features/language/17-shortcut-properties.delf`](features/language/17-shortcut-properties.delf)

### `Timed`

A function's result and how long it took, as a tuple.

```pascal
function SumTo(const N: Integer): Int64;
begin
  Result := 0;
  for var I := 1 to N do
    Inc(Result, I);
end;

begin
  const (Total, Ms) := Timed(λ -> SumTo(1000000));   // the result, and how long it took
  Writeln(Total, ' in under a second: ', Ms < 1000);
end.
```

prints

```
500000500000 in under a second: TRUE
```

[`features/language/19-timed.delf`](features/language/19-timed.delf)

## What delfc refuses, and how it says so

Each program below has one mistake in it, and doesn't build: delfc stops it, and says this. The numbers are the line and column in the whole file.

### Every case of a sum

A `match` that forgets a case doesn't build. Delphi's `case` would fall through.

```pascal
type
  TPayment =
    | Cash(Amount: Integer)
    | Card(Number: string; Amount: Integer)
    | Cheque(Amount: Integer);

function Total(const P: TPayment): Integer;
begin
  Exit( match P of
          | Card(_, A) : A
          | Cash(A)    : A
        end );                            // Cheque forgotten
end;

begin
  Writeln(Total(Cash(5)));
end.
```

delfc says

```
12:9: error: this match doesn't cover Cheque (SPEC Â§4.4)
```

[`features/safety/01-every-case.delf`](features/safety/01-every-case.delf)

### Every value of an enum

The same for an enumeration: every value has an answer.

```pascal
type
  TDir = (North, East, South, West);

function Turn(const D: TDir): TDir;
begin
  Exit( match D of
          | North : East
          | East  : South
          | South : West
        end );                            // West has no answer
end;

begin
  Writeln(Ord(Turn(North)));
end.
```

delfc says

```
9:9: error: this match doesn't cover West (SPEC Â§4.4)
```

[`features/safety/02-every-value.delf`](features/safety/02-every-value.delf)

### `Absent` too

An `Optional` has a case with no value, and it needs an answer.

```pascal
function Describe(const N: Optional<Integer>): string;
begin
  Exit( match N of
          | Present(0) : 'zero'
          | Present(_) : 'a number'
        end );                            // and when there's no number?
end;

begin
  Writeln(Describe(Present(3)));
end.
```

delfc says

```
6:9: error: this match doesn't cover Absent (SPEC Â§4.4)
```

[`features/safety/03-absent.delf`](features/safety/03-absent.delf)

### A guard covers nothing

A `when` can be false, so its arm doesn't count towards covering the case.

```pascal
type
  TPayment =
    | Cash(Amount: Integer)
    | Cheque(Amount: Integer);

function Fee(const P: TPayment): Integer;
begin
  Exit( match P of
          | Cash(_)                    : 0
          | Cheque(A) when A > 100     : 2
        end );                            // a guard can be false: a small cheque?
end;

begin
  Writeln(Fee(Cash(5)));
end.
```

delfc says

```
11:9: error: this match doesn't cover Cheque (SPEC Â§4.4; an arm with a guard covers nothing, as its guard can be false)
```

[`features/safety/04-guard.delf`](features/safety/04-guard.delf)

### Open types need `_`

Nobody lists every Integer: say what happens to the rest.

```pascal
function Say(const N: Integer): string;
begin
  Exit( match N of
          | 0 : 'none'
          | 1 : 'one'
        end );                            // Integer has more values than anyone lists
end;

begin
  Writeln(Say(1));
end.
```

delfc says

```
6:9: error: a match on Integer needs a `| _ :` arm: Integer is an open type (SPEC Â§4.4)
```

[`features/safety/05-open-type.delf`](features/safety/05-open-type.delf)

### No arm that can't be reached

Class order counts: a parent class tested first takes every child.

```pascal
uses
  System.Classes;

function Kind(const O: TObject): string;
begin
  Exit( match O is
          | TStrings(_)    : 'strings'
          | TStringList(_) : 'a list'     // every TStringList is a TStrings
          | _              : 'other'
        end );
end;

begin
  Writeln(Kind(TObject.Create));
end.
```

delfc says

```
11:11: error: TStringList can't be reached: TStrings is an ancestor class. Test TStringList first
```

[`features/safety/06-unreachable.delf`](features/safety/06-unreachable.delf)

### No dead `_`

A default that can never run is a sign the cases changed.

```pascal
type
  TDir = (North, East, South, West);

function Name(const D: TDir): string;
begin
  Exit( match D of
          | North, South : 'vertical'
          | East, West   : 'horizontal'
          | _            : '?'            // nothing is left for it
        end );
end;

begin
  Writeln(Name(North));
end.
```

delfc says

```
12:11: error: `_` can't match anything: every value of TDir is covered (SPEC Â§11, anti-pattern 10)
```

[`features/safety/07-dead-default.delf`](features/safety/07-dead-default.delf)

### A table by enum: one entry per value

Said by delfc, in every build configuration, before dcc's E2072.

```pascal
type
  TDir = (North, East, South, West);

const
  DirName: array[TDir] of string = ('N', 'E', 'S', 'W', 'X');   // one too many

begin
  Writeln(DirName[North]);
end.
```

delfc says

```
8:3: error: DirName is declared with 4 elements (TDir) and its initializer has 5: dcc32 stops there with E2072
```

[`features/safety/08-table-length.delf`](features/safety/08-table-length.delf)

### An endless sequence with nothing to stop it

Said before it runs, not found by a hang.

```pascal
begin
  Writeln(From(1).Filter(_ > 10).Sum);    // every number from 1 on: nothing stops it
end.
```

delfc says

```
5:11: error: From(1) never ends, and nothing before Sum stops it, so this never finishes: take part of it first (.Take(N), .TakeWhile(P), or .First for one)
```

[`features/safety/09-endless.delf`](features/safety/09-endless.delf)

### `const` means const

Delphi lets a const array's element change, and an inline constant reach a `var` parameter. Delf doesn't.

```pascal
procedure Bump(var X: Integer);
begin
  Inc(X);
end;

begin
  Limit ← 10;
  Limit := 11;                            // a constant assigned
  const Ns: TArray<Integer> = [1, 2, 3];
  Ns[0] := 5;                             // an element of a constant array written
  Bump(Limit);                            // a constant passed to var
end.
```

delfc says

```
11:3: error: Limit is const: it can't be assigned (declare it with var if it changes)
13:3: error: Ns is const: in Delf its elements can't be written either (Delphi lets an element of a const dynamic array change, and the caller sees it: experiment 57); declare it with var if they change
14:8: error: Limit is const, so it can't be passed to var parameter X of Bump, which may change it (Delphi lets an inline constant through: experiment 63); declare it with var if it changes
```

[`features/safety/10-const-means-const.delf`](features/safety/10-const-means-const.delf)

### Declared nowhere

Said where the name is first given a value, and where delfc looked.

```pascal
begin
  Scores := [3, 5, 8];                    // said here, where it's given, not only later
  Writeln(Length(Scores));
end.
```

delfc says

```
5:3: error: Scores is declared nowhere delfc can see: not in this file, nor in the units it uses, nor in the library delfc adds
```

[`features/safety/11-declared-nowhere.delf`](features/safety/11-declared-nowhere.delf)

### A `<T: enum>` given something else

Integer isn't an enumeration; an enum with written values isn't a standard one.

```pascal
type
  TFromOne = (A = 1, B, C);               // values from 1

procedure ShowAll<T: enum>;
begin
  for var V := Low(T) to High(T) do
    Write(V.Name, ' ');
end;

begin
  ShowAll<Integer>;
  ShowAll<TFromOne>;
end.
```

delfc says

```
14:3: error: Integer can't be ShowAll's T: T is constrained to enum, and Integer is not an enumeration
15:3: error: TFromOne can't be ShowAll's T: T is constrained to standard enumeration, and TFromOne's values are otherwise
```

[`features/safety/12-enum-constraint.delf`](features/safety/12-enum-constraint.delf)

### `and` before `=`

A slip that compiles in Delphi and means something else: a warning.

```pascal
begin
  var Ready := True;
  var Done := True;
  if Ready and Done = False then          // compiles, and means (Ready and Done) = False
    Writeln('ready, not done');
end.
```

delfc says

```
7:6: warning: Delphi reads Ready and Done = False as (Ready and Done) = False: and/or/xor bind tighter than a comparison; if the comparison was meant first, write Ready and (Done = False)
```

[`features/safety/13-precedence.delf`](features/safety/13-precedence.delf)

### A heading in another language's style

Said in Delphi's terms, with the line it should be.

```pascal
function Twice(X: Integer) -> Integer;    // a heading in another language's style
begin
  Exit( 2 * X );
end;

begin
  Writeln(Twice(4));
end.
```

delfc says

```
4:28: error: a routine's result type follows a colon, as in Delphi: function Twice(X: Integer): Integer; `->` is for a function type, (Integer -> Boolean), written where a type goes
```

[`features/safety/14-newcomer.delf`](features/safety/14-newcomer.delf)

### A case's field read outside a `match`

Only a `match` knows which case a value is.

```pascal
type
  TPayment =
    | Cash(Notes: Integer)
    | Cheque(Value: Integer; Number: string);

begin
  var P: TPayment := Cash(5);
  Writeln(P.Number);                      // a Cash has no cheque number
end.
```

delfc says

```
11:11: error: P.Number reads a payload outside a match; match on P instead (SPEC Â§9.0)
```

[`features/safety/15-payload.delf`](features/safety/15-payload.delf)

## What delfc writes

### Every branch of a conditional

Each `{$IFDEF}` branch is translated, not only the one this build takes.

```pascal
begin
  {$IFDEF DEBUG}
  Steps ← [1, 2, 3];
  Writeln('debug: ', Length(Steps));
  {$ELSE}
  (Lo, Hi) ← (1, 3);
  Writeln(Lo + Hi);
  {$ENDIF}
end.
```

delfc writes

```pascal
begin
  {$IFDEF DEBUG}
  const Steps = [1, 2, 3];
  Writeln('debug: ', Length(Steps));
  {$ELSE}
  const Lo = 1; const Hi = 3;
  Writeln(Lo + Hi);
  {$ENDIF}
end.
```

which prints

```
4
```

[`features/output/01-every-branch.delf`](features/output/01-every-branch.delf)

### Messages and the debugger on the `.delf`

`{ delf: debuglines }`: dcc's `{$LINE}` in the output, so a failed `Assert`, dcc's errors and the debugger name the `.delf` and its line.

```pascal
{ delf: debuglines }
{$APPTYPE CONSOLE}
program DebugLines;

uses
  System.SysUtils;

begin
  Total ← 17;
  Assert(Total = 18, 'the total');        // the message names this file and line
  Writeln(Total);
end.
```

delfc writes

```pascal
{$LINE 1 '02-debuglines.delf'}
{ delf: debuglines }
{$APPTYPE CONSOLE}
program DebugLines;
   {$LINE 3}

   {$LINE 5}
uses
  System.SysUtils;
   {$LINE 6}

   {$LINE 8}
begin
  const Total = 17;
  Assert(Total = 18, 'the total');        // the message names this file and line
  Writeln(Total);
end.
```

which prints

```
Exception EAssertionFailed in module 02-debuglines.exe at 000000000002BB93.
the total (02-debuglines.delf, line 10).
```

[`features/output/02-debuglines.delf`](features/output/02-debuglines.delf)

### A record never starts with what was in memory

A record result, or a record local not set first, starts from `Default(T)`.

```pascal
type
  TStats = record
    Count, Total: Integer;
  end;

// a record result starts from nothing, not from whatever was in memory
function Tally(const Xs: TArray<Integer>): TStats;
begin
  for var X in Xs do
  begin
    Inc(Result.Count);
    Inc(Result.Total, X);
  end;
end;

begin
  Writeln(Tally([4, 5]).Total);
end.
```

delfc writes

```pascal
type
  TStats = record
    Count, Total: Integer;
  end;

// a record result starts from nothing, not from whatever was in memory
function Tally(const Xs: TArray<Integer>): TStats;
begin
  Result := Default(TStats);
  for var X in Xs do
  begin
    Inc(Result.Count);
    Inc(Result.Total, X);
  end;
end;

begin
  Writeln(Tally([4, 5]).Total);
end.
```

which prints

```
9
```

[`features/output/03-record-defaults.delf`](features/output/03-record-defaults.delf)

### Plain Delphi stays as it is

Delphi in a `.delf` file passes through untouched; the RTL is read, so `Parts` is known to be a `TArray<string>`.

```pascal
uses
  System.SysUtils, System.Classes;

// plain Delphi is Delf: it passes through as written
procedure Fill(const L: TStrings);
var
  I: Integer;
begin
  for I := 1 to 3 do
    L.Add(IntToStr(I));
end;

begin
  Parts ← 'a,b,c'.Split([',']);           // the RTL read: Parts is a TArray<string>
  Writeln(Length(Parts), ' ', Parts[2]);
end.
```

delfc writes

```pascal
uses
  System.SysUtils, System.Classes;

// plain Delphi is Delf: it passes through as written
procedure Fill(const L: TStrings);
var
  I: Integer;
begin
  for I := 1 to 3 do
    L.Add(IntToStr(I));
end;

begin
  const Parts = 'a,b,c'.Split([',']);           // the RTL read: Parts is a TArray<string>
  Writeln(Length(Parts), ' ', Parts[2]);
end.
```

which prints

```
3 c
```

[`features/output/04-plain-delphi.delf`](features/output/04-plain-delphi.delf)

## Performance: costs delfc takes away

Each shows the lines of delfc's Delphi that make the difference, and what was measured (Delphi 13, Win64, on the author's machine; the experiments are in [PERFORMANCE.md](PERFORMANCE.md)).

### A routine passed by name: made a reference once

In Delphi, passing `Twice` where a `reference to function` is wanted wraps it in a new reference each time the routine holding that line runs: an object made and freed per call. delfc makes the reference once, at start-up. The same line is written twice below: once as Delf, once in a `{$mode delphi on}` region, where delfc leaves it as plain Delphi, so the two run side by side.

```pascal
function Twice(const X: Integer): Integer;
begin
  Exit( X * 2 );
end;

function Apply(const F: (Integer -> Integer); const X: Integer): Integer;
begin
  Exit( F(X) );
end;

// Delf: Twice made a reference once, when the program starts
function StepDelf(const I: Integer): Integer;
begin
  Exit( Apply(Twice, I) );
end;

// the same line as plain Delphi: Twice wrapped in a new reference each time this runs
function StepDelphi(const I: Integer): Integer;
begin
  {$mode delphi on}
  Exit( Apply(Twice, I) );
  {$mode delphi off}
end;

function Run(const Step: (Integer -> Integer); const N: Integer): Int64;
begin
  Result := 0;
  for var I := 1 to N do
    Inc(Result, Step(I));
end;

begin
  const N = 10000000;
  const (A, MsDelf) := Timed(λ -> Run(StepDelf, N));
  const (B, MsDelphi) := Timed(λ -> Run(StepDelphi, N));
  Writeln('same answer: ', A = B);
  Writeln('Delf ', MsDelf, ' ms, plain Delphi ', MsDelphi, ' ms');
end.
```

delfc writes (the lines that matter)

```pascal
function Apply(const F: TConstFunc<Integer, Integer>; const X: Integer): Integer;
  Exit( Apply(__dpp_Ref15_Twice, I) );
  Exit( Apply(Twice, I) );
  __dpp_Ref15_Twice := Twice;
```

which prints

```
same answer: TRUE
Delf 37 ms, plain Delphi 525 ms
```

**Measured:** This program, ten million calls (three runs, Win64): Delf **37–46 ms**, plain Delphi **503–549 ms**, about 12×. The wrapper is made once per call of the routine, not per pass of a loop inside it: a loop of ten million inside one routine showed no difference (25 against 26 ms). In real code, the natural sort's comparison: **46 → 27 ms**, level with Windows' own `StrCmpLogicalW` (27).

[`features/performance/01-made-once.delf`](features/performance/01-made-once.delf)

### An enum's name without RTTI

The names are written into the enum's record; `.Name` is an inline array read.

```pascal
type
  TLight = (Red, Amber, Green);

begin
  var L := Amber;
  Writeln(L.Name);                        // an array read, inline: no RTTI
end.
```

delfc writes (the lines that matter)

```pascal
    const Names: array[0..2] of string = ('Red', 'Amber', 'Green');
  Result := Names[System.Ord(FValue)];
  Writeln(TLightEnum(L).Name);                        // an array read, inline: no RTTI
```

which prints `Amber`.

**Measured:** Ten million names: Spring4D's `TEnum.GetName` **158–175 ms**, Delf's **8–10**.

[`features/performance/02-enum-names.delf`](features/performance/02-enum-names.delf)

### A plain copy per type, not a generic through an interface

A `<T: enum>` routine becomes one ordinary routine per enum used: no `IComparer<T>`, no RTTI, nothing to look up at run time.

```pascal
type
  TLight = (Red, Amber, Green);

// written once; delfc writes a plain copy for each enum it's used with
function Count<T: enum>: Integer;
begin
  Result := 0;
  for var V := Low(T) to High(T) do
    Inc(Result);
end;

begin
  Writeln(Count<TLight>, ' ', Count<Boolean>);
end.
```

delfc writes (the lines that matter)

```pascal
    class function Count_TLight: Integer; static;
    class function Count_Boolean: Integer; static;
class function __dpp_Free.Count_TLight: Integer;
  for var V := Low(TLight) to High(TLight) do
class function __dpp_Free.Count_Boolean: Integer;
  for var V := Low(Boolean) to High(Boolean) do
  Writeln(__dpp_Free.Count_TLight, ' ', __dpp_Free.Count_Boolean);
```

which prints `3 2`.

**Measured:** The same idea for sorting: through `IComparer<T>` **1,238 ms**, a copy per type **736**; `next_permutation` 4,065 → 1,873. A copy per type is within **4%** of mORMot2's hand-written sort.

[`features/performance/03-copy-per-type.delf`](features/performance/03-copy-per-type.delf)

### Part of an array, not a copy

`Take`, `Rotate` and friends give a span: the array and a range of it, sharing the elements.

```pascal
begin
  const Xs: TArray<Integer> = [5, 1, 4, 2, 3];
  const Front := Xs.Take(3);              // a view of the first three: nothing copied
  Writeln(Front.Sum, ' of ', Front.Count);
end.
```

delfc writes (the lines that matter)

```pascal
  const Front = TArrays.Take<Integer>(Xs, 3);              // a view of the first three: nothing copied
```

which prints `10 of 3`.

**Measured:** Nothing is copied, whatever the length.

[`features/performance/04-spans.delf`](features/performance/04-spans.delf)

### Lazy sequences, pushed

Each value goes through every step before the next one starts, so there is no array between the steps.

```pascal
begin
  // ten million values pushed through, one at a time: no array between the steps
  Writeln(Range(1, 10000000).Filter(λx -> x mod 3 = 0).Count);
end.
```

delfc writes (the lines that matter)

```pascal
  Writeln(TSeqs.Count<Integer>(TSeqs.Filter<Integer>(TSeqs.Range(1, 10000000), function(x: Integer): Boolean begin Result := x mod 3 = 0; end)));
```

which prints `3333333`.

**Measured:** Ten million values: **53 ms**, against **90** for Spring4D's `IEnumerable<T>` (a hand-written loop: 20).

[`features/performance/05-sequences.delf`](features/performance/05-sequences.delf)

## In the editor: colour in two layers

A `.delf` file is coloured twice: at once by its **syntax**, then by its **meaning**. The first
needs only the text; the second needs delfc to have read the file and the units it uses.

| | Tree-sitter: the syntax | delfc: the meaning |
|---|---|---|
| **Knows** | the shape of the code: this is a keyword, a string, a type's name where a type goes | what each name is: a function or a method, a constant, a declaration, which unit it came from |
| **When** | every keystroke, the whole file: about half a millisecond for a 3–4 KB file | after typing pauses for 0.3 s; the first answer about 1.2 s after the file opens |
| **How** | Delf's tree-sitter grammar, and a query file that names a colour for each kind of node (`highlights.scm`) | delfc's language server, the same delfc that builds the file |
| **Colours** | keywords (by kind: block, conditional, section, …), types, strings, numbers, comments, operators, properties, parameters, a constant where it's declared, unit names | functions and methods told apart, every use of a constant (not only its declaration), declarations |
| **Also** | | errors as you type, hovers with the inferred type, the generated code as ghost text, Find Declaration, Go to Type Definition |

In one line:

```pascal
Passed ← Scores.Filter(IsPass);
```

tree-sitter sees an arrow binding a name to a call on a member, and colours `←`, the brackets and
the punctuation; it can't tell what `Filter` and `IsPass` are. delfc knows `Filter` is the library's
function (called by UFCS on `Scores`), `IsPass` a function of this file passed as a value, and
`Passed` a constant, so every later use of `Passed` is coloured as one; hovering over it shows
the type delfc inferred.

So the file is never uncoloured while delfc thinks: the syntax is there at once, and the meaning
catches up.
