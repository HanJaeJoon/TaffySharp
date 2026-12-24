# TaffySharp round 3 dogfooding findings

Purpose: try the two public API additions made after 0.2.0 before they are released: the `Css` parser (taffy's
`parse` feature) and the float layout API that taffy 0.16.0 and 0.17.0 made public (`FloatInsets`, `FloatMark`, the
`BlockContext` and `FloatContext` overloads with a float id and a height).

Two consumers, written independently from the README, the CHANGELOG and the package's XML docs, against
`TaffySharp 0.3.0-dogfood.1` packed from the uncommitted `main` work tree (base `b5c2faa`) into a local feed:

- `%TEMP%\taffysharp-dogfood-r3\css\Consumer` (`net10.0` and `net48`)
- `%TEMP%\taffysharp-dogfood-r3\float` (`app`, `compilefail`, and `old` against 0.2.0; `net10.0` and `net48`)

Upstream was read (`main` at `6552ae5`, `v0.17.0`), not run: this machine has no Rust toolchain. "As upstream" below
means "the Rust code reads the same".

## Scenarios

- [x] C1. Inline style to `Style` mapper: declarations split by the consumer, every value through `Css`, a flex page
  with a grid and floated block content laid out and checked by hand
- [x] C2. Error handling of `Parse`, `TryParse`, `ParseGridTemplate`, `ParseGridAutoTracks`: null, empty, unsupported types
- [x] C3. Fuzz: 200,000 random and mutated inputs for each of 26 targets, under `ko-KR`, `tr-TR` and `de-DE`, on both runtimes
- [x] C4. Scaling from 1k to 1M characters, deep nesting, huge `repeat()` counts
- [x] C5. `Css.Parse<T>(value.ToString())` round trip
- [x] C6. 247 grammar spot checks decided by reading the Rust parser
- [x] F1. `FloatContext` used directly, every number checked by hand against CSS 2.1 9.5.1, plus a brute-force oracle
- [x] F2. `BlockFormattingContext` and `BlockContext`: sub contexts, content-box insets, marks
- [x] F3. A custom tree whose leaf is an inline formatting context: lines of words wrapped around floats
- [x] F4. Struct ergonomics, overload resolution, naming clashes
- [x] F5. Robustness: NaN, infinite and negative sizes, 100k floats
- [x] F6. Public surface compared with upstream v0.17.0 by reflection

---

# Verdict: both additions can be released. No bug in the parser's grammar or in the float API itself.

Two wrong layouts were found in the block layout around the float API. Both are the same in upstream and in 0.2.0, so
they are documented, not fixed.

---

## Findings and what was done

| # | Finding | Result |
|---|---|---|
| C-1 | `Css.Parse<AvailableSpace>("100vh")` is `Definite(100)`: any unit is accepted and ignored (as upstream), while the docs said lengths need `px` | README and XML docs say so |
| C-2 | `"1e39px"` parses to an infinite length (as upstream); layout then returns NaN for the box and its flex siblings | documented: values are not checked beyond the grammar |
| C-3 | `Dimension.Length(1.5f).ToString()` was `1,5px` under `de-DE`, which `Css` does not parse. Predates `Css` | fixed: `CompactLength.ToString` is culture invariant |
| C-4 | Tokenizer: CRLF after a hex escape counted as two characters (`"\\61\r\nuto"`), a NUL was not a name character (`"a\0b"`), an escaped NUL stayed a NUL | fixed: the input is preprocessed as in CSS Syntax 3.3 (CR, FF, CRLF to LF, NUL to U+FFFD) |
| C-5 | `TryParse<T>` did not say what `value` is on failure (the type's default: `0px`, `Display.Block`) | XML docs say so |
| C-6 | Common CSS keywords are not values (`text-align: left`, `overflow: auto`, `max-width: none`), as upstream, and nothing warned | README and XML docs list the likeliest |
| C-7 | Negative lengths parse everywhere but in track sizes (as upstream) | documented |
| C-8 | `CssParseException.Message` echoed the whole input (1,000,035 characters for a 1M input) | fixed: the input is cut after 64 characters |
| F-3 | Nothing said how a custom tree gets a `BlockContext`, when it is `null`, or that positions are relative to the border box | remarks on `BlockContext`, README "Floats in a custom tree" |
| F-4 | No docs on `after`, on a slot's negative width, on `SetWidth` changing the whole formatting context, on `FloatedContentHeightContribution` being `-Infinity` without floats, on `PlacedFloatedBox` fields | XML docs added (upstream's where it has them) |
| F-6 | `FloatDirection.Opposite()` and the `FloatInsets[FloatDirection]` indexer were internal, `FloatContext` could not be copied; all three are public upstream | public; `FloatContext.Clone()` added |
| F-7 | `FloatsPlacedSince` was a lazy iterator: floats placed after the call, or inside the `foreach`, showed up in it | fixed: it returns a snapshot |
| F-8 | `FloatMark` had no `==` (upstream derives `PartialEq`) | `IEquatable<FloatMark>`, `==`, `!=` |
| F-15 | The CHANGELOG read as if `SubContext` and `ApplyContentBoxInset` were on `FloatContext` too | reworded |

