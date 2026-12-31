# Crops Love Rain for Marrow

An unofficial, server-side Blood mod for Minecraft **26.4.1** and [Marrow 0.3.25](https://github.com/MarrowMC/marrow/releases/tag/v0.3.25). It gives plants exposed to rain a chance to grow on their existing random ticks.

At the default speed of **3**, an eligible plant gets a one-in-three chance at the rain effect on each random tick it receives. A miss leaves the usual Minecraft growth chance intact. A speed of **1** selects the rain effect on every eligible tick. The number is a denominator, so higher numbers give a smaller boost.

| Plant | Rain effect |
| --- | --- |
| Wheat, potatoes, carrots | Advance one growth stage, up to maturity. |
| Beetroot and torchflower crops | Advance one stage about two times out of three. The last torchflower stage produces a flower. |
| Oak, birch, spruce, jungle, acacia, dark oak, cherry and pale oak saplings | Advance the sapling stage, then let Minecraft attempt tree growth on a later hit. Normal space and cluster requirements apply. |
| Bamboo shoots | Start a stalk if the block above is clear. |

Glass roofs, snow and dry biomes block the bonus. Regular growth still works there. After a weather command, the effect follows the game's gradual change in rain intensity. The mod leaves established bamboo, sugar cane, stems, pitcher crops, berries, mangrove propagules and other blocks alone. Even at speed 1, sugar cane in the 1.4.0 reference took the usual sixteen random ticks to grow its next block. See the [reference observations](https://github.com/FloorIsGround/marrow-crops-love-rain/blob/main/docs/compatibility.md) for the measurements.

<!-- release-gallery -->
![The exposed plot on the right ripens faster than wheat under the glass roof.](docs/media/harvest.png)

[Download 0.1.2](https://github.com/FloorIsGround/marrow-crops-love-rain/releases/tag/v0.1.2) · Server or single-player host · [Release checks](release/README.md)

<details>
<summary>More gameplay screenshots</summary>

![Rain reaches only the uncovered half of this farm.](docs/media/downpour.png)

Rain reaches only the uncovered half of this farm.

![Both plots start with 49 wheat plants at the same age.](docs/media/seedlings.png)

Both plots start with 49 wheat plants at the same age.

</details>

<!-- /release-gallery -->

## Multiplayer

Install the mod on the server for multiplayer. It can also stay in a client pack used for both single-player and multiplayer. Version 0.1.1 skips server watch registration and configuration changes on remote connections. Marrow 0.3.25 can send the world-load callback to clients that carry a server-only package.

## Build and install

Use [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26) with a supported native compiler and the matching Marrow executable, SDK and runtime library. From the repository root, build into a directory outside this checkout.

```sh
marrow check . --sandbox --strict-wiring --blood
marrow test .
marrow pack . -o ../rain-build
marrow inspect ../rain-build/crops-love-rain-0.1.1.marrow --members
```

For a standalone native build, run `marrow fuse . --compile --sandbox -o ../rain-build/rain.clot` from this checkout. To include the mod in a larger pack, put the source tree in its own subdirectory under that pack's mods directory and rebuild the pack. There are no other mod or asset dependencies.

If starting from the `.marrow` package, unpack it before using `marrow fuse`. The 0.3.25 CLI skips top-level archives. The following creates a separate one-mod pack using Python 3 to extract the package you just built.

```sh
mkdir -p ../rain-build/mods/crops-love-rain
python3 -m zipfile -e ../rain-build/crops-love-rain-0.1.1.marrow ../rain-build/mods/crops-love-rain
marrow fuse ../rain-build/mods --compile --sandbox --check-sides -o ../rain-build/rain.clot
```

Use the resulting `.clot` with your server or singleplayer Marrow instance on the build platform.

## Configure the server

For singleplayer, use the generated settings in Marrow’s mod list. Server operators can edit `config/crops-love-rain.bcfg`. Start the world once to populate these defaults. After editing the file, use `marrow config reload` in the server console.

```ini
general.useRainGrowthSpeed = true
general.rainGrowthSpeed = 3
individual.useIndividualSpeeds = false
individual.useGeneralSpeedBamboo = true
individual.useGeneralSpeedCrops = true
individual.useGeneralSpeedSaplings = true
individual.useGeneralSpeedSugarCane = true
individual.bambooCustomSpeed = 10
individual.cropsCustomSpeed = 10
individual.saplingCustomSpeed = 10
individual.sugarCaneCustomSpeed = 10
```

- Set `general.useRainGrowthSpeed = false` to switch off every bonus.
- With individual speeds off, the general number applies to every supported plant.
- With individual speeds on, a **true** `useGeneralSpeed…` flag selects the **custom** number. False uses the general number. This surprising direction matches the behavior measured in Fabric 1.4.0.
- To increase the crop bonus while leaving the others at the general speed, set `individual.useIndividualSpeeds = true` and `individual.cropsCustomSpeed = 1`. Set `individual.useGeneralSpeedBamboo` and `individual.useGeneralSpeedSaplings` to false so those plants keep their general speed.
- Speeds are integers from 1 through 2,147,483,647. The two sugar cane settings round-trip for compatibility and have no gameplay effect.

## How it works

Marrow watches fourteen vanilla block IDs. The handler checks global weather, rolls for a bonus, verifies the current state in a loaded chunk and asks Minecraft whether rain reaches that block. It consumes the original random tick only when it handles the selected outcome. There is no second random tick, periodic scan, chunk ticket, deferred work or catch-up growth. Normal random tick rules, pause, freeze and step behavior come from Minecraft.

See [verification and reproduction](https://github.com/FloorIsGround/marrow-crops-love-rain/blob/main/docs/verification.md) for server comparisons, client checks, fuzzing and limitations.

## Credit and license

Inspired by [Crops Love Rain 1.4.0](https://www.curseforge.com/minecraft/mc-mods/crops-love-rain/files/4632294) by ThePoultryMan. This independent port is unaffiliated with the original project, MarrowMC, Mojang or Microsoft. All gameplay visuals come from Minecraft by block ID. The repository includes no game assets or upstream binaries.

[MIT license](LICENSE). The original 2022 notice is preserved alongside the copyright for this implementation.
