---
layout: thought
short_path: tfoa.md
title: thoughts/the_fall_of_android
name_short: TFOA
img_preview: /assets/img/tfoa_1.png
bottom_text: What exists beyond Android?
date: 2027-01-01
---

{%- assign bp = site.thoughts | where_exp:"thought", "thought.title == 'thoughts/black_pill'" | first -%}

It is hard not to notice that the open Android ecosystem is crumbling apart: the most obvious change is the removal of "sideloading" \[\[[post](/2025/10/30/developer-verification.html)\]\] and bootloader unlocking on Samsung devices, while the AOSP's move from the Gerrit server to limited GDrive access through applying a form \[\[[link](https://grapheneos.social/@GrapheneOS/117057099753905023), [HN](https://news.ycombinator.com/item?id=49364745)\]\] <sup><i>without the commit history, obviously</i></sup> remains to be much less known in the general public. I would be contradicting myself if I said that moving to some open source alternative is a long-term solution <a href="{{ bp.url | relative_url }}" class="go-link">{{ bp.name_short }}</a>, but this alone doesn't mean that we should just give up. Around 5 years ago I tried using [pmOS/Nura](https://wiki.nura.eco/wiki/Main_Page) on a well-supported device, but the experience back then was far from usable for a daily driver, primarly due to missing modem support and laggy Phosh UI. <sup><i>Note to self: I should give pmOS a try again</i></sup> I'm sure that the situation has changed after all this time, and I'm really hopeful that a usable daily driver would appear sooner or later!
