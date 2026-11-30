# Recorded sounds: credits and licenses

Every recording in this folder is released under **CC0 1.0** (a public-domain dedication:
https://creativecommons.org/publicdomain/zero/1.0/). No credit is legally required, but these people gave their work
away and deserve thanks. Licenses were checked on 2026-11-28 with GitHub's license detection (`CC0-1.0`) and the
FreePats readme.

The files here are edited versions of the originals. For each sound, the close and overhead mics were mixed to stereo, the start trimmed to the attack, the tail faded, held notes looped, and the result encoded to AAC (.m4a, 256 kbps stereo / 160 kbps mono). The converter scripts live in `tools/samples/`.

| Sounds in the game | Files | Source (CC0) |
|---|---|---|
| Kick, snare, side-stick, hi-hats, ride, crash, tom | `kick_*`, `kick_soft_*`, `snare_*`, `snare_soft_*`, `rim_*`, `hat_*`, `hat_soft_*`, `ohat_*`, `ride_*`, `ride_soft_*`, `crash_*`, `tom_*` | **Big Rusty Drums** by Karoryfer Samples: https://github.com/sfzinstruments/karoryfer.big-rusty-drums |
| Woodblock (the game playing a rhythm for you) | `wood_*`, `woodLo_*` | **Virtuosity Drums** by Versilian Studios and Karoryfer Samples: https://github.com/sfzinstruments/virtuosity_drums |
| Hand claps, shaker, tambourine, cowbell, claves (metronome), FM electric piano, vibraphone, glockenspiel | `clap_*`, `shaker_*`, `tamb_*`, `cowbell_*`, `claves_*`, `ep_*`, `vibes_*`, `glock_*` | **VCSL (Versilian Community Sample Library)** by Versilian Studios: https://github.com/sgossner/VCSL |
| Trumpet, tenor trombone | `trumpet_*`, `trombone_*` | **VSCO 2 Community Edition** by Versilian Studios: https://github.com/sgossner/VSCO-2-CE |
| Clean electric guitar | `guitar_*` | **FSBS Clean Electric Guitar** by FreePats: https://github.com/freepats/electric-guitar-FSBS-clean |
| Muted guitar "chuck" (tap sound) | `chuck_*` | **Emilyguitar** by Karoryfer Samples: https://github.com/sfzinstruments/karoryfer.emilyguitar |
| Finger bass (5-string hollowbody) | `bass_*` | **Black And Blue Basses** by Karoryfer Samples: https://github.com/sfzinstruments/karoryfer.black-and-blue-basses |
| Drawbar organ | `organ_*` | **Drawbar Organ Emulation** by Roberto (FreePats), recorded from setBfree: https://freepats.zenvoid.org/Organ/electric-organ.html |

Pitch notes: the bass files are labelled an octave above the sound (written bass pitch), and the vibraphone,
trumpet and trombone files an octave below. `manifest.json` uses the real pitches. The pitch of every note was
checked with automatic pitch detection.

Still synthesized (no CC0 recording found or wanted): choir, drone, theremin, whale song, sub boom, sonar
blips, reed, and all stings except their drum hits.
