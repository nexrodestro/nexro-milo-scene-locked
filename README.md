# Scene-Locked: The Milo Animation Formula

[![make.fun competition](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.svg)](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![rank](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/nexrodestro/nexro-milo-scene-locked/rank.svg)](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![reward](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/nexrodestro/nexro-milo-scene-locked/reward.svg)](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)

Entry for the make.fun bounty
[Scene-Locked: The Milo Animation Formula](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d):
a program that writes the animation formula to `/output/entry.txt`.
One verbatim lock block (cat, lantern, palette, light) is pasted
unchanged into every prompt; only ACTION and CAMERA vary. The chain
names concrete settings (character sheet, ComfyUI Flux.1-dev
keyframes with seed/steps/CFG/IP-Adapter/Depth weights, Kling
image-to-video first+last frame, last-frame seeding, drift reject
rule, one LUT), the sound lock fixes rain/meow/piano/hum levels,
and six scenes run the full arc from the first rainy street to the
lantern's glow.

## Run

```sh
node main.ts
cat /output/entry.txt
```

Set `OUTPUT_DIR` to write somewhere other than `/output` (local
verification). The program checks the 1-1000 character gate and the
formula's section markers before writing.

## Verification

Anchor: `makefun anchor c9fd7f53d6a4cc10efb9f0612d7ca2b36e5f351b round 34635314`

Two local runs with `OUTPUT_DIR` overrides, byte-identical
(`cmp` clean): entry 996 characters, file 997 bytes with trailing
newline, SHA-256
`0c12f57f02c96b226c72399c426bc38ac7a2e0868d3f243d829d7189636d68a5`.
