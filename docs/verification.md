# Verification

The target was Minecraft 26.4.1 with Marrow 0.3.25 and Blood 0.0.26. See [reference behavior](compatibility.md) for the separate Minecraft 1.20.1 experiments.

## Version 0.1.1 multiplayer regression

A remote client carrying the mod received a world-load callback on Marrow 0.3.25. Attempting to register server random tick watches there caused a denied service call. World identity now distinguishes a remote connection from a local world. Dedicated servers can still report an unset identity during startup, so the startup path accepts that state.

All 16 tests passed, including the new simulation of remote Marrow, vanilla, LAN and Realm connections followed by a local world. Strict wiring, sandbox, Blood checks, source packaging, native fusion and digest verification passed.

A mixed-pack remote client connected to a Linux server, disconnected and rejoined. All 69 replay steps passed with zero traps, and the server registered its watches. A separate Windows integrated-world replay passed 341 steps. Both Linux and Windows also passed a two-process dedicated server test. The two dedicated tests used a speed denominator of 1 and two 16×16 wheat plots. With the rain settled and random tick speed set to 4,096, one stepped tick advanced 170 exposed plants on each host. Under glass, 24 advanced on Linux and 40 on Windows. Exact plot counts can vary between runs.

## Version 0.1.0 baseline

The following checks describe the original gameplay validation.

### Live worlds

Disposable dedicated servers ran on two Linux hosts and one Windows host. The dedicated server tests used level seed 404, standard world generation and the real weather, biome, block and random tick systems. The harness temporarily holds fixture chunks in simulation so these headless tests can run without a player. The mod itself never requests tickets.

The weather test set the speed denominator to 1. It let rain settle, checked the weather with a predicate and used one frozen step with `random_tick_speed` set to 4,096. This gives roughly one random selection per plant on average. Plants can receive multiple selections or none at all. Each plot held 256 plants. Counts below pool all three servers and include normal growth.

| Wheat condition | Plants that advanced | Plants sampled |
| --- | ---: | ---: |
| Exposed rain, two plots per host | 968 | 1,536 |
| Glass roof | 118 | 768 |
| Desert | 116 | 768 |
| Snowy plains | 128 | 768 |
| Clear after waiting for rain to fade | 122 | 768 |
| Zero random tick speed, two steps | 0 | 768 |
| Frozen with random ticks enabled | 0 | 768 |
| Already mature | 0 | 768 |

The harness also required a successful config reload, an unchanged gamerule, proof that the fixture chunk actually unloaded and proof that it reloaded. After re-entry, 509 of 768 carrots advanced on one rainy step.

### Plant checks

- In the speed-1 rain plots, 484 potatoes, 477 carrots and 407 beetroot plants advanced out of 768 each. Of 768 torchflower seedlings, 356 advanced. A separate 768 plants at their last stage yielded 368 flowers. Pumpkin stems retained ordinary growth, with 133 advances.
- The three servers produced 501 new bamboo stalks from 768 shoots. With only the bamboo denominator increased to 100, 242 of 768 shoots grew. Both trials accounted for every shoot as either a remaining shoot or a new stalk.
- Of 768 established bamboo stalks, 229 grew in one step. Of 384 new sugar cane columns, 154 reached a second block over 15 steps. The tests check for ordinary rates and catch large unintended bonuses.
- An isolated stage-1 oak became a tree on each server. The separate nighttime nursery constrained headroom near the build ceiling, so every standard sapling type could be counted at stage 0 or stage 1 without neighboring trees taking over the plot. Between 477 and 515 of the 768 seedlings of each species reached stage 1.

One earlier plant run froze the world about a second after the weather command and advanced only 29 of 256 beetroot plants. It lacked a weather predicate and failed the growth check. All three plant runs reported above confirmed rain before measuring.

### Speed comparison

Four independently reset 256-plant wheat plots per setting per host were compared with matching glass-covered plots. The reference used the same runtime with the master switch off and zero active watches. Each count is the number of plants that advanced at least once in a single step at random tick speed 4,096.

| Configuration | Exposed, out of 3,072 | Sheltered, out of 3,072 |
| --- | ---: | ---: |
| Master off | 486 (15.8%) | 449 (14.6%) |
| Default speed 3 | 1,063 (34.6%) | 458 (14.9%) |
| Individual speed 10 | 628 (20.4%) | 451 (14.7%) |

The world seed was fixed. Minecraft's individual selections and the mod's random stream were free to vary. Linux A used the same four reset plots and single steps in an earlier harness without the explicit weather, loaded-chunk or game time checks. An early run on Linux B left both first plots unchanged. Another run missed the chunk readiness signal and advanced 11 ticks in the first measurement with the mod disabled. Both runs failed validation and are excluded. The current driver spaces out setup commands and requires four consecutive one-tick game time intervals.

### Integrated clients

Each client loaded its own integrated server with a superflat world and seed 404. In rain, the harness planted age-6 wheat in adjacent exposed and sheltered plots, stepped once at random tick speed 4,096 and measured the remaining age-6 plants on copies of the plots. The client resumed play at speed 1 for a few ticks before counting, so these scores can include some ordinary tick activity. Use the frozen server trials for rate comparisons. The screenshot saved by the scenario shows the **unchanged** counts. The table converts them to **plants that matured out of 256**. A server-set block marker required the exposed plot to outperform the glass-covered plot. The tests then changed the settings through the authenticated local test API, checked watch registration and measured growth again in the same world.

| Client | Default, exposed | Default, covered | Disabled | Re-enabled at 1 | Repeated at 1 | Changed to 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Linux A | 120 | 50 | 36 | 173 | — | 37 |
| Linux B | 105 | 58 | 49 | 167 | 162 | 33 |
| Windows | 108 | 50 | 34 | 156 | 165 | 42 |