## Not fixed

### Wrong layout, as upstream

1. **The layout cache ignores the block context.** Round 2 saw a cached wrapper that contains floats (P1-1). This
   round found the other direction: the cached box is the one beside the float.

   ``` c#
   // root(block, 300 wide) > float(left, 50x45), wrapper(block) > flowRoot(height 10)
   tree.ComputeLayout(root, space);          // flowRoot: x 50, width 250
   tree.SetStyle(floated, /* width 100 */);
   tree.ComputeLayout(root, space);          // flowRoot: still x 50, width 250; expected x 100, width 200
   ```

   `SetStyle` marks the float and its ancestors dirty, not the wrapper beside it, and the wrapper's cache key
   (known dimensions, available space) did not change. Marking the wrappers that contain floats, round 2's
   workaround, does not help here. `tree.MarkDirty(flowRoot)` does
   (`FloatApiTests.box_beside_a_changed_float_needs_mark_dirty`), and the README now says so. A custom tree that
   wraps `Compute.ComputeBlockLayout` in `Compute.ComputeCachedLayout` the way `TaffyTree` does has the same problem.
   Not caching children that received a block context fixed it in the consumer's tree; it is not done in the library
   because upstream `main` still caches them.
2. **A nested first child's top margin is added to, not collapsed with, the previous sibling's bottom margin when the
   child's context is positioned.**

   ``` text
   root(300 wide) > float(left, 100x45), a(height 10, margin-bottom 30), div > p(margin-top 20) > flowRoot(height 3)
   ```

   The flow root ends at y 40, beside the float, and should be at x 100, width 200. It is at x 0, width 300: the sub
   context is given the estimate 10 + 30 + 20 = 60, below the float, instead of the collapsed 40. Upstream has the
   same estimate (`block.rs`, `v0.17.0` lines 1657-1661), and 0.2.0 gives the same result. In the custom-tree
   scenario, random documents with nesting and margins had line boxes overlapping floats in 238 of 2,000 documents;
   without nesting or without margins there were none.

### Friction

3. `ctx.SubContext(0, new(0f, 0f))` and `ctx.ApplyContentBoxInset(default)` do not compile (CS0121): the `float[]`
   and `FloatInsets` overloads have the same arity. `new FloatInsets(0f, 0f)` and `new[] { 0f, 0f }` compile.
   Removing the 0.1.0 overloads would fix it and is a breaking change.
4. The `float[]` overloads throw `NullReferenceException` for `null` and `IndexOutOfRangeException` for a short
   array, and ignore a third element. A `FloatDirection` outside the enum throws after `HasFloats()` became true.
