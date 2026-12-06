# Frutiger Aero Kits

MIDI construction kits and a filtered library for a Frutiger Aero project. Everything was copied from your packs in
`~/Music/Midis`, and nothing in those packs was changed.

- **Aero Preview Template.als**: a Live 12 set ready for the app's MIDI out. It has nine lane tracks on the IAC bus, one channel each, and every effect control already mapped (see the app repository's README).
- **The preview app, the scripts that built everything and the Claude project rules** are in the app repository `midi-kit-preview` (git). Its **Build and Open Aero Preview.command** builds `build/Aero Preview.html` from this folder.

- **Kits/**: 45 key-matched kits (chords, bass, arp and melody). Most files are exact copies in their original key. The exceptions:
  - 26 parts (in kits 31-39, including one replacement bass) are **transposed** new files. Their filenames say so, e.g. `Melody - Epilogue - from Bb up 6.mid`.
  - Every kit has a **Roots** track (`Bass roots.mid`, `B part - Bass roots.mid`, `Bridge - Bass roots.mid`): one note per chord, the chord's root, derived from the kit's own chord file. 16 kits have no library bass line that fits, so Roots is their only bass.
- **Library/**: 496 single clips sorted by role, then by key.
- **Extras - Liquid DnB 160-178 BPM/**: 29 bright clips at drum & bass tempos.
- **_Set aside/**: 124 files I took out after a review pass, kept so nothing is lost. See "What was set aside" below. Delete the folder whenever you like.
- **index.csv**: every file, with its source path, key, BPM, progression, Aero score, fit and notes.
- **TRANSPOSE_NOTES.md**: what was transposed, and what's still available to transpose.
- **SONG_STRUCTURES.md** and **arrangements.json**: 12 orchestration templates; each kit gets 2-4 recommended plus up to 6 more variations (2.6-4.8 min), with Gantt views and General MIDI preview. Interactive version: https://claude.ai/artifact/PgJRiTHojCmdoHp8NjZkLf

---

## What "Frutiger Aero" means here

The sound people connect with it is soft, calm, glossy and optimistic, mostly mid-tempo synth music with bell, glass and pad tones,
lush 7th chords, simple bright major-key hooks and plucked arpeggios. This pull turned that into rules:

| Part | What scored well | What scored badly |
|---|---|---|
| Chords | Major key; maj7 / maj9 / add9 / sus2 / 6-9 / maj7#11 voicings; mostly diatonic | Minor loops heavy on b3/b6/b7; dim, aug, 7b9; trap or dark names |
| Arps | Plucky 8ths/16ths, short notes, single-line, upper register, wide range | Low, muddy or chordal patterns |
| Bass | Simple and root-following, steady, pentatonic or diatonic | Acid rolls, growls, chromatic lines |
| Melodies | Pentatonic or stepwise, few big leaps, upper register, not over-syncopated | Dark-degree minor lines, busy riffs |

Tempo target: 90-130 BPM. A few kits run faster (see the table).

## The kits

Drag a kit folder into Ableton's Session View to get one track per file. Every kit is in a major key, and every file in a kit is in that key.

**Reading the chord labels.** Chord filenames carry the progression in Nashville numbers relative to the kit's major key. The labels come
from automatic analysis, so treat them as a guide, not a lead sheet.

| Label | Meaning |
|---|---|
| `4maj9`, `2m7`, `5dom9`, `1add9`, `6sus2` | Chord on that scale degree, with that quality (`dom` = dominant 7th family) |
| `4on1` | Inversion or slash chord: the 4 chord with scale degree 1 in the bass (in G: C/G) |
| `6no3` | The 3rd is missing (power-chord or open voicing), so the chord isn't major or minor |
| `add6`, `add6add9` | 6 and 6/9 chords |
| `5dom11sus` | 11 chord with no 3rd |
| `3maj`, `6maj` | Major chord on a degree that's normally minor (borrowed or secondary dominant) |
| `sharp11` (in filenames) | #11 |
| `etc` | The progression is longer than 12 chords. The full label is in index.csv |

| # | Kit | Key | Progression | Tempo (BPM) | Parts | Built from |
|---|---|---|---|---|---|---|
| 01 | Glass Sky | C Major | `4no3 5sus2 5no3 4 4no3 5sus2 5no3 6no3 5sus2 5no3 6sus4 6no3 1no3` | not stated, try 100-120 | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Ghosthack Construction Kit "Playfull" |
| 02 | Aqua Bubble | A Major | `3mon5 5no3 5dom7no3 2mon4 4no3 4sus2 3mon5 5no3 5sus2 6no3` | not stated, try 100-120 | Roots, Bass, Arp, Melody, + B part, bridge, sparkle, gliss | Ghosthack Construction Kit "In Hope" |
| 03 | Crystal Lagoon | A Major | `1on5 4on6 6no3 6m 6no3 5 5no3` | 100 | Roots, Bass, Arp x2, Melody x2, + counter, B part, bridge, sparkle, gliss | Ghosthack Construction Kit "Happy Times" |
| 04 | Vista Morning | F Major | `1 6m 4 5` | not stated, try 100-120 | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Ghosthack Construction Kit "Ray of Light" |
| 05 | Bokeh Garden | F Major | `1maj9 5add6on7 2sus4 1maj9 5add6add4on7 5add6on7 7m 6m9 6m11 5maj7 6m9 6m13on7 7m 7no3` | 122 | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle | Ghosthack Construction Kit "Summertime" |
| 06 | Aurora Glass | G Major | `1add9 1add6add9 6no3 1add6add9 1sus2 1add6add9 6madd4 6m7on1 1sus2 3no3 3m 3no3 3madd9 3no3 3m 3no3 3m 3madd9` | 90 | Roots, Bass, Arp, Melody, Pad idea, + B part, bridge, sparkle, gliss | Ghosthack Construction Kit "Cheerful" |
| 07 | Dewdrop | C Major | `6no3 4no3 5no3 1no3` | not stated, try 100-120 | Roots, Bass, Arp, Melody x3, + counter, B part, bridge, sparkle, gliss | Ghosthack Construction Kit "All is Well" |
| 08 | Tidepool | G Major | `6mon1 3m 4on1 2m` | 122 | no library bass, Roots, Arp x2, Melody x2, + counter, B part, bridge, sparkle, gliss | Ghosthack Construction Kit "Compassion" |
| 10 | Koi Pond | D Major | `2m7on1 2m 2dom7sus4 4no3 6m7 4on6 6m7 6dom9no3 4add9 3m 5no3 6sus2 7no3 5dom11sus 6m7 4maj9no3 5dom7 5dom9no3` | not stated, try 100-120 | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Ghosthack Construction Kit "Dreamscape" |
| 11 | Skylight | A Major | `6mon1 1sus2 5no3 6dom7sus4 2mon6 6m 1no3` | not stated, try 100-120 | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Ghosthack Construction Kit "Joyful Dreams" |
| 14 | Green Hills | Eb Major | `1maj7no3 1on3 1maj7 1maj9 2dom7sus4` | 140 (tempo marker in the files) | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("D# 2" files) |
| 15 | Sunbeam Atrium | Gb Major | `1on5 3mon5 1on5 2mon6 4on6 1 1sus2 5dom7no3 5no3 5dom7no3` | 140 (tempo marker in the files) | Roots, Bass, Arp, Melody x2, + counter, B part, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("F# 18" files) |
| 16 | Cloud Sync | G Major | `1 1maj7on7 6m7 1on5 5add6on2 3mon7 5add6on2 1 1maj7on7 6m7 1on5 3mon7 5 7m7 1` | 122 | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("G 20" files) |
| 17 | Liquid Chrome | F Major | `1maj7 1 6m 5on7 1maj7 7sus4 3no3 6sus4 6m` | 140 | Roots, Bass, Arp, Melody x2, + B part, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("F 2" files) |
| 18 | Glass Orb | G Major | `6m7on1 6mon3 4on1 5 6m7on1 6mon3 2sus4 1on3` | 122 | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("G 7" files) |
| 19 | Seafoam | Eb Major | `5dom7sus4 1on5 5sus4 1add4on5 1on5 1on3 5dom7sus4 5no3 3m7on5 2m11on5 1on5 1on3` | 140 (tempo marker in the files) | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("D# 18" files) |
| 20 | Breeze | Eb Major | `5add9 6m7 4maj7 1add9` | 122 | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Unison "Eb Major Prog 01 (Vadd9-vim7-IVmaj7-Iadd9)", parts matched |
| 21 | Leaf Gloss | Bb Major | `4maj9no3 2m9 1add9 6m11` | 100 | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Unison "Bb Major Prog 01 (IVmaj7sus-iim9-Iadd9-vim7add11)", parts matched |
| 22 | Clear Horizon | Bb Major | `1add9 5 2m7 4maj7` | 122 | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Unison "Bb Major Prog 04 (Iadd9-V-iim7-IVmaj7)", parts matched |
| 23 | Bubble Pop | Gb Major | `4maj7#11 1maj9 4maj7#11 1maj9 1maj7` | 100-120 (parts differ) | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Unison "Gb Major Prog 01 (IVmaj7#11-Imaj9-IVmaj7#11-Imaj9-Imaj7)", parts matched |
| 24 | Startup Chime | Gb Major | `1maj13 4maj9 3m7 4maj9` | 122 | no library bass, Roots, Arp, Melody x2, + B part, bridge, sparkle, gliss | Unison "Gb Major Prog 03 (Imaj13-IVmaj9#11-iiim7-IVmaj9)", parts matched |
| 25 | Fresh Install | A Major | `3madd4 4add9 1sus2 2m9 3m 4add9 1add9 2madd9` | not stated, try 100-120 | no library bass, Roots, Arp, Melody x2, + counter, B part, sparkle, gliss | Niko "Pop Emotional Chords 12 Em-F-C-Dm", parts matched |
| 26 | Wallpaper Dream | Eb Major | `1sus2 5add4 6madd9 4add9 1sus2 5add4 1sus2 5add4 6madd9 4 6m7on1 5add9` | 120-122 (parts differ) | Roots, Bass, Arp, Melody x2, + counter, B part, sparkle, gliss | Niko "Pop Emotional Chords 3 C-G-Am-F-C-G", parts matched |
| 27 | Hydro Grove | E Major | `2m11 4maj9 6m11 1maj9` | 120-122 (parts differ) | no library bass, Roots, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Niko "Lofi Dm11-FMaj9(b5)-Am11-CMaj9", parts matched |
| 28 | Prism Rain | G Major | `4add9 5dom11 6m 1add9 4add9 5add4 6madd4 5add4on7 1add9` | not stated, try 100-120 | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Niko "Skywalking F(add2)-G(add2)-Am-C(add2)", parts matched |
| 29 | Halo Pool | E Major | `6m9 5add4 4sus2#11 4sus2 1maj7no3 2m13 1maj7on3 4sus2#11` | not stated, try 100-120 | no library bass, Roots, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Niko "Ambient Am9(no3)-G(add4)-Fsus2(#11)-Fsus2-CMaj7(no3)", parts matched |
| 30 | Morning Dew | Ab Major | `4maj9 3m7 2m7 1maj7` | 115-120 (parts differ) | Roots, Bass, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Niko "Soulful FMaj9-Em7-Dm7-CMaj7", parts matched |
| 31 | Glossy Orbit | B Major | `1maj7 4maj7 6m7 5add9 4maj7` | 100-110 (parts differ) | no library bass, Roots, Arp, Melody x2, Pad idea, + counter, B part, bridge, sparkle, gliss (2 transposed) | Unison "B Major Prog 01 (Imaj7-IVmaj7-vim7-Vadd9-IVmaj7)", with transposed and matched parts |
| 32 | Vista Bloom | B Major | `4maj9 1add9 6m11 5add9` | 100 | Roots, Bass, Arp, Melody x3, + counter, B part, bridge, sparkle, gliss (3 transposed) | Unison "B Major Prog 02 (IVmaj9-Iadd9-vim7add11-Vadd9)", with transposed and matched parts |
| 33 | Aero Lounge | Db Major | `2m9 5dom9 1maj9 4maj7 2m7 5dom9 1maj9 6m7` | 100 | Roots, Bass, Arp, Melody x2, Pad idea, + counter, B part, sparkle, gliss (3 transposed) | Unison "Db Major Prog 03 (iim9-V9-Imaj9-IVmaj7-iim7-V9-Imaj9-vim7)", with transposed and matched parts |
| 34 | Bubble Shield | Db Major | `4maj7 3m7 4maj7 5dom11sus` | 160 | Roots, Bass, Arp, Melody, Pad idea, + counter, B part, bridge, sparkle, gliss (2 transposed) | Unison "Db Major Prog 02 (IVmaj7-iiim7-IVmaj7-V11)", with transposed and matched parts |
| 35 | Hydro Grove II | E Major | `2m11 4maj9 6m11 1maj9` | 140-150 (parts differ) | no library bass, Roots, Arp, Melody x3, + counter, B part, sparkle, gliss (4 transposed) | Chords and bass from kit 27 (Hydro Grove), with transposed arp and melodies on top |
| 36 | Hydro Grove III | E Major | `2m11 4maj9 6m11 1maj9` | 100 | no library bass, Roots, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss (3 transposed) | Chords and bass from kit 27 (Hydro Grove), with transposed arp and melodies on top |
| 37 | Bubble Pop II | Gb Major | `4maj7#11 1maj9 4maj7#11 1maj9 1maj7` | 100-160 (parts differ) | Roots, Bass, Arp, Melody, Pad idea, + counter, B part, bridge, sparkle, gliss (2 transposed) | Chords and bass from kit 23 (Bubble Pop), with transposed arp and melodies on top |
| 38 | Startup Chime II | Gb Major | `1maj13 4maj9 3m7 4maj9` | 125 | no library bass, Roots, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss (3 transposed) | Chords and bass from kit 24 (Startup Chime), with transposed arp and melodies on top |
| 39 | Leaf Gloss II | Bb Major | `4maj9no3 2m9 1add9 6m11` | 125 | Roots, Bass, Arp, Melody x3, + counter, B part, bridge, sparkle, gliss (4 transposed) | Chords and bass from kit 21 (Leaf Gloss), with transposed arp and melodies on top |
| 40 | Night Aquarium | E Minor | `1m9 b3maj9 4no3 4sus2 1m9 b3maj9 4sus2 5add4` | 96 suggested (slower suits the minor kits) | no library bass, Roots, Arp, Melody x2, + counter, B part, bridge, sparkle | Niko "A Peaceful Journey Em9-GMaj9-Am5-Am(add2)", parts matched |
| 41 | Rain on Glass | F Minor | `1m b7add9 b6add9 4madd9 1madd9 b7add9 b6add9 4m` | 96 suggested (slower suits the minor kits) | no library bass, Roots, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Niko "Emotional Chords 25 Fm-Eb-Db-Bbm", parts matched |
| 42 | Blue Hour | F sharp Minor | `1sus2 b6maj7no3 b7add9 4sus4 1madd9 b6maj7no3 b7add9 4add9` | 96 suggested (slower suits the minor kits) | no library bass, Roots, Arp, Melody x2, + B part, bridge, sparkle | Niko "Chords 51", parts matched |
| 43 | Moonlit Lagoon | G Minor | `b6add9 b7add9 1m b7 b6add9 b7 1m7 4m7` | 96 suggested (slower suits the minor kits) | no library bass, Roots, Arp, Melody x2, + B part, bridge, sparkle, gliss | Niko "Dreams Again Eb(add2)-F(add2)-Gm-Gm-F", parts matched |
| 44 | Deep Reef | Eb Minor | `1m9 5add4 b6maj9 b7add9 1madd9 5add4 b6maj9 b7add9` | 96 suggested (slower suits the minor kits) | no library bass, Roots, Arp, Melody, + B part, bridge, sparkle, gliss | Niko "Pop Emotional Chords 20 Ebm-Bb-Cb-Db", parts matched |
| 45 | Silent Snow | A Minor | `b6add9 b3add9 b7add9 1madd9 b6add9 b3sus2 b7add9 1madd9` | 96 suggested (slower suits the minor kits) | no library bass, Roots, Arp, Melody x2, + counter, B part, bridge, sparkle, gliss | Niko "Pop Emotional Chords 13 F-C-G-Am", parts matched |
| 46 | Midnight Bubble | E Minor | `1m b3onb7 1m11 b3onb7 1sus4 b7add9on2 b3sus2 1m7 b3 b3sus2` | 96 suggested (slower suits the minor kits) | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("E 13" files) |
| 47 | Aurora Night | F sharp Minor | `1m7onb3 5monb7 1m7 5m7onb7 1m7 5monb7 1m7onb3 b7` | 96 suggested (slower suits the minor kits) | Roots, Bass, Arp, Melody x2, + B part, bridge, sparkle, gliss | Matching set in Ghosthack Ultimate MIDI 2 ("F# 15" files) |
| 48 | Starfield | E Minor | `b3maj7 1m7 b6maj7 b7maj7` | 96 suggested (slower suits the minor kits) | no library bass, Roots, Arp, Melody x2, + B part, bridge, sparkle | Ghosthack Construction Kit "Jazzy 1_E Minor" chords, parts matched |

Kits 09, 12 and 13 were set aside (see below). Their numbers are left as gaps so earlier references still line up.

### Per-kit tips: octaves, loop lengths, bass style

Some source files are written in surprising registers or carry an extra half-beat or empty bar. These tips are worked out from the files themselves:

- **01 - Glass Sky - C Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Bass.mid` plays its own line rather than the chord roots (as written in the source kit)
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `FX - Quin sparkle - on 4.mid` has 7 empty bar(s) at the end: set its loop to 1 bars
- **02 - Aqua Bubble - A Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the bass or roots
  - `Bass.mid` is written above the chords: play it 1-2 octaves lower
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the bass or roots
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `Melody.mid` has a bass part under the tune (down to MIDI 33): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 3m from Bb down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **03 - Crystal Lagoon - A Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the bass or roots
  - `Melody.mid` has a bass part under the tune (down to MIDI 33): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 1 from Bb down 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **04 - Vista Morning - F Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bass.mid` plays its own line rather than the chord roots (as written in the source kit)
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 34): delete the low notes if you use the kit's bass
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `Melody.mid` has a bass part under the tune (down to MIDI 34): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **05 - Bokeh Garden - F Major**
  - `Bass.mid` plays its own line rather than the chord roots (as written in the source kit)
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `FX - Quin sparkle - on 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **06 - Aurora Glass - G Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Bass.mid` is written above the chords: play it 1-2 octaves lower
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `FX - Quin sparkle - on 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **07 - Dewdrop - C Major**
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Melody alt 2.mid` sits inside the chord range: try it an octave up
  - `Melody alt.mid` sits inside the chord range: try it an octave up
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 31): delete the low notes if you use the kit's bass
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `FX - Quin sparkle - on 6m.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **08 - Tidepool - G Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 31): delete the low notes if you use the bass or roots
  - `Melody alt.mid` sits inside the chord range: try it an octave up
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 6m.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **10 - Koi Pond - D Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `Melody alt.mid` sits inside the chord range: try it an octave up
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `FX - Quin sparkle - on 2m.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
  - `Melody.mid` runs 16.00 beats: set its loop to 4 bars
- **11 - Skylight - A Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 33): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the bass or roots
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 6m from Bb down 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **14 - Green Hills - Eb Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 39): delete the low notes if you use the bass or roots
  - `FX - Quin sparkle - on 1 from D up 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **15 - Sunbeam Atrium - Gb Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the bass or roots
  - `Bass.mid` plays its own line rather than the chord roots (as written in the source kit)
  - `Melody alt.mid` sits inside the chord range: try it an octave up
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 1 from F up 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **16 - Cloud Sync - G Major**
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **17 - Liquid Chrome - F Major**
  - `FX - Quin sparkle - on 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **18 - Glass Orb - G Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Bass.mid` plays its own line rather than the chord roots (as written in the source kit)
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Melody alt.mid` sits inside the chord range: try it an octave up
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the kit's bass
  - `B part - Melody.mid` runs 32.06 beats: set its loop to 8 bars
  - `FX - Quin sparkle - on 6m.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **19 - Seafoam - Eb Major**
  - `Arp.mid` has 0 empty bar(s) at the end: set its loop to 4 bars
  - `Bass.mid` has 0 empty bar(s) at the end: set its loop to 4 bars
  - `FX - Quin sparkle - on 5 from D up 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
  - `Melody.mid` has 0 empty bar(s) at the end: set its loop to 4 bars
- **20 - Breeze - Eb Major**
  - `Counter melody - over.mid` runs 32.06 beats: set its loop to 8 bars
  - `FX - Quin sparkle - on 5 from D up 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **21 - Leaf Gloss - Bb Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 39): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 39): delete the low notes if you use the bass or roots
  - `FX - Quin sparkle - on 4.mid` has 3 empty bar(s) at the end: set its loop to 1 bars
- **22 - Clear Horizon - Bb Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 39): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 34): delete the low notes if you use the bass or roots
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 39): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **23 - Bubble Pop - Gb Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the bass or roots
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the kit's bass
  - `Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 4 from F up 1.mid` has 7 empty bar(s) at the end: set its loop to 1 bars
- **24 - Startup Chime - Gb Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 30): delete the low notes if you use the bass or roots
  - `Melody alt.mid` sits inside the chord range: try it an octave up
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 34): delete the low notes if you use the kit's bass
  - `Melody.mid` sits inside the chord range: try it an octave up
  - `Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 1 from F up 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **25 - Fresh Install - A Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the bass or roots
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the kit's bass
  - `Melody.mid` has a bass part under the tune (down to MIDI 38): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 3m from Bb down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **26 - Wallpaper Dream - Eb Major**
  - `Melody alt.mid` sits inside the chord range: try it an octave up
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 32): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 1 from D up 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **27 - Hydro Grove - E Major**
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `FX - Quin sparkle - on 2m from F down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **28 - Prism Rain - G Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the bass or roots
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Melody alt.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the kit's bass
  - `FX - Quin sparkle - on 4.mid` has 7 empty bar(s) at the end: set its loop to 1 bars
- **29 - Halo Pool - E Major**
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `FX - Quin sparkle - on 6m from F down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **30 - Morning Dew - Ab Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 36): delete the low notes if you use the bass or roots
  - `Bass.mid` is a moving line that hits the chord root about 29% of the time: audition it, or swap in a root-note bass
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bridge - Melody.mid` has a bass part under the tune (down to MIDI 39): delete the low notes if you use the bass or roots
  - `Melody.mid` has a bass part under the tune (down to MIDI 37): delete the low notes if you use the kit's bass
  - `Bass.mid` runs 32.06 beats: set its loop to 8 bars
  - `FX - Quin sparkle - on 4 from G up 1.mid` has 7 empty bar(s) at the end: set its loop to 1 bars
  - `Melody.mid` runs 32.06 beats: set its loop to 8 bars
- **31 - Glossy Orbit - B Major**
  - `Bridge - Melody.mid` sits inside its chords' range: try it an octave up
  - `FX - Quin sparkle - on 1 from C down 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **32 - Vista Bloom - B Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `FX - Quin sparkle - on 4 from C down 1.mid` has 3 empty bar(s) at the end: set its loop to 1 bars
- **33 - Aero Lounge - Db Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `Bass.mid` runs 16.10 beats: set its loop to 4 bars
  - `FX - Quin sparkle - on 2m from C up 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **34 - Bubble Shield - Db Major**
  - `B part - Melody.mid` sits inside its chords' range: try it an octave up
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 37): delete the low notes if you use the bass or roots
  - `FX - Quin sparkle - on 4 from C up 1.mid` has 3 empty bar(s) at the end: set its loop to 1 bars
- **35 - Hydro Grove II - E Major**
  - `Melody alt - Atom - from Eb up 1.mid` sits inside the chord range: try it an octave up
  - `FX - Quin sparkle - on 2m from F down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **36 - Hydro Grove III - E Major**
  - `FX - Quin sparkle - on 2m from F down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **37 - Bubble Pop II - Gb Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the bass or roots
  - `FX - Quin sparkle - on 4 from F up 1.mid` has 7 empty bar(s) at the end: set its loop to 1 bars
- **38 - Startup Chime II - Gb Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 35): delete the low notes if you use the bass or roots
  - `FX - Quin sparkle - on 1 from F up 1.mid` has 2 empty bar(s) at the end: set its loop to 2 bars
- **39 - Leaf Gloss II - Bb Major**
  - `B part - Melody.mid` has a bass part under the tune (down to MIDI 39): delete the low notes if you use the bass or roots
  - `FX - Quin sparkle - on 4.mid` has 3 empty bar(s) at the end: set its loop to 1 bars
- **40 - Night Aquarium - E Minor**
  - `FX - Quin sparkle - on 1m.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **41 - Rain on Glass - F Minor**
  - `FX - Quin sparkle - on 1m from Em up 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **42 - Blue Hour - F sharp Minor**
  - `Melody alt - cleaned.mid` sits inside the chord range: try it an octave up
  - `FX - Quin sparkle - on 1m from Gm down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **43 - Moonlit Lagoon - G Minor**
  - `FX - Quin sparkle - on b6.mid` has 7 empty bar(s) at the end: set its loop to 1 bars
- **44 - Deep Reef - Eb Minor**
  - `FX - Quin sparkle - on 1m from Dm up 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **45 - Silent Snow - A Minor**
  - `FX - Quin sparkle - on b6.mid` has 7 empty bar(s) at the end: set its loop to 1 bars
- **46 - Midnight Bubble - E Minor**
  - `FX - Quin sparkle - on 1m.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **47 - Aurora Night - F sharp Minor**
  - `FX - Quin sparkle - on 1m from Gm down 1.mid` has 6 empty bar(s) at the end: set its loop to 2 bars
- **48 - Starfield - E Minor**
  - `FX - Quin sparkle - on b3.mid` has 6 empty bar(s) at the end: set its loop to 2 bars

Many Niko melody clips have a simple bass under the tune. Delete those low notes if you're using the kit's own bass.

## What's a straight copy and what isn't

Almost everything in the kits is a byte-for-byte copy of a file from your library. The exceptions are all labeled in their filenames and in index.csv:

| Kind | How many | What was done |
|---|---|---|
| Transposed | 26 | Library files with every note moved by the same number of semitones (`from X up N`); timing untouched |
| Straightened | 5 | Library files in triplets re-timed onto the straight grid (`- straightened`) |
| Quin effects | 86 | Built from Quin's arpeggio files: one pattern (sparkle) or its last bar (gliss), transposed where the key needed it, moved by octaves, snapped to 32nds |
| Roots tracks | 1220 | Derived from each kit's chord files: one note per chord, the chord's root. No library file holds these notes |

| Cleaned / edited | 44 | Library files with low bass-skeleton notes removed, overruns trimmed, a few held clashing notes shortened, or moved by an octave. The filename says `cleaned` and/or `up 12` / `down 12`; index.csv's `note` column lists every change |
| Voiced chords | 123 | Script re-voicings of a kit's chord files (see below). Same chords and attacks; the spread and the colour tones are chosen by the script |

| Rhythm chords | 968 | The kit's own chord notes re-played in a new rhythm (see below) |
| Aero arps | 129 | Generated by script from each section's chords (see below). No library file holds these notes |

Two kinds of file add notes of their own: the voiced chords (9ths, 7ths, sus2 in place of bare fifths) and the Aero arps, which are written from scratch on top of the chords. Everything else is library notes, moved or trimmed as listed. The preview page's drum groove is the one fully invented part, and it exists only in the page.

## Song building blocks in each kit

| File | What it is |
|---|---|
| `B part - Chords / Melody / Bass roots` | A contrasting section in the same key. Its first chord differs from the A loop's, and it leads back into A strongly (usually ending on 5 or 4). Chords come from Niko (already in the kit's key) or same-key Unison and Ghosthack progressions. The melody is matched to the B chords; the roots track is derived from them |
| `Bridge - Chords / Melody / Bass roots` | More contrast: starts away from 1, may borrow one or two chords from the minor (b3, b6, b7), and ends on 5, 4 or b7 so the final hook lands. 39 kits have one; where a kit has none, its B part stands in |
| `Counter melody - over` / `- under` | A second line for the A section. It fits the A chords, sits at least 4 semitones above or below the main melody, rarely starts on the same 16th as it, and has under 15% clashing intervals. `under` lines work as Logan Grimé-style underlicks |
| `FX - Quin sparkle - on X` | One-shot flourish from Quin's arpeggios on the loop's first chord, played once from beat 1. Put it on the downbeat where a section lands |
| `Gliss - Quin run - into the loop` | A one-bar file: an upward run on the loop's last chord. Put it in the bar before a new section |
| `Rhythm chords - ...`, `Rhythm voiced chords - ...` (and their `B part - ` / `Bridge - ` versions) | Rhythmic alternates for chord parts held as whole or half notes, at most two hits a bar (150 of the 160 Aero chord loops in the library are). Same chords and voicing as `Chords` or `Voiced chords`; only the rhythm changes. **pushed 3-3-2**: dotted-quarter hits on 1, the and-of-2 and 4 (the most common chord rhythm among your library's rhythmic loops), with the next chord pushed onto the and-of-4 when it changes on the bar line, unless the melody would rub. **offbeat stabs**: lower notes held, upper notes stabbed on the offbeat 8ths, accented on the and-of-2 and and-of-4. **gated 16ths**: a trance-gate pattern that restarts every bar. **delay stabs**: short hits on beats 1 and 3 and on every chord change, written to be played into a dotted-1/8 ping-pong delay (feedback about 35%) that fills in the rhythm; dry they sound sparse on purpose. Kits whose chords are already rhythmic or strummed don't get them |
| `Aero arp`, `B part - Aero arp`, `Bridge - Aero arp` | A generated arp for the section, written to the Frutiger Aero arp guidelines you collected: syncopated 16th-note plucks (no straight run of 16ths) on the 5th, 9th, 3rd and 7th, plus the 11th on minor chords; it rarely sits on the root. The line ripples up and back instead of running scales, leaps up an octave on the 9th, and has accented hits and soft ghost notes. The uneven groupings (7+7+2, 5+5+6, or a dotted 3+3+3+3+4 for bridges) restart every bar, so the line never drifts against the beat. It sits around MIDI 64-93 and never plays a semitone from a sounding melody note. Kits whose A section has no library arp use it as their Arp |
| `Voiced chords`, `B part - Voiced chords`, `Bridge - Voiced chords` | An alternate voicing of the section's chords, to A/B against the original. Same chord roots and the same attacks. The root (and the 5th where there's room) sits an octave above the Roots track. The 3rd, 7th and 9th, or sus2/sus4, are spread above it, with the smallest moves between chords and no semitone or minor-9th rubs inside the voicing. A 9th or 7th is only added when it's in the key and the melody isn't a semitone from it. The top note stays at or under the original chords' range and the melody's register, and any chord tone the melody leans on is kept. Where even a plain re-spread lowered the melody fit noticeably, no voiced file was made (index.csv lists the fit for each) |

Quin's arpeggios are one-chord effects, not running patterns, so they're used only as these one-shots. All of these files are fully in the kit's key except bridge chords, which borrow on purpose.

## How the kits were built

- **01-11: Ghosthack Construction Kits** that read as Aero (major key, bright). The original parts stay as composed, and some kits get an extra matched melody.
  Some of these basses deliberately play their own line rather than the chord roots. The tips above say which.
- **14-19: matching sets inside Ghosthack Ultimate MIDI Collection 2.** A Chords, Bassline, Arp and Melody file with the same key letter and number
  (e.g. `D# 2`) belong together.
- **20-30: progression first, then matched parts.** Each part was scored note by note against the chords sounding at that moment.
  - Basses were re-checked after review with a stricter test: it weights roots and 5ths, and the bass must fit better at its real position than shifted by a bar or two.
  - Basses that failed were replaced with better-fitting library basses (kits 21, 28 and 32) or left out (kits 24 and 27), where the Roots track carries the bass.
- **31-39: built with transposition.**
  - 31-34 are new kits in B and Db, the two keys that had none.
  - 35-39 reuse the chords of kits 21, 23, 24 and 27, with transposed arps and melodies on top. Their basses follow the same fixes as the kits they copy.
  - Transposed parts move by the smallest amount that lands in key. Some were then moved up an octave so the melody sits above the chords, and the filename shows the total (e.g. `up 13` = up 1 semitone plus an octave).
- **40-48: minor "night Aero" kits.** Same look, lower light: minor keys with lush voicings (m9, m11, maj7 and add9 on b3, b6 and b7), no diminished,
  augmented or 7b9 chords, and no dark or trap-named sources. Six start from Niko minor progressions (each in a different key family). Kit 46 takes its chords
  and bass, and kit 47 its chords and arp, from Ghosthack Ultimate MIDI 2 sets (`E 13`, `F# 15`); kit 48's chords come from Ghosthack's `Jazzy 1_E Minor` kit.
  - Their labels count from the **minor** tonic: `1m` is home, `b3`, `b6` and `b7` are the major chords that brighten it, `4m` and `5m` the minor ones.
  - **B parts** come from major-key progressions in the same notes, so they lean toward the relative major; eight of nine start on b3, b6 or b7.
    **Bridges** bring at least one chord the A loop lacks and end on 5m, 4 or b7, except kit 47's, which ends on b6 and steps back to 1m.
  - Every part is on the straight grid, and loop lengths line up (4, 8 or 16 bars against the chord loop).
  - **Bass:** only kits 46 and 47 keep a library bass line. In the others the library basses either failed the root test or, on review, played notes
    against the chords (40, 41, 44 and 48 were set aside), so the Roots track is the bass.
  - **Cleanup after review:** Niko and Ghosthack melodies carry a low bass skeleton under the tune. In these kits it was removed from every melody,
    counter, arp, B part and bridge line, and lines that sat inside the chords were moved up an octave. A few held notes that rubbed a semitone against the chord
    were shortened to an 8th. Filenames say `cleaned` and/or `up 12`; index.csv's `note` column lists each change.
  - **Two chord files were edited:** kit 41's Bb chord in bars 4 and 8 had a D natural although Niko's file name says Bbm, so the D became Db.
    Kit 47's chords were moved down an octave to sit with its B part and bridge.
  - Three kits are in E minor and two in F sharp minor, because that's where the Ghosthack sets live. The Niko-based kits could be rebuilt in any
    key, since Niko ships every idea in all 12.
  - Song plans for these kits default to 96 BPM where no tempo is stated, recommend **Float** instead of Drums first, and leave out Fake drop and Extended mix.
- **Limits of the matching.** On very dense chords, like Hydro Grove's `2m11 4maj9 6m11 1maj9`, almost any in-key part scores well. So the matched toplines
  in kits 27, 35 and 36 are suggestions to audition, not proof of a great fit.
- No part is used in more than two kits. The one exception: kits 35 and 36 deliberately reuse kit 27's chords, and kits 37-39 reuse their source kits' chords.

## What was set aside

`_Set aside/` keeps everything that came out after the review, mirroring the original folder layout. index.csv gives the reason for each file:

| Reason | Files |
|---|---|
| Replaced by a cleaned copy in the kit | 43 |
| Low power-chord riff with syncopated stabs (chords around MIDI 43, 86% without a third) reads as dubstep or riff-rock, not Aero | 13 |
| Bass followed its own progression instead of the chord roots (failed the stricter root-weighted bass check) | 9 |
| Too many notes outside the folder's key (19-77%) | 8 |
| Minor key at 140+ BPM, darker and faster than the Aero brief | 7 |
| Triplet rhythm clashed with the kit's straight 16th parts; a straightened copy is in the kit | 5 |
| Chords and arp use Eb/Bb while bass and melody use E/B naturals at the same time | 5 |
| Arp and melody imply different harmonic rhythms; bass F pedal clashes with the final A chord | 4 |
| Replaced in review: the B part did not lift into the relative major | 4 |
| Replaced in review: the bridge reused the A chords or overran its loop | 4 |
| Its loop length doesn't divide evenly into the chord loop, so it drifted out of phase | 2 |
| Replaced in review: the B part did not lift into the relative major (derived file) | 2 |
| Replaced in review: the bridge reused the A chords or overran its loop (derived file) | 2 |
| 7 of 27 notes fight the chord it plays over (Quin's arp shape doesn't match that chord's quality) | 2 |
| 3 of 26 notes fight the chord it plays over (Quin's arp shape doesn't match that chord's quality) | 1 |
| Written for Ghosthack Compassion's 'Chords 2', not the 'Chords Rythm' progression this kit uses (root only 14% of the time) | 1 |
| Augmented chord, lowest style score in the folder | 1 |
| A freely played piano phrase with no fixed grid, which drifted against the quantized parts | 1 |
| Plays D under the b3maj9 chord and G under the 4 and 5 chords (G against F# and D#); the Roots track carries the bass | 1 |
| Plays E (out of key, a tritone from the Bb root) in bars 4 and 8; the Roots track carries the bass | 1 |
| Replaced by an edited copy: bars 4 and 8 held D natural (Bb major) although the source names Bbm, and every part was written for Bbm | 1 |
| Only 5 semitones under the melody, crosses above it, and holds Bb against A | 1 |
| Plays B against the Bb chord and leaves out the root in bars 3 and 7; the Roots track carries the bass | 1 |
| Only 3 semitones under the melody, makes semitones with it and holds an out-of-key C | 1 |
| 140 BPM rock line that sits inside the chords, with 11 held semitone clashes | 1 |
| Replaced by a copy an octave lower: it sat at MIDI 64-80, above the arp and the B and bridge chords | 1 |
| Written for G-Am7-C-D: it plays A under the Em7 in bars 2 and 6; the Roots track carries the bass | 1 |
| 8 of 27 notes fight the chord it plays over (Quin's arp shape doesn't match that chord's quality) | 1 |

- **Kit 09 (Soft Gloss):** its chord part is a low, syncopated power-chord riff (around MIDI 43, 86% without a third, most hits off the beat), which reads as dubstep or riff-rock rather than Aero.
- **Kit 12 (Lens Flare):** the chords and arp use Eb and Bb while the bass and melody play E and B at the same moment.
- **Kit 13 (Water Ripple):** the arp and melody only work at different chord speeds, and the F bass pedal clashes with the final A chord.

## The library

| Folder | Role | Files |
|---|---|---|
| Extras - Liquid DnB 160-178 BPM | Arps | 1 |
| Extras - Liquid DnB 160-178 BPM | Chords | 6 |
| Extras - Liquid DnB 160-178 BPM | Full Ideas | 3 |
| Extras - Liquid DnB 160-178 BPM | Melodies | 19 |
| Library | Arps | 89 |
| Library | Bass | 45 |
| Library | Chords | 157 |
| Library | Full Ideas | 28 |
| Library | Melodies | 152 |
| Library | Voicings - single chords | 25 |

- Inside each role, files are grouped by **key family**: a major key and its relative minor share a folder, because they use the same notes.
  For example, `G Major - E Minor` clips work over the G-major kits.
- `Any key - Niko - C Major - A Minor copy` folders hold the C major / A minor versions. Every one also exists in the other 11 keys, in the same subfolder of
  `Niko_MIDI_Pack_/<Key folder>/`. The chord names in the filename change with the key, and in the Ab, Bb and Gb folders the pack also mangles
  `_DRY` into things like `_CmRY`, so search by the start of the name.
- `Voicings - single chords`: one-chord clips (maj9, add9, sus2 and similar). `Full Ideas`: chords and melody already combined in one clip.
- One Unison progression (`Bb Major Prog 02`) uses borrowed bVI and bVII chords on purpose.
- The DnB extras include some 160 BPM clips that are really half-time (country/reggae feel). Treat them as 80 BPM grooves.

## index.csv columns

| Column | What it holds |
|---|---|
| `location` | Path inside this folder |
| `section` | Which top-level folder the file is in |
| `kit` | Kit name, for kit files |
| `role` | Chords, Bass, Arp, Melody, Pad idea and so on |
| `key` | The file's key |
| `bpm` | From the filename, where it gives one |
| `source` | Which pack it came from |
| `original` | Path under ~/Music/Midis |
| `progression` | Chord labels in NNS |
| `aero_score` | 0-100, explained below |
| `fit_to_chords` | 0-1, kit files only |
| `how_chosen` | Copied, matched, transposed, straightened, built (Quin effects) or derived (Roots) |
| `note` | Warnings, and the reason for anything set aside |

**aero_score** is a musical score, plus or minus up to 15 points from the pack's own mood and genre words.
- The musical part covers major-key strength, chord colour, register, rhythm and pentatonic shape, following the rule table above.
- I checked the musical part against the Ghosthack Construction Kits before adding any name points: it ranked Playfull, In Hope, Happy Times and Ray of Light near the top, and Darker, Depths, Serious and Restless near the bottom.

**Pad idea** files are clips that turned out to be chords with a top line rather than a single-line melody. They're useful as a second chord layer.

## Duplicates that were skipped

| Pack | Finding |
|---|---|
| `Top_100_Melody_Starters` | Identical to Niko's `5 - Top 100 Melody Starters` in all 12 keys (2,412 files). Skipped |
| Niko | Its 12 key folders are the same 2,661 ideas transposed. Each idea was analysed once |
| Quin's Arpeggios and Chords | The same 67 arp and 84 chord patterns in 5 keys (C, F, D, Bb, G). Only C was used |
| Ghosthack Ultimate MIDI 1 and 2 | They share filenames but none of their content, so both were used |
| Unison | Its 12 key folders are mostly different material. The melodies never repeat; three progressions reappear in another key (Bb Prog 04 = Ab Prog 01, A Prog 01 = A Prog 04, A-minor Prog 06 = G#-minor Prog 04) |

## Caveats

- **Tempo:** BPMs mostly come from filenames.
  - The Ghosthack Ultimate MIDI files (kits 14-20 and some transposed parts) carry a 140 BPM tempo marker, and the Melodic Library files carry 130.
  - Those look like export defaults rather than real tempos, and Live doesn't change your set tempo when you drag clips in.
- **Key detection:** Ghosthack Ultimate MIDI filenames give only the root note. Major or minor was worked out from the notes, which agreed with the stated key on 92% of files that do state one.
- **Rhythmic grid:** every part in the kits sits on a straight 16th-note grid, and the Quin effects on 32nds, so nothing plays triplets against straight time. Five triplet parts (arps in kits 02, 03 and 08, and Tidepool's chords) were re-timed into copies named `- straightened`, with the originals in `_Set aside`. Kit 37's freely played Budapest melody and two counter lines whose loop lengths didn't divide evenly into the chord loop (kits 37 and 38) were replaced. Strummed chords (kits 14 and 17) keep their slight stagger.
- **A few written-in chromatic notes (5-6% of the notes):** kit 05's chords lean F Lydian (B natural), kit 06's chords borrow a C#, kit 08's bass passes through D#, and kit 19's melody has a few passing notes. Everything else in the kits is fully in key.
- **Chord labels** are about 93% accurate on Niko's own labeled progressions. Ghosthack's rhythmic voicings are harder to read.
