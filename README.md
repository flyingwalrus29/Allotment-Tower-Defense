# Allotment — Field Guide

*A tower defence for the determined gardener.*

Complete stat reference for every crop, upgrade and pest. All numbers are read directly from
the source tables in `Allotment.dc.html` (`static TOWERS`, `static PESTS`, `static MAPS`) — this is
what the game actually runs, not a design doc.

**Contents:** [How the numbers work](#how-the-numbers-work) · [Crops](#crops) · [Pests](#pests) · [Plots](#plots) · [Waves](#waves) · [Achievements](#achievements)

---

## How the numbers work

**Damage.** Each hit lands `(damage × amp) − armour`, never less than **1**. Two things bypass
armour entirely: the `ignores armour` flag, and *all poison damage*. Against heavily armoured
targets (Mole at 15, Giant Snail at 13) a fast weak plant is close to useless — a Nettle Rash hitting
for 24 does 9, while its poison ticks land in full.

**Range** is in grid cells (1 cell = 36px). A range of 2.7 reaches a little under three cells in
every direction, measured centre-to-centre.

**Reload** is seconds between shots — lower is faster. The **DPS** column is `damage ÷ reload`
against a *single unarmoured* pest, and is the honest comparator only for single-target plants.
It understates anything with splash, pierce or chain (which hit several pests per shot) and
overstates nothing except armoured targets. Multi-shot plants (`×3 shots`) fire that many
projectiles per reload in a spread, so real output is up to 3× the listed DPS if all connect.

**Auras** don't aim or fire projectiles. They tick on `Ns tick` and apply their effect to
*everything* in range at once, so their listed DPS applies per pest — a Static Field in a crowd
of ten is doing ten times the number shown.

**Chain lightning** jumps up to 110px between targets and loses **25% damage per hop**, unless the
plant says `no falloff`.

**Buffs.** Sunflowers and Companion Beds multiply neighbours' reload by their `buff` value
(×0.82 = 18% faster) and can extend their range. Buffs don't stack — the *single best* multiplier in
range applies, and the best range bonus separately. Combat always resolves through the buffed stats.

**Money.** Plants sell for **70%** of everything sunk into them, but for the first **5 seconds** after
planting you get a **full refund** — misclicks are free. Marigold `bounty` pays out for any pest
dying in range, and stacks across every marigold that can see the kill. Calling a wave early pays
3g per second saved.

**Plant HP and chewing.** Sealing the path completely is *legal*: when no route exists, pests stop
pathing and eat your crops instead. Every plant has HP (130 by default), and marigolds `taunt` —
chewers weigh them at 45% of their true distance, so they get eaten first, by design.

---

## Crops

Ten crops. Each goes **base → II → one of two specialisations → one of two ultimates**, and the
branch is permanent — you cannot re-spec, only sell. Each tier overrides only the stats it names,
so an ultimate silently inherits everything its specialisation didn't change.

### Thistle

*Aggressively pointy. Asks nothing of you and gives back very little, reliably.*

Single target · cheap · **20g** · unlock: available from the start

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Thistle | 20g | 9 | 0.7s | 2.7 | 12.9 | — |
| II | Thistle II | 26g | 15 | 0.62s | 2.9 | 24.2 | — |
| Spec | **Bramble** | 44g | 22 | 0.66s | 3.8 | 33.3 | pierce 2 |
| └ Ult | Thornstorm | 110g | 26 | 0.42s | 3.6 | 61.9 | pierce 2, ×3 shots |
| └ Ult | Briar Cage | 110g | 34 | 0.9s | 4.2 | 37.8 | pierce 5, stun 0.5s |
| Spec | **Nettle** | 44g | 17 | 0.3s | 2.9 | 56.7 | — |
| └ Ult | Nettle Rash | 110g | 24 | 0.16s | 3.1 | 150.0 | poison 12/s for 2s |
| └ Ult | Ironthorn | 110g | 95 | 1.5s | 4.4 | 63.3 | ignores armour |

Full build (base → II → spec → ultimate): **200g**.

- **Bramble** — Long reach, shots pierce two pests. *(Putting out runners in every direction. It regards the fence as a suggestion.)*
  - **Thornstorm** — Fires a spread of three spikes. *(A hedge with a grudge and a distribution network.)*
  - **Briar Cage** — Shots run through five pests and root them. *(Has grown across the path at chest height. Nobody consulted the pests.)*
- **Nettle** — Stings very fast, hurts a little less. *(Stings first, apologises never. You will not lean on this one twice.)*
  - **Nettle Rash** — Stings blindingly fast and leave a welt. *(Brushed once, itching all week. The whole queue is scratching.)*
  - **Ironthorn** — One enormous spike. Ignores armour. *(One thorn, sharpened all winter. Goes through a snail shell like post through a letterbox.)*

### Marigold

*Planted for the aphids to bother instead of everything else. It takes this well.*

Decoy · pays out · **25g** · unlock: available from the start

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Marigold | 25g | 5 | 1.1s | 2 | 4.5 | +2g per nearby kill, 420 plant HP, taunts chewers |
| II | Marigold II | 30g | 8 | 1.1s | 2 | 7.3 | +3g per nearby kill, 620 plant HP, taunts chewers |
| Spec | **French Marigold** | 60g | 10 | 1.1s | 2.6 | 9.1 | +6g per nearby kill, 620 plant HP, taunts chewers |
| └ Ult | Coin Marigold | 130g | 12 | 1.1s | 3.4 | 10.9 | +14g per nearby kill, 700 plant HP, taunts chewers |
| └ Ult | Companion Bed | 130g | 12 | 1.1s | 3 | 10.9 | +7g per nearby kill, neighbours reload ×0.82, +1.6 range to neighbours, 760 plant HP, taunts chewers |
| Spec | **African Marigold** | 60g | 7 | 1.1s | 2.2 | 6.4 | +2g per nearby kill, 1200 plant HP, taunts chewers |
| └ Ult | Hedge Marigold | 130g | 9 | 1.1s | 2.4 | 8.2 | +3g per nearby kill, 2600 plant HP, taunts chewers |
| └ Ult | Thorn Collar | 130g | 11 | 1.1s | 2.4 | 10.0 | +4g per nearby kill, 1700 plant HP, taunts chewers, 34/s thorns |

Full build (base → II → spec → ultimate): **245g**.

- **French Marigold** — Pays gold for every pest killed nearby. *(Sold in trays of twelve for a pound. Somehow this is where the money comes from.)*
  - **Coin Marigold** — Pays handsomely for kills in a wide radius. *(The committee suspects a scheme. There is a scheme.)*
  - **Companion Bed** — Pays out and hurries its neighbours along. *(Everything planted beside it does better. Nobody knows why. Companion planting.)*
- **African Marigold** — Enormously tough. Soaks up the chewing. *(Waist high and utterly unbothered. Pests queue up to have a go at it.)*
  - **Hedge Marigold** — A wall of petals. Almost unchewable. *(No longer a flower so much as a soft orange wall.)*
  - **Thorn Collar** — Tough, and it bites back at whatever chews it. *(Ringed with something sharp at ankle height. Bite it and find out.)*

### Pumpkin Mortar

*Lobs a gourd. The gourd is not returned. The allotment committee has questions.*

Splash · slow reload · **55g** · unlock: available from the start

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Pumpkin Mortar | 55g | 24 | 1.7s | 3.2 | 14.1 | splash 1.05 |
| II | Mortar II | 60g | 38 | 1.6s | 3.2 | 23.8 | splash 1.2 |
| Spec | **Gourdshot** | 95g | 42 | 1.55s | 3.2 | 27.1 | splash 1.9 |
| └ Ult | Harvest Moon | 190g | 95 | 2.2s | 3.2 | 43.2 | splash 2.5, stun 0.8s |
| └ Ult | Marrow Rain | 190g | 52 | 1.9s | 3.2 | 27.4 | splash 1.8, ×3 shots |
| Spec | **Squashfall** | 95g | 78 | 2.1s | 3.2 | 37.1 | splash 1.25 |
| └ Ult | Seed Shrapnel | 190g | 70 | 1.5s | 3.2 | 46.7 | splash 1.6, 6 seeds |
| └ Ult | Iron Marrow | 190g | 190 | 2.6s | 3.2 | 73.1 | splash 1.4, ignores armour |

Full build (base → II → spec → ultimate): **400g**.

- **Gourdshot** — Much wider blast, softer centre. *(Splits on impact and redecorates a wide area in orange.)*
  - **Harvest Moon** — Vast blast that stuns everything hit. *(Lobs something enormous and pale. Afterwards the pests stand very still, briefly.)*
  - **Marrow Rain** — Three gourds per shot, wide blasts. *(Three at once, arcing gently. The committee has stopped writing letters.)*
- **Squashfall** — Heavier gourd, slower arc. *(Fires one dense marrow straight up. Physics handles the remainder.)*
  - **Seed Shrapnel** — Blast scatters six seeds outward. *(Bursts into seed. Next year this bed will be nothing but pumpkins, and that is a later problem.)*
  - **Iron Marrow** — One colossal gourd. Armour is irrelevant. *(Left on the vine until November. It now has the density of a paving slab.)*

### Mint Chiller

*Spreads without permission and chills everything nearby. Classic mint behaviour.*

Slows · low damage · **40g** · unlock: 100 XP

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Mint Chiller | 40g | 5 | 0.9s | 2.4 | 5.6 | slow 40% for 1.6s |
| II | Chiller II | 48g | 8 | 0.9s | 2.6 | 8.9 | slow 50% for 1.6s |
| Spec | **Peppermint** | 80g | 12 | 0.9s | 2.6 | 13.3 | slow 68% for 2.2s |
| └ Ult | Deep Freeze | 165g | 18 | 0.9s | 3.2 | 20.0 | slow 60% for 2.2s, 30% freeze 1.4s |
| └ Ult | Frostbite | 165g | 16 | 0.9s | 3.4 | 17.8 | slow 60% for 2.6s, +50% damage taken |
| Spec | **Spearmint** | 80g | 10 | 0.9s | 3.4 | 11.1 | splash 1.1, slow 50% for 2s |
| └ Ult | Cold Snap | 165g | 22 | 0.9s | 4 | 24.4 | splash 1.7, slow 62% for 2.4s, 15% freeze 1.4s |
| └ Ult | Mint Sprawl | 165g | 20 | 0.4s tick | 3.6 | 50.0 | slow 55% for 2.2s, **aura** — no aiming, hits everything in range |

Full build (base → II → spec → ultimate): **333g**.

- **Peppermint** — Bites deeper. Pests crawl. *(Sharp enough to make your eyes water. Pests slow to a sulk.)*
  - **Deep Freeze** — Sometimes freezes a pest solid. *(Now and again a pest simply stops mid-step and has a long think about frost.)*
  - **Frostbite** — Chilled pests take 50% more damage from every plant. *(Chilled pests go brittle. The rest of the garden notices and takes advantage.)*
- **Spearmint** — Chills the whole cluster at once. *(Sprawls loosely and chills everything within arm's reach, and then some.)*
  - **Cold Snap** — Freezing cloud chills a huge area. *(The temperature drops a foot off the ground and stays there.)*
  - **Mint Sprawl** — Ceaseless chill on everything in reach. *(It is in the lawn, the path and next door. Everything is faintly cold now.)*

### Sunflower

*Does not fight. Stands there being encouraging, which turns out to be worth money.*

Support · no attack · **45g** · unlock: 150 XP

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Sunflower | 45g | — | — | 1.7 | — | neighbours reload ×0.82 |
| II | Sunflower II | 50g | — | — | 1.9 | — | neighbours reload ×0.74 |
| Spec | **Giant Sunflower** | 100g | — | — | 2.6 | — | neighbours reload ×0.66 |
| └ Ult | Cathedral Sunflower | 200g | — | — | 3.2 | — | neighbours reload ×0.52 |
| └ Ult | Heliotrope | 200g | — | — | 3 | — | neighbours reload ×0.66, +0.7 range to neighbours |
| Spec | **Seed Head** | 100g | — | — | 1.7 | — | 18g/wave, neighbours reload ×0.9 |
| └ Ult | Bird Table | 200g | — | — | 1.7 | — | 52g/wave, neighbours reload ×0.95 |
| └ Ult | Seed Bank | 200g | — | — | 2.6 | — | 30g/wave, neighbours reload ×0.7 |

Full build (base → II → spec → ultimate): **395g**.

- **Giant Sunflower** — Speeds up every plant in a wide circle. *(Nine feet of stem and no self-doubt whatsoever.)*
  - **Cathedral Sunflower** — A third off the reload of everything near it. *(You can see it from the bus stop. Everything beneath it works faster out of respect.)*
  - **Heliotrope** — Neighbours reload faster and reach further. *(Turns to follow the sun and drags the whole bed round with it.)*
- **Seed Head** — Pays gold at the end of every wave. *(Left to go over deliberately. The seed is the point.)*
  - **Bird Table** — A generous income every wave. *(You are now running a small business for goldfinches.)*
  - **Seed Bank** — Steady income and a real speed boost. *(Half the seed goes in a tin for next year. Sensible, and lucrative.)*

### Garlic Bulb

*Nobody has ever asked for less garlic. The aphids are the first.*

Poison over time · **50g** · unlock: 250 XP

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Garlic Bulb | 50g | 4 | 1.3s | 2.5 | 3.1 | poison 9/s for 3.5s |
| II | Bulb II | 56g | 4 | 1.3s | 2.7 | 3.1 | poison 15/s for 4s |
| Spec | **Wild Garlic** | 92g | 4 | 1.3s | 3.1 | 3.1 | poison 18/s for 4s, poison spreads |
| └ Ult | Miasma | 175g | 4 | 0.5s tick | 3.4 | 8.0 | poison 30/s for 2s, poison spreads, **aura** — no aiming, hits everything in range |
| └ Ult | Ramsons | 175g | 4 | 1.3s | 4.2 | 3.1 | splash 1.3, poison 26/s for 5s, poison spreads |
| Spec | **Black Garlic** | 92g | 4 | 1.3s | 2.8 | 3.1 | poison 34/s for 4.5s |
| └ Ult | Clove Bomb | 175g | 4 | 1.3s | 3 | 3.1 | poison 38/s for 4.5s, death blast 55 |
| └ Ult | Aioli | 175g | 4 | 1.3s | 3 | 3.1 | poison 78/s for 4s, ignores armour |

Full build (base → II → spec → ultimate): **373g**.

- **Wild Garlic** — The reek spreads to nearby pests. *(Escaped into the hedge years ago. The reek now travels by rumour.)*
  - **Miasma** — Stops shooting. Poisons everything in range, always. *(Has stopped bothering to aim. It simply exists, and the air gets worse.)*
  - **Ramsons** — Vast reach, and the reek jumps twice. *(A whole bank of it in flower. You can smell this from the car park.)*
- **Black Garlic** — Fermented. Considerably worse for them. *(Fermented for weeks in the shed. Sticky, sweet and deeply unfair.)*
  - **Clove Bomb** — Poisoned pests burst when they die. *(Pests carry the smell back to their friends, then burst. Very efficient.)*
  - **Aioli** — Appalling poison. Armour offers no help. *(Emulsified into something the shed cannot contain. Do not open the jar.)*

### Bindweed

*The worst thing in the allotment, finally pointed at somebody else.*

Roots pests in place · **60g** · unlock: clear **The Dry Stone Wall**

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Bindweed | 60g | 6 | 1.5s | 2.6 | 4.0 | root 0.9s |
| II | Bindweed II | 64g | 9 | 1.5s | 2.8 | 6.0 | root 1.2s |
| Spec | **Field Bindweed** | 105g | 12 | 1.5s | 3 | 8.0 | splash 1.3, root 1s |
| └ Ult | Strangleweed | 185g | 18 | 1.5s | 3.2 | 12.0 | splash 1.5, poison 26/s for 3s, root 1.5s |
| └ Ult | Convolvulus | 185g | 15 | 1.5s | 4 | 10.0 | splash 2.1, root 1.2s |
| Spec | **Hedge Bindweed** | 105g | 16 | 1.5s | 3.4 | 10.7 | root 2s |
| └ Ult | Tanglefoot | 185g | 24 | 1.5s | 3.8 | 16.0 | root 3.2s |
| └ Ult | Deadman's Rope | 185g | 22 | 1.5s | 3.6 | 14.7 | root 2.4s, +50% damage taken |

Full build (base → II → spec → ultimate): **414g**.

- **Field Bindweed** — Roots a whole cluster at a time. *(Low, wide and everywhere at once. Trips whole groups.)*
  - **Strangleweed** — Roots the group and squeezes as it holds. *(Not so much holding them as digesting them slowly.)*
  - **Convolvulus** — Roots everything in a very wide circle. *(Flowering prettily over an area the size of a shed roof.)*
- **Hedge Bindweed** — Holds one pest far longer. *(One long rope of it, thrown at a single unfortunate.)*
  - **Tanglefoot** — Roots a single pest for an age. *(It has been sat there since May waiting for exactly one snail.)*
  - **Deadman's Rope** — Held pests take half again as much damage. *(Whatever it holds seems to give up before you finish it off.)*

### Rhubarb Coil

*Forced under a bucket in the dark until it developed opinions and a voltage.*

Chain lightning · **80g** · unlock: 500 XP

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Rhubarb Coil | 80g | 20 | 1.25s | 3 | 16.0 | chain 3 |
| II | Coil II | 85g | 30 | 1.25s | 3.2 | 24.0 | chain 4 |
| Spec | **Forked Rhubarb** | 140g | 32 | 1.25s | 3.4 | 25.6 | chain 6 |
| └ Ult | Thunder Stalk | 240g | 60 | 1.25s | 3.8 | 48.0 | chain 9, no falloff |
| └ Ult | Earth Return | 240g | 44 | 1.25s | 3.6 | 35.2 | chain 7, no falloff, stun 0.4s |
| Spec | **Charged Rhubarb** | 140g | 66 | 1.15s | 3.2 | 57.4 | chain 3 |
| └ Ult | Static Field | 240g | 34 | 0.35s tick | 3.2 | 97.1 | **aura** — no aiming, hits everything in range |
| └ Ult | Bucket Bolt | 240g | 210 | 1.6s | 3.6 | 131.2 | chain 2, no falloff, ignores armour |

Full build (base → II → spec → ultimate): **545g**.

- **Forked Rhubarb** — Leaps between six pests. *(Several stalks now, each hunting for something to earth itself into.)*
  - **Thunder Stalk** — Chains to nine with no falloff. *(Grows two feet a day and discharges into anything that moves near it.)*
  - **Earth Return** — Chains to seven and stuns each one. *(Everything it touches is briefly, politely, earthed.)*
- **Charged Rhubarb** — Fewer leaps, far more spite. *(One stalk, kept under a bucket far too long. Do not touch the leaves.)*
  - **Static Field** — Constant crackle. No aiming required. *(The air around it hums. Aphids drift in and do not drift out.)*
  - **Bucket Bolt** — One bolt, two leaps, no survivors. *(Eleven years under the same galvanised bucket. It has been saving up.)*

### Beetroot

*Comes out of the ground looking like a crime. Does considerably worse to armour.*

Strips armour · bleeds · **65g** · unlock: 800 XP

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Beetroot | 65g | 14 | 0.9s | 2.8 | 15.6 | −3 armour |
| II | Beetroot II | 70g | 22 | 0.9s | 3 | 24.4 | −5 armour |
| Spec | **Boltardy** | 110g | 26 | 0.9s | 3 | 28.9 | −10 armour |
| └ Ult | Ironstripper | 195g | 44 | 0.9s | 3.4 | 48.9 | −26 armour, ignores armour |
| └ Ult | Beet Cannon | 195g | 52 | 0.9s | 3.2 | 57.8 | splash 1.5, −12 armour |
| Spec | **Golden Beet** | 110g | 20 | 0.9s | 3 | 22.2 | poison 24/s for 5s, −4 armour |
| └ Ult | Bleeder | 195g | 30 | 0.9s | 3.4 | 33.3 | poison 62/s for 5.5s, −6 armour |
| └ Ult | Chioggia | 195g | 28 | 0.9s | 3.4 | 31.1 | poison 40/s for 4.5s, −8 armour, +45% damage taken |

Full build (base → II → spec → ultimate): **440g**.

- **Boltardy** — Strips armour off fast and keeps it off. *(Never bolts, never yields, takes the shell off a snail like a tin opener.)*
  - **Ironstripper** — Shears armour away and ignores what remains. *(By the third hit there is nothing left to hit through.)*
  - **Beet Cannon** — Bursts on impact, stripping the whole group. *(Fires the whole root. The stain arrives before the beetroot does.)*
- **Golden Beet** — Wounds keep bleeding long after the hit. *(Sweeter, milder, and it will not stop the bleeding.)*
  - **Bleeder** — Terrible, lasting bleed on everything hit. *(The trail behind them is not entirely beetroot.)*
  - **Chioggia** — Bleeds them and softens them up for everyone. *(Sliced through, it is all rings. Whatever it hits comes apart the same way.)*

### Runner Bean

*Up a cane, over the top, and down onto something a long way away.*

Long range · one big hit · **70g** · unlock: clear **The Rockery**

| Tier | Name | Cost | Dmg | Reload | Range | DPS | Effects |
|---|---|---|---|---|---|---|---|
| Base | Runner Bean | 70g | 58 | 2.2s | 5.2 | 26.4 | — |
| II | Runner Bean II | 76g | 92 | 2.2s | 5.6 | 41.8 | — |
| Spec | **Scarlet Emperor** | 120g | 180 | 2.6s | 6 | 69.2 | ignores armour |
| └ Ult | Beanstalk | 210g | 230 | 2.4s | whole plot | 95.8 | ignores armour, unlimited range |
| └ Ult | Cannon Bean | 210g | 200 | 2.8s | 6.2 | 71.4 | splash 1.6, ignores armour |
| Spec | **Climbing Bean** | 120g | 76 | 1.9s | 5.6 | 40.0 | pierce 4 |
| └ Ult | Lane Runner | 210g | 96 | 1.7s | 6.4 | 56.5 | pierce 8 |
| └ Ult | Trellis Shot | 210g | 88 | 1.8s | 6 | 48.9 | pierce 6, slow 55% for 2.4s |

Full build (base → II → spec → ultimate): **476g**.

- **Scarlet Emperor** — One appalling hit. Armour means nothing. *(Scarlet Emperor. Grown for shows, used here for assassinations.)*
  - **Beanstalk** — Hits anything, anywhere on the plot. *(It has gone through the greenhouse roof. It can see the entire plot.)*
  - **Cannon Bean** — Enormous hit that bursts over the group. *(The pod does not so much open as detonate.)*
- **Climbing Bean** — Shots skewer four pests in a line. *(Sends one runner the length of the row and takes everything on it.)*
  - **Lane Runner** — Runs straight through eight pests. *(One shot, one row, eight regrets.)*
  - **Trellis Shot** — Skewers the line and leaves them crawling. *(Strung between two canes at shin height. Everyone trips.)*


---

## Pests

| Pest | HP | Speed | Armour | Reward | Traits |
|---|---|---|---|---|---|
| **Ant** | 10 | 3.1 | 0 | 2g | — |
| **Aphid** | 16 | 1.95 | 0 | 4g | — |
| **Slublet** | 19 | 1.7 | 0 | 2g | — |
| **Cabbage White** | 42 | 1.45 | 0 | 9g | **flies** (ignores the maze, goes straight for the shed) |
| **Slug** | 58 | 1 | 1 | 8g | **splits into 2× Slublet** on death |
| **Woodlouse** | 64 | 0.9 | 3 | 12g | **70 shield** (regenerates 45%/s after 2.2s untouched) |
| **Snail** | 95 | 0.62 | 5 | 11g | — |
| **Wasp** | 52 | 2 | 1 | 14g | **flies** (ignores the maze, goes straight for the shed)<br>**hunts plants** (attacks crops directly, 26/s bite) |
| **Hornlet** | 130 | 1.5 | 2 | 9g | — |
| **Crow** | 130 | 2.35 | 2 | 20g | **flies** (ignores the maze, goes straight for the shed)<br>**steals 45g** on arrival instead of a life |
| **Rook** | 760 | 2.5 | 6 | 95g | **flies** (ignores the maze, goes straight for the shed)<br>**steals 130g** on arrival instead of a life<br>mini-boss — costs **3 lives** |
| **Hornworm** | 950 | 1 | 4 | 110g | **splits into 3× Hornlet** on death<br>mini-boss — costs **3 lives** |
| **Mole** | 1150 | 0.85 | 15 | 115g | **burrows** — destroys the nearest plant outright, once, 5–9s in<br>mini-boss — costs **3 lives** |
| **Giant Snail** | 1500 | 0.5 | 13 | 120g | **leaves slime** — pests crossing it move 45% faster for 10s<br>mini-boss — costs **3 lives** |
| **Boss** | 900 | 0.55 | 8 | 130g | boss — costs **5 lives** if it reaches the shed |
**Speed** is cells per second. Splits inherit the parent's HP scaling, so a wave-25 Slug bursts into two wave-25 Slublets.

---

## Plots


| Plot | Tier | Waves | Start gold | HP ×| Unlocked by |
|---|---|---|---|---|---|
| **The Seed Tray** | Starter | 20 | 120g | ×1 | available from the start |
| **The Herb Spiral** | Fork · left | 20 | 130g | ×1.35 | The Seed Tray |
| **The Cold Frame** | Fork · right | 20 | 130g | ×1.35 | The Seed Tray |
| **The Slabs** | Fork · centre | 20 | 130g | ×1.4 | The Seed Tray |
| **The Compost Heap** | Hard | 20 | 150g | ×1.9 | The Herb Spiral or The Cold Frame |
| **The Dry Stone Wall** | Mid | 22 | 145g | ×1.6 | The Herb Spiral or The Cold Frame or The Slabs |
| **The Rockery** | Very hard | 24 | 165g | ×2.1 | The Compost Heap or The Dry Stone Wall |
| **The Water Butt** | Very hard | 25 | 175g | ×2.4 | The Rockery |
| **The Greenhouse** | Endless | endless | 180g | ×2.3 | The Compost Heap or The Rockery |

---

## Waves

Waves are generated procedurally — there is no wave table. Pest HP scales **1.19^(wave−1) × the plot's
multiplier**, so wave 20 on the Seed Tray is roughly 28× wave 1, and the same wave on the Water Butt is
~68×. Rewards do not scale, which is what makes early calling and marigold bounty matter late on.

| Wave | What arrives |
|---|---|
| every wave | Aphids (`7 + 2n`) |
| 3+ | Snails |
| 4+ | Ants |
| 5+ | Slugs |
| 6+ | Cabbage Whites |
| 8+ | Woodlice |
| 11+, odd waves | Wasps |
| 13+, every 3rd | Crows |
| 7, 11, 13, 17, then every 7th | A mini-boss |
| every 5th | **Boss** — `1 + n/15` of them, with a bonus `1 + 5%·n` HP multiplier |

Bosses are named in rotation: Nigel, a Groundhog · The Wheelbarrow Vole · Auntie Caterpillar ·
Chief Pigeon · The Marrow That Walks · Doreen (badger).

In the endless Greenhouse the newer pests are held back much later (Whites to 24, Woodlice to 27,
Wasps to 30, Crows to 33) so the curve stretches instead of dumping everything at once.

## Achievements

| Achievement | XP | Requirement |
|---|---|---|
| **First Harvest** | 50 | Clear The Seed Tray. |
| **Squash Patrol** | 75 | Squash 500 pests in total. |
| **Not One Nibble** | 100 | Clear a plot without losing a life. |
| **Before Elevenses** | 100 | Clear a plot in under eight minutes. |
| **Snail Mail** | 60 | Squash 100 snails. |
| **Slug Fest** | 60 | Squash 50 slugs. |
| **Aphid Apocalypse** | 80 | Squash 1000 aphids. |
| **Big Game** | 120 | Bring down 20 bosses. |
| **Full Bloom** | 80 | Grow any crop to an ultimate. |
| **Master Gardener** | 200 | Clear all four numbered plots. |
| **Thrifty** | 60 | Finish a plot holding 500 gold. |
| **Early Bird** | 60 | Call 40 waves early. |
| **Netting Required** | 90 | Swat 200 cabbage whites. |
| **Ratepayer** | 140 | See off 15 mini-bosses. |
| **Formication** | 70 | Squash 1500 ants. |
| **Every Bed Turned** | 260 | Clear every plot except the greenhouse. |
