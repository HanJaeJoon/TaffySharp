# TaffySharp round 2 dogfooding findings

Purpose: a regression check before releasing 0.1.1, not a search for new scenarios. One consumer program was built
against the published `TaffySharp 0.1.0` (nuget.org) and the unreleased `0.1.1` (packed from `main` at `50d63eb` into a
local feed), and every output difference between the two was classified.

The build tested here as 0.1.1 was released as 0.2.0: layout output changes in 18 of the 43 scenarios, so the
maintainer chose a minor bump (see "0.1.1 or 0.2.0" below).

Consumer: `%TEMP%\dogfood-TaffySharp-r2\Consumer` (`PackageReference`, `net10.0` and `net48`, own packages folder).
It was written from the README, the CHANGELOG, `round1.md` and the package's XML docs and reflected surface only.
The four outputs (`<version>-<tfm>.txt`, 3,513 lines each) and the diffs are in `%TEMP%\dogfood-TaffySharp-r2\out`.
Machine: Windows 11, .NET 10 runtime and .NET Framework 4.8 (no .NET 8 runtime installed).

## Scenarios

- [x] A1-A8. The 8 scenarios of round 1, re-run (A7 prints the public surface by reflection, A6 prints layout checksums)
- [x] B01-B30. 30 UI-like trees of 10-60 nodes aimed at the areas changed in 0.1.1: nested and wrapping flexbox,
  reversed directions, fractional flex factors with gaps, intrinsic flex sizes, percentage children of flex items,
  `aspect-ratio`, measured text, block margin collapsing, replaced-like leaves, floats (clear, zero size, BFC roots with
  padding and border, negative margins, many floats), absolute boxes in flex, grid and block containers, mixed grids
- [x] C1-C4. The three `Changed` entries of the CHANGELOG used the way a 0.1.0 consumer would, plus `calc()` in margin,
  padding and gap on a custom tree
- [x] Every B tree: styles mutated after the first layout, relaid out and compared with a freshly built tree; NaN,
  infinite and negative layout values flagged

---

# Verdict: 0.1.1 can be released. No regression and no unexplained difference.

18 of the 43 scenarios produce different output in 0.1.1 (504 changed lines, the same on `net10.0` and `net48`).
All 18 map to a `[0.1.1]` CHANGELOG entry and move toward the CSS result. The other 25 are identical.
The public surface is unchanged (116 types, 1,220 member lines in both versions) and the same consumer source compiles
against both, so there is no source or binary break. All round 1 numbers still reproduce.

## Differences between 0.1.0 and 0.1.1

| scenario | what changed | CHANGELOG entry | class |
|---|---|---|---|
| A5 | Misuse: ids with an index of 2^31 or more, `InsertChildAtIndex(-1)`, `SetChildren`/`NewWithChildren` with a stale id or null, `ReplaceChildAtIndex` with the same child, null measure function. 0.1.0 left stale parents, a leaked node or a detached child behind; 0.1.1 throws before touching the tree | `TaffyTree` argument validation | intended |
| B03 | `wrap-reverse` + `align-content: stretch`, lines overflow: lines now start at the cross-start edge (bottom) | #1363 | intended |
| B04, B05 | `row-reverse`/`column-reverse` + `justify-content: stretch`, items overflow: items now start at the main-start edge (`240/120/0` to `180/60/-60`) | #1363 | intended |
| B06 | Flex factors summing to less than 1 with a gap: the gap was subtracted twice (`68/76/68` to `78/96/78` in 400 px, gap 20, basis 60, grow .1/.2/.1; an item with `grow: .3` shrank below its basis, `52` to `112`) | #1466 | intended |
| B12 | Block with bottom padding only whose children collapse through: height `40` to `10` | #1397 | intended |
| B14 | Flow root with padding and border containing floats: bottom padding and border are now below the floats (`164` to `178`, `90` to `113`, `80` to `87`, `72` to `74`) | #1384 | intended |
| B15 | `width: 100%` image in a shrink-to-fit parent (flex item, float, absolute box): the parent no longer grows to the image's natural width (`400` to `145.45`, `400` to `300`) | #1401 | intended |
| B17 | Float with `clear: right`: `y 90` to `80`, directly below the cleared float | #1492, #1494 | intended |
| B20 | Flow root with padding and border beside floats: no longer overlaps a later wide float (`200,82 w300` to `0,150 w500`) | #1385, #1396, #1417 | intended |
| B21 | Flow root with `margin-right: -50` beside a left float: width `400` to `350` | #1497 | intended |
| B23 | Flow root after 14 wrapping floats: no longer overlaps a float (`180,64 w100` to `480,125 w20`); following content moves down | #1385, #1484 | intended |
| B25, B26 | `height: 50%` child of an absolute box sized by its content (block, flex and grid containers): `8` to `0` | #1438, #1439 | intended |
| C1 | `Resolve.ResolveOrZero(calc(10px + 50%), null)`: `0` to `10` | `Changed`, #1455 | intended |
| C2 | `FindContentSlot(...).Height`: `Infinity` to the distance over which the width holds (`10`, `40`, `1`) | `Changed`, #1386 | intended |
| C3 | Two equal `repeat()` components: unequal to equal (dictionary, `HashSet`, `List.Contains`, `SequenceEqual`) | `Changed` | intended |
| C4 | `calc()` margin and padding with an indefinite percentage basis keep their px part (column `146` to `157`) | #1455 | intended |

Totals: 18 intended, 0 regressions, 0 unexplained.

Two of the new results could not be checked by hand against CSS and are taken from upstream as they are: in B23 the
flow root is 20 px wide, narrower than its 40 px min-content text, and in B20 (after the float widens to 440) it is
60 px wide with overflowing text. Both are the "first slot that fits the laid-out height" rule of #1385.