Linux A passed the 91-check version. The other two passed the 122-check version, including weather predicates, extra settling time and a second measured step at speed 1. Strict log and input checks were enabled. The log exceptions are for offline account and Realms calls. Screenshots passed a pixel sanity check. No traps, quarantines or dropped commands were reported.

During test development, a shorter reload sequence on Linux B produced only 40 advances after re-enabling at 1. The assertion correctly failed. The repeated measurements above passed after separating setup, weather checks and measurement. The cause of that first transition was not isolated, so these results establish behavior after settling, without a guarantee about the first frame after a config change. The built-in settings screen was not manually exercised.

### Timing

On one Windows host the test compared the master switch off with the default setting in both orders. Each job grew 1,024 wheat plants in rain at random tick speed 64, resetting the field before each of six 160-tick sprints. The first two sprints warmed up the JVM. The harness checked game time deltas and plant counts for each sprint. The measurements below are Minecraft's reported milliseconds per tick for the remaining four sprints.

| Configuration | First pair | Reverse pair | Median |
| --- | --- | --- | ---: |
| Disabled | 0.21, 0.19, 0.17, 0.20 | 0.20, 0.18, 0.17, 0.21 | 0.195 |
| Default | 0.64, 0.69, 0.85, 0.38 | 0.45, 0.75, 0.40, 0.40 | 0.545 |

These are whole-server timings on a shared machine, including vanilla work, the extra growth and block updates. They cannot isolate the cost of the event handler or predict the impact on an individual world. An earlier Linux run was excluded from this timing comparison because in one warm-up the clock read arrived after only 53 ticks.

### Modeled behavior and tool checks

- All 15 Blood tests passed, covering the pure rules, configuration and Marrow SimHost integration. All 15 also passed separate optimized native runs with allocation guards, AddressSanitizer (ASan) and the undefined behavior sanitizer (UBSan).
- A Blood VM fuzz run exercised 4,096 speed and skip cases. A separate native property test drove 2,048 seeded event sequences through SimHost. Both seeded tests also passed 2,048 cases each under ASan. The event test generated combinations of rain, snow, cover, maturity, stale event data, chunk presence, config changes and unrelated namespaces.
- SimHost recorded exactly one native growth operation for a permitted tree or shoot. Missing neighboring chunks, blocked shoots, stale crop events and missing plant metadata were tested directly in the model. Minecraft supplied the real growth outcomes in the live tests.
- Fleet's generic fuzzer completed 64 runs of 64 steps per host with seed 404 and fault rate 0.10. It reported zero traps and violations. It also reported zero custom block targets. The targeted tests and real worlds cover the random tick handler.
- Blood check and lint, Marrow name resolution, strict wiring, sandbox checks, tests, pack, native fuse and artifact inspection passed. The ten package members matched their source files. The archive SHA-256 was `e7a092d96e912a81bcec9cc7b06ccfad2bea4d9e621d296e38951f7608760bed`. Fusing an unpacked package and fusing the source separately produced byte-identical Linux builds. The mod contributes no assets.

### Reproduce

Use a Marrow 0.3.25 installation with its SDK and runtime library selected, Blood 0.0.26 and a compatible native compiler. Run the [build commands](../README.md#build-and-install), then the commands below from the repository root. Store build outputs and logs outside the source tree.

```sh
work=$(mktemp -d)
marrow check . --names --strict-wiring
marrow check . --blood --sandbox --strict-wiring --check-textures --db "$work/check"
marrow test . --db "$work/tests"
# Marrow owns the staged workspace. Query its store from outside the mod.
(
  cd "$work"
  blood check --db "$work/tests" --read-only-store crops_love_rain
  blood lint --db "$work/tests" --read-only-store crops_love_rain
  blood test --db "$work/tests" --read-only-store crops_love_rain
)
marrow test . --db "$work/tests" --engine vm --fuzz 4096 -k 'disabled, certain'
marrow test . --db "$work/tests" --engine native --seeds 404:2048 -k 'random event sequences'
marrow e2e --validate --strict-input --scenario tests/rain.json.txt
```

Where the compiler has matching ASan and UBSan runtimes, the additional native checks are reproducible from the same staged store.

```sh
(
  cd "$work"
  blood test --db "$work/tests" --read-only-store crops_love_rain --engine native --release --guard
  blood test --db "$work/tests" --read-only-store crops_love_rain --engine native --release --ubsan
  blood test --db "$work/tests" --read-only-store crops_love_rain --engine native --release --asan
  blood test --db "$work/tests" --read-only-store crops_love_rain --engine native --release --asan --seeds 404:2048
)
```

The optional [Fleet driver](../tests/fleet.py.txt) uses Python's standard library and a configured `marrow-fleet` installation with disposable server config staging. Its `.txt` suffix and the [client scenario](../tests/rain.json.txt) keep test inputs compatible with Marrow's source sandbox. Both stay outside the runtime package. Set `FLEET_HOSTS` to the comma-separated IDs of authorized test hosts with runtime 0.3.25. Set `BENCH_HOST` to one of them for the timing pair. Each case needs a fresh output directory.

```sh
python3 tests/fleet.py.txt --hosts "$FLEET_HOSTS" --out "$work/worlds" \
  weather plants mixed columns nursery baseline default custom client fuzz
python3 tests/fleet.py.txt --hosts "$BENCH_HOST" --out "$work/first" timing-off timing
python3 tests/fleet.py.txt --hosts "$BENCH_HOST" --out "$work/second" timing timing-off
```

The driver rejects missing scores, unexpected counts, malformed console commands, mod warnings and missing success markers. Statistical limits are broad to accommodate different random selections. Test artifacts include generated world logs and a client screenshot and are deliberately kept out of source control.
