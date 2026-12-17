# Efficiency Autoresearch

**How much work can widely used software skip while producing the same result?**

We started with video encoding and now study image decoding and Unicode text processing too. People and coding agents propose small changes. We compare each patch with the original software and publish enough evidence for someone else to challenge the result.

[Run an experiment](PROGRAM.md) · [Find an open task](https://github.com/ijdf/efficiency-autoresearch/issues) · [Propose a target](CONTRIBUTING.md)

## Choose a study

| Project | What we observed | What to try next |
| --- | --- | --- |
| [Unicode normalization](S26.md) · [utf8proc #382](https://github.com/JuliaStrings/utf8proc/pull/382) | Reusing normalized text saved 88.5% of elapsed time on one Japanese Markdown input. One short input took 7.9% longer. A repeat failed the timing control. | [Rerun the kit](NFC-F.zip) on physical x86-64 hardware, including short strings. |
| [PNG decoding](S24.md) · [image-png #755](https://github.com/image-rs/image-png/pull/755) | The Rust decoder made 100 fewer reallocation requests across 140 decodes. The timing effect remains open. | [Test the patch](S24-PNG.zip) on long animations or a 32-bit build. |
| [HEVC encoding](X265.md) · [x265 #1084](https://github.com/Multicorewareinc/x265/pull/1084) | Several ARM filters ran faster in isolation. The effect on a complete encode remains uncertain. | [Compare three builds on AVX2](S18.md#physical-avx2-replication) or [replicate on ARM](https://github.com/ijdf/efficiency-autoresearch/issues/4). |

## What counts as progress?

A good experiment can rule out an attractive idea. One [ARM filter](S22.md) used fewer multiplications yet took 26–29% longer in two isolated tests. A [regression test](S15.md) helped check another contributor’s fix without making a speed claim.

We report work avoided, elapsed time and energy separately. A small repeatable improvement can merit upstream review. Claims about electricity savings require energy measurements.

## Explore or contribute

- **Replicate a result.** Start with a study above and share all trials, including failed controls.
- **Explore a new library.** Identify a frequent operation, a public workload and a way to check correctness independently. See the [experiment guide](PROGRAM.md).
- **Browse the original codec work.** The [x265 archive](X265.md) includes the first lookahead experiment, [34 hypotheses](SEARCH.md) and a [combined build](RESEARCH.md).

[Contribution and model credit](CONTRIBUTING.md) · [Licensing and notices](NOTICE.md) · [GPL-2.0-or-later](LICENSE)
