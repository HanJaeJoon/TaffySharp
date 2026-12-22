---
title: "Float relayout mismatches are an upstream-parity cache limitation, not a 0.1.1 regression"
author: Jaejoon
date: 2026-12-22
branch: HanJaeJoon/dogfood-r2
cost: { minutes: 1, tokens: 1483 }
id: l-22c8d050
scope: repo
status: active
src: agent
touches:
  - src/TaffySharp/Tree/TaffyTree.cs
  - src/TaffySharp/Compute/Block.cs
---

## Watch out
A float registers itself in its block formatting context's FloatContext while its parent block is laid out (Compute.ComputeBlockLayout with a BlockContext). TaffyView.ComputeChildLayout wraps that call in Compute.ComputeCachedLayout, so when a non-BFC wrapper holding floats is served from the cache (incremental relayout, or a min-/max-content measure followed by the definite layout) the float is not registered again and later siblings ignore it (flow roots overlap the float, clear blocks land too high). Round 2 dogfooding saw this in 0.1.0 and 0.1.1 alike (11 mismatch lines, trees B14, B19, B22), so it is not a regression of the 0.16-0.17 float fixes. Upstream taffy_tree.rs has the same compute_cached_layout around compute_block_layout (read, not run). Workaround for consumers: MarkDirty the wrappers that contain floats before a relayout.

## Tried and ruled out
Fixing it in the port: skipping the cache or replaying floats for block children that placed floats into an outer context goes beyond a faithful port, so it is recorded in docs/dogfooding/round2.md (P1-1) instead of being changed.

## Dogfooding method
To compare a released version with a new build, pack into a local feed after dotnet build -c Release (dotnet pack --no-build), give the consumer its own globalPackagesFolder in nuget.config so the pre-release 0.1.1 does not land in the machine-wide cache, and print floats with a fixed format: .NET Framework prints R floats with 9 digits (61.6666679) where .NET prints 61.666668 for the same value.
