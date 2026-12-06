# Transpose notes

What has been transposed so far, and what's still available. Transposed files are new MIDI files with only the note numbers shifted;
timing and velocity match the source. The source packs are untouched.

## 1. Already in every key (no transposing needed)

- **Niko:** the pack ships every idea in all 12 keys. Use the copy in `Niko_MIDI_Pack_/<Key folder>/` (same subfolder) instead of transposing.
  index.csv's `original` column gives the C major / A minor path.
- **Quin's Arpeggios and Chords:** exist in C, F, D, Bb and G. Only the other 7 keys would need transposing.

## 2. Transposed into kits

| Kit | File | From | Shift |
|---|---|---|---|
| 31 - Glossy Orbit - B Major | `Melody alt 2 - Guess - from F up 6.mid` | Guess_F_100.mid | up 6 |
| 31 - Glossy Orbit - B Major | `Pad idea - Serene - from G up 4.mid` | Ghosthack - UML2 - Adventurous Melody - Serene - Gmaj 110BPM.mid | up 4 |
| 32 - Vista Bloom - B Major | `Bass - UMC2 Bassline Dsharp 20 - from Gb up 5.mid` | Ghosthack Bassline D# 20.mid | up 5 |
| 32 - Vista Bloom - B Major | `Melody alt - Special - from Ab up 3.mid` | Special_Ab_100.mid | up 3 |
| 32 - Vista Bloom - B Major | `Melody alt 2 - Offering - from E up 7.mid` | Offering_E_100.mid | up 7 |
| 33 - Aero Lounge - Db Major | `Melody - UMC1 Melody Dsharp 2 - from Eb up 10.mid` | Ghosthack Melody D# 2.mid | up 10 |
| 33 - Aero Lounge - Db Major | `Melody alt - Always - from Bb up 3.mid` | Always_Bb_100.mid | up 3 |
| 33 - Aero Lounge - Db Major | `Pad idea - Tepid - from C up 1.mid` | Tepid_C_100.mid | up 1 |
| 34 - Bubble Shield - Db Major | `Melody - Against - from F up 8.mid` | Against_F_160.mid | up 8 |
| 34 - Bubble Shield - Db Major | `Pad idea - Warm Love - from Bb up 3.mid` | Ghosthack - UML2 - Happy Melody - Warm Love - A#maj.mid | up 3 |
| 35 - Hydro Grove II - E Major | `Arp - Salt Lake - from Ab up 8.mid` | Ghosthack - UML2 - Arp - Salt Lake - G#Maj.mid | up 8 |
| 35 - Hydro Grove II - E Major | `Melody - Epilogue - from Bb up 6.mid` | Epilogue_Bb_140.mid | up 6 |
| 35 - Hydro Grove II - E Major | `Melody alt - Atom - from Eb up 1.mid` | Atom_Eb_150.mid | up 1 |
| 35 - Hydro Grove II - E Major | `Melody alt 2 - Aria - from A up 7.mid` | Aria_A_150.mid | up 7 |
| 36 - Hydro Grove III - E Major | `Arp - Autum Joy - from G up 9.mid` | Ghosthack - UML2 - Arp - Autum Joy - Gmaj.mid | up 9 |
| 36 - Hydro Grove III - E Major | `Melody - Helpful - from C up 4.mid` | Helpful_C_100.mid | up 4 |
| 36 - Hydro Grove III - E Major | `Melody alt - Journey - from Ab up 8.mid` | Journey_Ab_100.mid | up 8 |
| 37 - Bubble Pop II - Gb Major | `Arp - Sweet Dream - from E up 2.mid` | Ghosthack - UML2 - Arp - Sweet Dream - Emaj.mid | up 2 |
| 37 - Bubble Pop II - Gb Major | `Pad idea - Praise - from A down 3.mid` | Praise_A_160.mid | down 3 |
| 38 - Startup Chime II - Gb Major | `Arp - Little Bit Of Magick - from E up 2.mid` | Ghosthack - UML2 - Arp - Little Bit Of Magick - Emaj.mid | up 2 |
| 38 - Startup Chime II - Gb Major | `Melody - Fair - from Eb up 15.mid` | Fair_Eb_125.mid | up 15 |
| 38 - Startup Chime II - Gb Major | `Melody alt - Oracle - from Ab up 10.mid` | Oracle_Ab_125.mid | up 10 |
| 39 - Leaf Gloss II - Bb Major | `Arp - Happy Times Arp 3 - from A up 1.mid` | Arp 3.mid | up 1 |
| 39 - Leaf Gloss II - Bb Major | `Melody - Summer - from Db up 9.mid` | Summer_Db_125.mid | up 9 |
| 39 - Leaf Gloss II - Bb Major | `Melody alt - Found - from G up 3.mid` | Found_G_125.mid | up 3 |
| 39 - Leaf Gloss II - Bb Major | `Melody alt 2 - April - from Gb up 4.mid` | April_Gb_125.mid | up 4 |

## 3. Still available to transpose

Strong parts (Aero score 72 or higher) not used in any kit, with the kit they fit best after shifting:

| Part | Source | Role | Aero score | Best kit | Shift up | Fit |
|---|---|---|---|---|---|---|
| Honesty_Gb_125.mid | Unison | Melody | 80.1 | 27 - Hydro Grove - E Major | +10 | 0.92 |
| Ghosthack - UML2 - Arp - Afterworld - Dmaj 110BPM.mid | GH Melodic Lib 2 | Arp | 75.0 | 21 - Leaf Gloss - Bb Major | +8 | 0.91 |
| Ghosthack - UML2 - Arp - Epic Lead - Gmaj 130BPM.mid | GH Melodic Lib 2 | Arp | 73.3 | 27 - Hydro Grove - E Major | +9 | 0.90 |

Note: fits against Hydro Grove (kits 27, 35, 36) run high for nearly anything in key, because those chords contain 6 of the 7 scale notes.

## 4. Generated basses

Every kit has a Roots track (one root per chord, C1-B1, derived from its chord files). These kits have no library bass line that fits, so Roots is their only bass:

- 08 - Tidepool - G Major: E B C A E B C A
- 24 - Startup Chime - Gb Major: Gb B Bb B
- 25 - Fresh Install - A Major: C# D A B C# D A B
- 27 - Hydro Grove - E Major: F# A C# E
- 29 - Halo Pool - E Major: C# B A E F# E A
- 31 - Glossy Orbit - B Major: B E G# F# E
- 35 - Hydro Grove II - E Major: F# A C# E
- 36 - Hydro Grove III - E Major: F# A C# E
- 38 - Startup Chime II - Gb Major: Gb B Bb B
- 40 - Night Aquarium - E Minor: E G A E G A B
- 41 - Rain on Glass - F Minor: F Eb Db Bb F Eb Db Bb
- 42 - Blue Hour - F sharp Minor: F# D E B F# D E B
- 43 - Moonlit Lagoon - G Minor: Eb F G F Eb F G C
- 44 - Deep Reef - Eb Minor: Eb Bb B Db Eb Bb B Db
- 45 - Silent Snow - A Minor: F C G A F C G A
- 48 - Starfield - E Minor: G E C D G E C D

## 5. Notes for later

- To move a kit to another key: transpose every file by the same amount. For Niko-sourced parts you can use the pack's own copy in the new key instead.
- The set-aside kits 12 and 13 could be rescued: re-time kit 13's chords to 2 beats per chord and drop its melody; keep kit 12's chords and arp and write a new topline.