## Do the `Changed` entries break 0.1.0 consumers?

No compile or binary break. Behaviour:

- **`ResolveOrZero` (C1).** Only consumers calling it directly with a `calc()` value and a null basis see a different
  number, and the calc resolver is now called with basis 0 where it was not called at all. `Dimension` and
  `MaybeResolve` are unchanged.
- **`ContentSlot.Height` (C2).** A consumer that wrote `slot.Height >= lineHeight` saw `true` always in 0.1.0
  (the field was always infinite, so the check was dead code) and can now see `false`. That is the reason the field
  exists; the old public `FindContentSlot` position and width are unchanged.
- **`GridTemplateComponent` equality (C3).** A "skip `SetStyle` when the template is unchanged" consumer now skips
  correctly. `GridTemplateRepetition` is a mutable class whose count and track count feed the hash code, so mutating
  one after using its component as a dictionary key breaks the lookup; do not mutate a repetition in place.

### 0.1.1 or 0.2.0

Recommendation: **0.1.1**. Nothing was added to or removed from the public surface, and every difference is a bug fix
(layout results that were wrong, tree edits that corrupted state). The three `Changed` entries alter return values of
existing members toward their documented meaning. The argument for 0.2.0 is the size of the change rather than its
kind: 18 of 43 UI-like scenarios lay out differently, so a consumer with pixel snapshot tests will see diffs. If the
project wants "layout output may move" to mean a minor bump while it is 0.x, 0.2.0 is the consistent choice; by the
"fixes only is a patch" rule used so far it is 0.1.1.

## Findings that are not regressions (same in 0.1.0 and 0.1.1)

### P1

1. **[bug, upstream parity] Floats and the layout cache.** 11 relayout mismatch lines in 3 trees, identical in both
   versions. A float registers itself in the float context of the block formatting context it belongs to while its
   parent is laid out. When that parent is not itself a BFC root and its layout is served from the cache on a later
   pass (an incremental relayout, or a min-/max-content measure followed by the definite layout), the float is not
   registered again, so later siblings ignore it:
   - B14: a flow root at `0,326 w500` instead of `100,326 w400` (overlaps the float beside it)
   - B19: a flow root at `0,80 w500` instead of `120,80 w380`, root height `494` instead of `586`
   - B22: `clear` blocks at `y 80` instead of `140`/`180`, root height `112` instead of `280`

   Upstream has the same structure (`compute_cached_layout` wraps `compute_block_layout` with the block context in
   `taffy_tree.rs`), judged from reading the code, not from running taffy. A fix (not caching, or replaying floats
   for, block children that placed floats into an outer context) goes beyond the port, so it is recorded here.
   Workaround: `MarkDirty` the wrappers that contain floats before a relayout.
2. **[bug, upstream parity] `max-width: 100%` on a replaced leaf loses the aspect ratio.** An image with
   `width: auto; max-width: 100%` and a 2:1 ratio in a 300 px block is `300x200`, CSS gives `300x150`. #1401 makes
   this easier to reach (the shrink-to-fit parent is now 300 instead of 400).
3. **[robustness] An infinite leaf width or a NaN margin leaks into siblings** (`x = Infinity`, `w = NaN`; 16 lines,
   same in both versions). A NaN width alone resolves to 0.

### P2

1. **[upstream parity] Overflowing `space-between` in reversed flex containers** still packs from the physical start
   (`240/120/0` in B04) where CSS expects flex-start; #1363 only covers `stretch`.
2. **[upstream parity] Flex intrinsic sizes** do not clamp item contributions by their automatic minimum size
   (B07: `100` where the spec algorithm gives `276`).
3. **[calc] `calc()` needs a custom tree.** `TaffyTree` has no calc resolver hook, so calc values resolve to 0 there.
   In C4 the row's `padding-top: calc(...)` resolves to 2 in both versions where CSS gives a larger value.
4. **[friction]** `GridTemplateComponent` has no `==` operator; `InsertChildAtIndex` reports an out-of-range index as
   "should be < child_count" although `child_count` itself is valid for an insert; `RemoveChildrenRange` surfaces
   `List<T>`'s own `ArgumentException`; on .NET Framework the "R" float format prints `61.6666679` for the value
   .NET prints as `61.666668` (same float).
5. **[docs]** The CHANGELOG entry for #1401 says "compressible replaced children"; in B15 a replaced leaf not marked
   compressible changed the same way.

## What was verified as working

- **Round 1 (A1-A8).** Card grid 4 columns of 240 and 2 of 206 after resize; label `168x48`, max-content `344x16`,
  min-content `40x144`, measure calls 4 / 0 / 4; 200 random edits, 67 snapshots, 0 mismatches; rounding `33/34/33`,
  unrounded `33.333336`; tooltip `(232,192)`; percent insets `20,25 160x50`; nesting depth 40 for flex, block and grid.
- **Target frameworks.** `net10.0` and `net48` outputs hold the same float values in both versions. The `net48`
  output folder has `TaffySharp.dll` (netstandard2.0 asset), `System.Memory.dll`, `System.Buffers.dll`,
  `System.Numerics.Vectors.dll` and `System.Runtime.CompilerServices.Unsafe.dll`, and the program runs.
- **No unexpected exceptions and no negative sizes** in any tree.

## Not covered

- No comparison against a browser: the CSS judgements are hand calculations by the scenario author.
- The trees did not trigger #1362, #1387, #1437, #1440, #1446, #1454, #1458, #1459, #1496, #1506 or #1510; those rest on
  the generated conformance fixtures.
- The upstream-parity claims above come from reading upstream's source, not from running taffy on the same trees.
