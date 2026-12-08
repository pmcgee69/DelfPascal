# Delf: still to do

What's planned, what's started, and what's only being thought about. **Started** means part of it
works today; **open** means planned, not begun; **under consideration** means not decided. What
already works is in [FEATURES.md](FEATURES.md).

## The language

| | Status |
|---|---|
| **Compile-time functions.** Work done once while building, not each time the program runs. The first case works: `DelfTabulate`, a function of enums written out as a table ([FEATURES.md](FEATURES.md)). Next: in units, more parameter and result types (`Char`, floats, records), the table remade when a unit it uses changes. | started |
| **Generic operators: traits.** `Sum<T>`, `Max<T>` over any type that has `+` or `<`, checked where it's written, a copy per type in the output. | open |
| **Error handling,** a chapter of its own: what replaces exceptions where a failure is expected, and how it meets Delphi's. | open |
| **`Safe<T>`: an object's lifecycle as states.** Not yet created, alive, freed: checked at run time, and where it can be, while building. The experiments are done; the design isn't. | started |
| **Lifetime diagnostics.** A gold standard for nil, freed and dangling objects and for interfaces, from real fixes in real code. | started |
| **`Reference<T>`**, a collected reference, and **declared weak references** in place of `FreeNotification` by hand. | open |
| **`[Derive]`**: `ToString`, equality and the like written for a type from one attribute. Works in the preprocessor (`[Derive(ToString)]`); next, in Delf. | started |
| **An enum with its strings,** `[Derive: 'r,o,y,…']`: each value's text, and the value back from a text as an `Optional`. | under consideration |
| **Compound assignment,** `+=`, `-=`, `*=`, as Free Pascal has them. | under consideration |
| **Sections of more than one operator,** `_ mod 3 = 0`: today a section is one operator, `_ > 0`. | under consideration |
| **Formatting a whole array,** `{[]}` and `{[]:5:20}` (the first 5, cut at 20 characters) beside `{}`. | open |
| **Lambdas that take a tuple apart,** `λ((A, B)) -> A + B`. | open |
| **An enum's names and its range check written with the enum** in every unit (today: in programs; a unit uses a companion unit). | started |
| **A program as a unit and a two-line program,** so its routines can be tested from a test project. | open |

## The tools

| | Status |
|---|---|
| **The Delphi IDE.** `.delf` files coloured by tree-sitter, delfc's errors as you type, hovers, the generated code as ghost text, Find Declaration and Go to Type Definition. Next: Find References, Go to Implementation. | started |
| **Documentation in the code, shown on hover,** as Spring4D writes it. Works in the preprocessor (footnotes after `end.` as Help Insight). | started |
| **Parked code checked like Rust's doctests**: examples in comments compiled with the rest. | open |
| **Debugging, then time-travel debugging.** The debugger already steps through the `.delf` (`{$LINE}`); recording a run and stepping back is the far end. | started |
| **User reports**: a way for people meeting a delfc bug to send the file that shows it. | open |

## Real code

| | Status |
|---|---|
| **Dev-C++, upgraded unit by unit** into Delf: the best test of whether Delf helps real code. Under way on a fork. | started |
| **Advent of Code 2026 in Delf**, each puzzle growing the library: the [repository](https://github.com/pmcgee69/Advent-of-Code-2026). | started |
| **The Morse flasher on an Arduino Uno**, in Delf. | open |
| **Performance:** an introsort for the library, measured against `TArray.Sort`; several runs and the median in the harness. | open |
