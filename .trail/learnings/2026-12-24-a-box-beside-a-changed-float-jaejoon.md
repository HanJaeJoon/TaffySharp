---
title: "A box beside a changed float stays cached; Css mirrors taffy's grammar"
author: Jaejoon
date: 2026-12-24
branch: main
id: l-110b63e3
scope: repo
status: active
src: agent
touches:
  - src/TaffySharp/Tree/TaffyTree.cs
  - src/TaffySharp/Compute/Block.cs
---

The layout cache key (known dimensions, available space, run mode) does not include the BlockContext, so Compute.ComputeCachedLayout serves a stale layout for a box that sits beside a float when only the float changed: TaffyTree.SetStyle marks the float and its ancestors dirty, not its siblings. Round 3 dogfooding: root > float(left 50x45), wrapper > flowRoot; after the float becomes 100 wide the flow root stays at x 50 width 250. The round 2 workaround (MarkDirty the wrappers that contain floats) does not cover this; MarkDirty on the box that has to move does (FloatApiTests.box_beside_a_changed_float_needs_mark_dirty). Upstream main at 6552ae5 still wraps compute_block_layout in compute_cached_layout, so skipping the cache when a block context is passed was ruled out as beyond a faithful port, although it fixed the consumer's custom tree. Same reasoning for the nested margin estimate passed to SubContext (upstream block.rs v0.17.0 lines 1657-1661): recorded in docs/dogfooding/round3.md, not changed.

Css (Style/Css.cs, Style/CssReader.cs) ports taffy's parse feature but not the cssparser crate (MPL-2.0): the tokenizer is written from CSS Syntax Level 3 and preprocesses the input (CR, FF, CRLF to LF, NUL to U+FFFD). The grammar mirrors taffy's on purpose, including where it is narrower or laxer than CSS: px is required, units and length keywords are case sensitive while enum keywords are not, AvailableSpace ignores the unit, negative lengths parse outside track sizes, and out-of-range numbers become infinite. Rejecting those was ruled out to stay equal to upstream; they are documented in the README and on Css instead. A difference from CSS is a bug only when taffy differs too.
