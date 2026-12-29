# Reference behavior and scope

## Reference build

The compatibility target is [Crops Love Rain, Fabric 1.4.0 for Minecraft 1.20.1](https://www.curseforge.com/minecraft/mc-mods/crops-love-rain/files/4632294) by ThePoultryMan, CurseForge project 580294, file 4632294. The [Modrinth build](https://modrinth.com/mod/crops-love-rain/version/4jfKIA1o) used in the experiments matched the target SHA-256.

```text
91078f183a88e1ff7a5a7b57bfd8ba1fdef54e3a0465b47f8949c86de79d6afa
```

The [1.4.0 README](https://github.com/ThePoultryMan/Crops-Love-Rain/blob/1.4.0/README.md) describes rain growth and in-game and file configuration. The [tagged license](https://github.com/ThePoultryMan/Crops-Love-Rain/blob/1.4.0/LICENSE) and the packaged notice identify MIT, copyright 2022 ThePoultryMan. This port retains that notice in [LICENSE](../LICENSE).

The Blood implementation was written independently from public descriptions, manifest and language metadata, generated settings, Marrow SDK documentation and black-box tests. No original implementation source or bytecode was inspected or translated. The mod contains no upstream code, logo, textures, audio or game binaries.

## Observed settings

A fresh world with no existing mod configuration generated the eleven values in the [example configuration](../README.md#configure-the-server). They also matched a separately observed 1.4.0 configuration. The defaults come from running that version, since the tagged README does not enumerate them.

With individual mode on, the names of the selectors are misleading. For example, at general speed 100 and custom speeds 1, a false crop selector and true sapling and bamboo selectors produced 969 wheat advances, 3,000 oak advances and 3,000 bamboo shoot advances in 3,000 rainy trials each. With all three selectors false, the counts were 969, 446 and 1,029. Reversing the numbers and setting all three false gave 3,000 each. Disabling the master switch suppressed the effect even with individual mode on.

The two sugar cane keys are stored and resolved the same way. There was no observable speed change from which to infer a separate cane selector rule.

## One random tick at a time

The fixture ran in a disposable Fabric GameTest server with Minecraft 1.20.1, Fabric Loader 0.16.14, Fabric API 0.86.1+1.20.1 and Java 21. The control omitted Crops Love Rain. Each speed used a fresh flat test world with seed 404. A separate observer can reproduce this experiment in four steps.

1. Set midday and full rain. Verify local rain at the test position with level light 15.
2. Make a three-by-three patch of hydrated farmland. Reset the center plant to age zero and the block above to air before each observation. Replace the center soil with dirt for tree seedlings and bamboo shoots.
3. With the game random source seeded once at 406, call the block state's normal random tick once per observation in the order shown across the table. Count transitions at the selected block and immediately above it. Use the same random stream for all six columns of one run.
4. Repeat 18,000 times per plant, then restart for each setting. A separate run used the mod with its master switch off.

Each cell counts **advances per 18,000 assigned random ticks**. These are observations of Fabric 1.4.0 and its controls. A normal world tick can select the same plant zero or multiple times.

| Setting | Wheat | Potato | Beetroot | Torchflower | Oak | Bamboo shoot |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Vanilla control | 5,945 | 5,875 | 4,007 | 4,011 | 2,543 | 6,103 |
| Master off | 5,945 | 5,875 | 4,007 | 4,011 | 2,543 | 6,103 |
| 1 | 18,000 | 18,000 | 12,026 | 11,990 | 18,000 | 18,000 |
| 2 | 11,937 | 12,101 | 8,075 | 7,896 | 10,268 | 12,055 |
| 3 | 9,834 | 10,022 | 6,643 | 6,740 | 7,698 | 9,967 |
| 10 | 7,153 | 7,251 | 4,833 | 4,746 | 3,998 | 7,254 |

The simplest model consistent with those counts is a one-in-`n` roll that replaces the vanilla opportunity with one advance. On a miss, Minecraft keeps its original tick. For example, with vanilla probability near 1/3, a speed of 3 gives wheat roughly `1/3 + (2/3 × 1/3) = 5/9`. Beetroot and torchflower also skip about a third of the rain opportunities. The port uses this statistical model and a separate random source. It does not try to reproduce the original random sequence.

## Boundary observations

- A speed-1 pass on 1,500 reset plants per species advanced every oak, birch, acacia, cherry, dark oak, spruce and jungle seedling from stage 0 to 1. The same held in exposed rain at night. A separate set of 100 isolated stage-1 oaks all left the sapling state at speed 1.
- Under a glass roof, 487 of 1,500 wheat plants grew, identical to clear weather with the same seed. In exposed rain at speed 1 all 1,500 grew. A separate test of 3,000 mature wheat states left every plant mature.
- Of 3,000 stage-1 torchflower crops at speed 1, 2,011 became flowers. Established bamboo stalks remained in the normal growth range. The game reported rain above the stalk and no rain at its own position.
- Sugar cane on soil next to water took exactly 16 random ticks for a new block in each of 1,000 sequences per setting, including vanilla, disabled and speeds 1, 2, 3 and 10. Additional trials with one- and two-high cane at each starting age from 0 through 15 showed normal increments and rollover. The port leaves those ticks to Minecraft.
- Stems, pitcher crops, berries and mangrove propagules did not follow the speed-1 behavior of supported plants.

## Adaptations

The target is a different game version and loader. Pale oak uses the ordinary sapling rule. Custom blocks are outside the allowlist. The port defers tree attempts to the unmodified tick when the surrounding three-by-three chunk area is incomplete. It leaves blocked shoots and failed writes to Minecraft. No world scan or scheduler is needed. Invalid numeric speeds are clamped to a positive signed 32-bit range, since zero caused a bound error in the reference. Nonnumeric input uses the schema default. Marrow owns the local settings screen and reads a per-mod `.bcfg` file.
