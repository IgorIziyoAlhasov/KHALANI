# Research Pass 015 — Testing *atum* across parallel Protoss voice lines

**Date:** 2026-11-28  
**Status:** New primary-audio extraction targets discovered; underlying lines are still community-indexed.

## Strongest new lead

The StarCraft Wiki StarCraft II Protoss quotations index lists the standard **Zealot** response sequence:

- `Zealot_What05.ogg`: "We stand as one!"
- `Zealot_What06.ogg`: "Na Adan Atum!"

It separately lists the **Aiur Zealot** replacement responses:

- `ZealotVoid_What05.ogg`: "We stand unified!"
- `ZealotVoid_What06.ogg`: "Na Adan Daelaam!"

Source: https://starcraft.fandom.com/wiki/StarCraft_II_unit_quotations/Protoss (secondary indexed game voice-line descriptions).

**Why important:** The difference `Na Adan Atum` ↔ `Na Adan Daelaam` occurs within a reported unit-variant replacement arrangement. This creates a better **controlled semantic comparison hypothesis** than unrelated phrases alone. However, the substitution does NOT establish `atum = Daelaam` or `Na Adan = we stand`; neither pair is an official annotated translation.

## Corpus-wide atum survey

1. `Ki nala atum` (Mothership): contributor heard this in `Mothership_What03.ogg`; reported adjacent English `As all are one` in `What02` was also independently heard by the same contributor, though earlier community wording was already visible.
2. `Na Adan Atum` (Zealot): above secondary indexed lead.
3. `Uhn ore'ki atum` (often associated with High Templar): secondary quote compilations; spelling and speaker attribution require direct verification.
4. `Na Adan Daelaam` (Aiur Zealot): variant pair, reported in the same indexed source as Zealot What05/06.

## Fan-analysis provenance

A 5 August 2015 Chinese fan tutorial by 麦德三世, republished on GamerSky, supplies the *proposed* segmentation `atum = one/unity`, `nala = all`, and `ki = as`, along with other creative morphological claims. These are the author's fan-language interpretation, not original Blizzard grammatical documentation.

https://www.gamersky.com/handbook/201508/630822_2.shtml

This article attributes `Uhn ore'ki atum` to the Mothership, while other quotation collections identify it with the High Templar. **Keep the attribution conflict unresolved** pending game data.

Historical StarCraft Wiki talk-page notes from 2010 wrote `Kenala Atuhn` and `Uhn orokai atum`, helping explain divergent fan orthographies. They cannot establish phonology from spelling alone.

https://starcraft.fandom.com/wiki/Talk:Khalani

## Updated hypotheses

**NK-HYP-002:** `atum` may have a recurring semantic connection to collective unity. Status **tentative**, evidence expanded (multiple phrase reports and a unit-variant replacement). The reports are not all independent and may copy a common source.

**NK-HYP-003:** Adjacent English/Khalani response sequences may be meaning-associated. Remains **tentative**; no SC2 editor translation or localization keys independently verified.

**NK-HYP-004 (new):** `Na Adan [atum/Daelaam]` may represent a reusable surface construction, or simply two prewritten fixed lines. Status **tentative secondary-source pattern**. This does not license independent meanings for `Na` or `Adan`.

## Exact next required user extraction

From English StarCraft II 5.0.17 (98745), export in the original format if found:

1. `Zealot_What05.ogg`
2. `Zealot_What06.ogg`
3. `ZealotVoid_What05.ogg`
4. `ZealotVoid_What06.ogg`

Also record source paths / browser labels. If `ZealotVoid` files are missing, note the dependencies or mod/game data used when searching; do not infer absence.

Once received, preserve hashes and perform blind human listening and original-audio comparison with the previously supplied Mothership files.

## Verification counts for this pass

- New indexed Zealot/Aiur-Zealot audio targets: **4**.
- New original audio files obtained in this pass: **0**.
- New official translations demonstrated: **0**.
- New productive grammar accepted: **0**.