5. `LeftFloats()` and `RightFloats()` return the live list: a cast to `List<PlacedFloatedBox>` can change it.
6. A float id is a `ulong`: a `NodeId` needs `(ulong)nodeId`, an `int` variable a cast too.
7. `FloatInsets`, `FloatMark`, `ContentSlot`, `BfcSlot` and `PlacedFloatedBox` print their type name.
8. `FloatInsets` equality treats NaN as equal to NaN (the .NET convention; Rust's derived `PartialEq` does not).
9. Slot searches are linear in the number of float segments, as upstream, so one search per float is quadratic:
   place and search took 83 ms for 10,000 floats and 2.9 s for 100,000 (`net10.0`; 100 ms and 5.4 s on `net48`).
10. `CssParseException` has no property for the text, the type or the position, and no hint for the commonest
    mistake (`margin: 0` needs `0px`).
11. The mapper had to write what `Css` does not parse, as upstream: shorthands (`margin`, `gap`, `grid-column: a / b`
    and its omitted-end rule), `align-self: auto` to `null`, `none` for templates and maximum sizes,
    `grid-template-areas`. `Rect`'s constructor order is left, right, top, bottom, and `gap` is row then column in
    CSS but `Size(width, height)` here.
12. No `ToString` is CSS output: 64 of 90 values round-trip through `Css.Parse<T>(value.ToString())`. The others
    print debug names (`FlexStart`, `Line(2)`, `Definite(5)`), and percentages print as `value * 100`
    (`0.70000005%`).

## What was verified as working

- **Mapper (C1).** 12 of 12 boxes match hand-computed CSS within 0.01 on both runtimes: the grid at `55,30 380x88`,
  the `2 / span 2` item at x `129.33` width `250.67`, a flow root between floats at `100,20 120x20`, an absolute box at
  `590,540 200x50`. The README sample compiles as written (grid `300x40`, item at x `100` width `200`).
- **Errors (C2).** `null` throws `ArgumentNullException` from `Parse...` and returns `false` from `TryParse...`.
  Empty, blank and comment-only text throws `CssParseException`. Unsupported types (`int`, `string`, `Style`,
  `Dimension?`, `Line<GridPlacement>`, `List<>`) throw `NotSupportedException` naming the type. `out` values are
  always reset.
- **Fuzz (C3).** 5.2M inputs per run, six runs: no exception outside the documented ones, no NaN, no forbidden
  negative, no `Parse`/`TryParse` disagreement. 1,076,724 inputs were accepted, the same ones in every run. Output is
  byte-identical across the three cultures; between runtimes only the sign of `-0px` differs (`net48` drops it).
  Slowest single call 1.84 ms (`net10.0`), 4.74 ms (`net48`).
- **Scaling (C4).** Roughly linear: worst 100k-character input 7.8 ms (`net10.0`) and 31 ms (`net48`), worst
  1M-character input 108 ms and 988 ms. 1M of `(` and 100k nested `repeat(` fail at once, without a stack overflow.
  `repeat(100000, 1px)` and two `repeat(65535, 1fr)` lay out in under 0.7 s.
- **Grammar (C6).** 247 inputs; only the three tokenizer cases of C-4 differed from what the Rust code does.
- **`FloatContext` (F1).** 32 of 32 hand checks; 42,000 random placements and 42,000 content slots against the
  oracle, 0 mismatches. A line of height 21 beside floats `50x20` and `120x30` gets x `120` width `180`, heights 10
  and 20 get x `50` width `250`. The old overloads agree with the new ones at id 0 and height 0.
- **Contexts (F2).** Sub and nested contexts, `ApplyContentBoxInset`, and marks read from the same, the parent and a
  sibling context give positions relative to the block that is asked.
- **Custom tree (F3).** Root 200 wide with padding 10, floats `50x25` left and `60x15` right, nine `40x10` words:
  lines at `(50,0,120)`, `(50,10,40)`, `(50,20,40)`, `(0,30,160)`, as calculated by hand.
- **Robustness (F5).** 80,000 contexts of 12 floats with zero, negative, infinite and NaN values: no exception, no
  hang, no overlap for finite non-negative input. Ids `0` and `ulong.MaxValue` work.
- **Surface (F6).** Every new overload has upstream's parameter order. After this round nothing that is public in
  upstream's float API is internal here; the 8 overloads of 0.1.0 exist only here. No public member of 0.2.0 was
  removed, and code written against the old overloads compiles against both versions.
- **After the fixes.** Build with 0 warnings (package validation against 0.2.0 included); 7,312 tests pass on
  `net10.0`, `net8.0` and `net48`.

## Not covered

- Upstream was not run. The `cssparser` crate's source was not on this machine: the tokenizer was judged against CSS
  Syntax Level 3.
- The consumers were not re-run against a package built after the fixes; the fixes are covered by unit tests
  (`CssParseTests`, `FloatApiTests`).
- The `net8.0` and `netstandard2.1` assets, AOT and trimming, first use of `Css` from several threads.
- `adjoinsUnresolvedStrut: true` from a custom inline context, RTL and rounding in the custom-tree scenario, real
  text shaping.
- Whether "Not fixed" 1 reproduces on 0.2.0 (2 does).
