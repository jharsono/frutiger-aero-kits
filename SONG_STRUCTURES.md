# Song structures

Planned orchestrations for every kit: 2-4 recommended (★) plus up to 6 more variations, 12 templates in all, 2.6-4.8 minutes each. Ready for the next phase (rendering MIDI you can import into Ableton).
Interactive Gantt view: https://claude.ai/artifact/PgJRiTHojCmdoHp8NjZkLf (private to you until you share it). Machine-readable plan: `arrangements.json`.

## The rules every template follows

- Sections are 4, 8 or 16 bars, rounded up to whole loops of the chords they use. Songs land between 2.6 and 4.8 minutes at the kit's tempo; short ones get an extra hook pass.
- Energy rises by adding layers and falls by taking them away (breakdowns drop drums and bass; builds add a drum build and a gliss).
- The A-loop arp, counter line and chord layer sit out over B-part and bridge chords, because they were matched to the A chords.
- `FX - Quin sparkle` marks the downbeat a big section lands on; `Gliss - Quin run` goes in the bar before a new section.
- Each section's chords also come as `Voiced chords` (an alternate open voicing to A/B against the original). The preview page's Chords menu swaps them in.
- Bass and Roots are alternatives: the library bass line where a kit has one, the Roots track for every other section. The preview's Bass menu switches between them.
- The Drums lane is a placeholder (light, full, kick only, no kick, build) until drum MIDI is chosen. Light means a sparser version of the full beat, never a half-time feel: half-time drums push this style toward dubstep and trap.

## Techniques

| Technique | Source | Where it's used |
|---|---|---|
| Tri-loop twist (AAAB): a phrase three times, broken on the fourth | Logan Grimé, Modern Musician podcast #253 | Tri-loop twist |
| Twice makes it nice: repeat a melody twice before moving on; what's repeated is remembered | ViB3 MACHiNE on TikTok; Vox Tape Studios interview | Twice is nice |
| Refresh a repeat with harmony or instruments rather than a new melody | Vox Tape Studios interview | second pass of each pair in Twice is nice; the chord layer in every hook |
| Underlick: a standalone line under the vocal that carries bass notes and ties the harmony together | ViB3 MACHiNE; Nice Work podcast #104 | Underlick lead; Counter melody - under files |
| Keep the underlick or bassline while the chords change | The Potential Paradox (a songwriter applying his method) | Underlick pedal (only where the line fits the B and bridge chords at 0.8 or better) |
| Vary note lengths a section at a time | The Potential Paradox | Short notes, long notes |
| Keep a phrase's rhythm, change its pitches | Vox Tape Studios interview | planned for the MIDI phase: new toplines from each A melody |
| Simplicity: too much going on is what he likes least | Vox Tape Studios interview | at most 6-7 lanes at once; breakdowns strip to 2-3 |
| Energy management: add, subtract, transform; fake builds | Beat Kitchen, Arrangement and Energy | Fake drop; builds and breakdowns everywhere |
| Standard forms: verse, pre-chorus, chorus; extended club edits | Unison and SampleFocus EDM structure guides | Radio (verse, pre, chorus); Extended mix |

## Templates

Legend: █ full · ░ light drums or filtered · ▒ drum build · ▄ kick only · ▀ no kick · ◆ sparkle · ▲ gliss

### Arp first

The arp plays alone, the chords join, then bass with a kick-only pulse that opens into light drums. B lifts, the hook adds the chord layer and counter line, a breakdown drops bass and drums, the bridge floats on drums with no kick and sets up the final hook.

Used by 45 songs. Example: 01 - Glass Sky - C Major, 3.20 min at 110 BPM.

```
Sections            |   |        |   |        |   |   |        |      (88 bars)
Drums                   ▄▄░░░░░░░░░░░█████████    ▀▀▀▀█████████     
Bass                    █████████    █████████        █████████     
Roots                   ██████████████████████    █████████████     
Chords                ███████████████████████████████████████████   
Chord layer                          █████████        █████████     
Arp                 █████████████    █████████░░░░    ██████████████
Lead                    ██████████████████████    █████████████     
Counter / underlick                  █████████████    █████████     
FX                     ▲            ▲◆                ◆             
```
Intro / A1 / B / Hook / Breakdown / Bridge / Final hook / Outro

### Drums first

Beat intro for mixing in (kick only for 4 bars, then the full beat), bass at bar 5, melody halfway through A1. The bass drops out at the end of A2 for tension, a 4-bar build with a gliss sets up the final hook, and the outro thins to kick only.

Used by 29 songs. Example: 01 - Glass Sky - C Major, 3.78 min at 110 BPM.

```
Sections            |  |       |      |   |      |   |  |       |     (104 bars)
Drums               ▄████████████████████████████    ▒▒▒█████████▄  
Bass                 ███████████████      ███████       ████████████
Roots                ███████████████  ███████████████   ████████████
Chords                 █████████████████████████████████████████    
Chord layer                               ███████       ████████    
Arp                    ███████████████    ███████    ███████████    
Lead                       ██████████████████████████   ████████    
Counter / underlick            ███████    ███████       ████████    
FX                                    ▲   ◆             ◆           
```
Intro / A1 / A2 / B / Hook / Bridge / Build / Final hook / Outro

### Tri-loop twist

Logan Grimé's AAAB at song scale: the same A loop three times, each with one more layer (the drums go kick only, light, full), then a twist on the fourth (B part first time, bridge second time; the bridge twist drops the kick).

Used by 45 songs. Example: 01 - Glass Sky - C Major, 3.20 min at 110 BPM.

```
Sections            |   |   |    |   |   |    |   |   |    |   |      (88 bars)
Drums                   ▄▄▄▄░░░░░████████     █████████████▀▀▀▀     
Bass                    █████████████         █████████████         
Roots                   █████████████████     █████████████████     
Chords              ████████████████████████████████████████████████
Chord layer                                   █████████████         
Arp                         █████████         █████████████    █████
Lead                    █████████████████████████████████████████   
Counter / underlick              ████             █████████         
FX                  ◆               ▲    ▲    ◆           ▲    ▲    
```
Intro / A (1st) / A (2nd) / A (3rd) / Twist (B) / Breakdown / A (1st) / A (2nd) / A (3rd) / Twist (bridge) / Tag

### Underlick lead

The counter line (the 'underlick') opens the song under the chords and stays all the way through; the main melody enters on top. A dropout leaves the underlick and bass alone, and the bridge drops the kick.

Used by 28 songs. Example: 03 - Crystal Lagoon - A Major, 3.52 min at 100 BPM.

```
Sections            |   |        |   |        |   |   |        |      (88 bars)
Drums                   ░░░░░░░░░░░░░█████████    ▀▀▀▀█████████     
Bass                    █████████    █████████████    █████████     
Roots                   ███████████████████████████████████████     
Chords              ██████████████████████████    ██████████████████
Chord layer                                           █████████     
Arp                                  █████████        █████████     
Lead                        ██████████████████    █████████████     
Counter / underlick █████████████    █████████████    ███████████   
FX                  ◆               ▲◆                ◆             
```
Intro / A1 / B / Hook / Dropout / Bridge / Final hook / Outro

### Float

No hard drops: drums arrive late, without a kick at first, and stay light; the bass enters halfway through A1. For slower or ambient kits.

Used by 16 songs. Example: 03 - Crystal Lagoon - A Major, 2.88 min at 100 BPM.

```
Sections            |    |          |         |     |         |       (72 bars)
Drums                               ▀▀▀▀▀░░░░░      ██████████      
Bass                          ████████████████      ██████████      
Roots                         ████████████████████████████████      
Chords              ████████████████████████████████████████████████
Chord layer         ░░░░░                           ██████████      
Arp                      █████████████████████      █████████████   
Lead                     █████████████████████████████████████      
Counter / underlick                 ██████████      ██████████      
FX                  ◆                              ▲◆               
```
Intro / A1 / A2 / B / A3 / Outro

### Twice is nice

Every section plays twice before the song moves on (Grimé's 'twice makes it nice'). The repeat keeps the melody and refreshes it with a new chord layer, more drums (kick only, then light, then full) or a different lead voice. The bridge drops the kick.

Used by 45 songs. Example: 01 - Glass Sky - C Major, 3.20 min at 110 BPM.

```
Sections            |   |   |    |   |   |    |   |   |    |   |      (88 bars)
Drums                   ▄▄▄▄░░░░░░░░░█████████████▀▀▀▀█████████     
Bass                    █████████        █████████    █████████     
Roots                   ███████████████████████████████████████     
Chords              ████████████████████████████████████████████████
Chord layer                 █████             ████    █████████     
Arp                 ████                 █████████    ███████████   
Lead                    ███████████████████████████████████████     
Counter / underlick                           ████    █████████     
FX                     ▲                 ◆            ◆             
```
Intro / A / A again (new harmony) / B / B again / A / A again (new voice) / Bridge / A / A again / Outro

### Radio (verse, pre, chorus)

Pop form: verse on the second melody, the B part as a pre-chorus, the full hook as the chorus, verse 2 with the counter line, bridge, last chorus. The kick drops out for the last 4 bars of the second pre-chorus so the chorus lands harder.

Used by 45 songs. Example: 01 - Glass Sky - C Major, 4.36 min at 110 BPM.

```
Sections            |  |     |  |      |     |  |      |  |     |     (120 bars)
Drums                  ░░░░░░░░░███████░░░░░░██▀███████   ██████    
Bass                   ██████   █████████████   ███████   ██████    
Roots                  █████████████████████████████████████████    
Chords              ████████████████████████████████████████████████
Chord layer                     ███████         ███████   ██████    
Arp                 ███         ███████░░░░░░   ███████   ██████████
Lead                   █████████████████████████████████████████    
Counter / underlick             █████████████   ███████   ██████    
FX                              ◆               ◆         ◆         
```
Intro / Verse 1 / Pre-chorus / Chorus / Verse 2 / Pre-chorus / Chorus / Bridge / Last chorus / Outro

### Call and response

The lead melody and the counter line trade 4-bar phrases, then play together in the hook. The bridge drops the kick.

Used by 42 songs. Example: 01 - Glass Sky - C Major, 3.20 min at 110 BPM.

```
Sections            |   |        |   |        |   |   |        |      (88 bars)
Drums                   ░░░░░░░░░░░░░█████████    ▀▀▀▀█████████     
Bass                    █████████    █████████        █████████     
Roots                   ██████████████████████    █████████████     
Chords              ████████████████████████████████████████████████
Chord layer                          █████████        █████████     
Arp                 ████             █████████        █████████     
Lead                    ██  ██   ███████████████  ███████████████   
Counter / underlick       ██  ███    █████████  ██    █████████  ███
FX                  ◆               ▲◆                ◆             
```
Intro / A1 (call, answer) / B / Hook (together) / Breakdown (call, answer) / Bridge / Final hook / Outro

### Fake drop

The first build drops into a breakdown instead of the hook, then a second build delivers the real drop.

Used by 36 songs. Example: 01 - Glass Sky - C Major, 3.49 min at 110 BPM.

```
Sections            |   |       |   |   |   |       |   |       |     (96 bars)
Drums                   ░░░░░░░░▒▒▒▒    ▒▒▒▒████████░░░░████████    
Bass                    ████████        ████████████    ████████    
Roots                   ████████        ████████████████████████    
Chords              ████████████████░░░░████████████████████████████
Chord layer                                 ████████    ████████    
Arp                 ████████████████    ████████████    ██████████  
Lead                    ████████            ████████████████████    
Counter / underlick                 ████    ████████    ████████    
FX                  ◆              ▲       ▲◆          ▲◆           
```
Intro / A1 / Build / Fake drop (breakdown) / Real build / Hook / B / Final hook / Outro

### Underlick pedal

The underlick keeps playing while the chords change under it in the B part and bridge (keep the line, change the harmony). Only for kits whose underlick fits the B and bridge chords.

Used by 5 songs. Example: 03 - Crystal Lagoon - A Major, 3.20 min at 100 BPM.

```
Sections            |   |         |    |        |    |         |      (80 bars)
Drums                   ░░░░░░░░░░░░░░░█████████░░░░░██████████     
Bass                    ██████████     █████████     ██████████     
Roots                   ██████████     █████████     ██████████     
Chords                  ███████████████████████████████████████     
Chord layer                                          ██████████     
Arp                                    █████████     ██████████     
Lead                         ██████████████████████████████████     
Counter / underlick ████████████████████████████████████████████████
FX                  ◆                 ▲◆             ◆              
```
Intro (underlick alone) / A1 / B (underlick holds) / Hook / Bridge (underlick holds) / Final hook / Outro (underlick alone)

### Short notes, long notes

Grimé's 'vary note lengths a section at a time': verses use the busier, shorter-note melody and the arp; hooks switch to the longer-note melody and the pad layer.

Used by 19 songs. Example: 01 - Glass Sky - C Major, 3.20 min at 110 BPM.

```
Sections            |   |        |   |        |       |        |      (88 bars)
Drums                   ░░░░░░░░░░░░░██████████████████████████     
Bass                    █████████    ██████████████████████████     
Roots                   ███████████████████████████████████████     
Chords              ████████████████████████████████████████████████
Chord layer                          █████████        █████████     
Arp                 █████████████             ████████░░░░░░░░░██   
Lead                    ███████████████████████████████████████     
Counter / underlick                  █████████        █████████     
FX                                  ▲◆                ◆             
```
Intro / A1 (short notes) / B / Hook (long notes) / A2 (short notes) / Hook (long notes) / Outro

### Extended mix

A longer club-style edit: 16-bar drum intro (8 bars of kick only for mixing in), a full breakdown and build, a double hook and a DJ-friendly outro that thins to kick only. Offered for kits at 118 BPM and up.

Used by 19 songs. Example: 05 - Bokeh Garden - F Major, 4.20 min at 122 BPM.

```
Sections            |     |     |     |     |  |     |     |  |       (128 bars)
Drums               ▄▄▄███████████████      ▒▒▒████████████░░░███▄  
Bass                   ███████████████         ████████████   ██████
Roots                  ███████████████         █████████████████████
Chords                    ████████████████████████████████████      
Chord layer                           ░░░░░░   ████████████         
Arp                       ████████████      ███████████████   ██████
Lead                            ██████         ███████████████      
Counter / underlick                   ██████   ████████████         
FX                                             ◆                    
```
Drum intro / A1 / A2 / Breakdown / Build / Hook / Hook 2 / B / Outro

## Every song

★ = recommended. The rest are extra variations the kit has the parts for.

| Kit | Key | BPM | B part | Bridge | Counter | Orchestrations (length) |
|---|---|---|---|---|---|---|
| 01 - Glass Sky - C Major | C Major | 110 | yes | yes | no, Melody alt stands in | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29); Call and response (3:12); Short notes, long notes (3:12) |
| 02 - Aqua Bubble - A Major | A Major | 110 | yes | yes | no, Melody alt stands in | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29) |
| 03 - Crystal Lagoon - A Major | A Major | 100 | yes | yes | yes | ★ Arp first (3:31); ★ Tri-loop twist (3:22); ★ Underlick lead (3:31); ★ Float (2:53); Twice is nice (3:31); Radio (verse, pre, chorus) (4:29); Fake drop (3:31); Call and response (3:31); Underlick pedal (3:12); Short notes, long notes (3:31) |
| 04 - Vista Morning - F Major | F Major | 110 | yes | yes | yes | ★ Arp first (3:12); ★ Tri-loop twist (3:03); ★ Underlick lead (3:12); ★ Drums first (3:38); Twice is nice (3:12); Radio (verse, pre, chorus) (4:04); Fake drop (3:12); Call and response (3:12) |
| 05 - Bokeh Garden - F Major | F Major | 122 | yes | yes | no, Melody alt stands in | ★ Arp first (2:53); ★ Tri-loop twist (2:45); ★ Drums first (3:17); Twice is nice (2:53); Radio (verse, pre, chorus) (3:40); Fake drop (2:53); Call and response (2:53); Extended mix (4:12) |
| 06 - Aurora Glass - G Major | G Major | 90 | yes | yes | no, Melody alt stands in | ★ Arp first (3:55); ★ Tri-loop twist (3:55); ★ Float (3:12); Twice is nice (3:55); Radio (verse, pre, chorus) (3:34); Fake drop (4:16) |
| 07 - Dewdrop - C Major | C Major | 110 | yes | yes | yes | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Underlick lead (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29); Call and response (3:12); Short notes, long notes (3:12) |
| 08 - Tidepool - G Major | G Major | 122 | yes | yes | yes | ★ Arp first (2:53); ★ Tri-loop twist (2:53); ★ Underlick lead (2:53); ★ Drums first (3:25); Twice is nice (2:53); Radio (verse, pre, chorus) (3:56); Fake drop (3:09); Call and response (2:53); Short notes, long notes (2:53); Extended mix (4:12) |
| 10 - Koi Pond - D Major | D Major | 110 | yes | yes | no, Melody alt stands in | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29); Call and response (3:12) |
| 11 - Skylight - A Major | A Major | 110 | yes | yes | no, Melody alt stands in | ★ Arp first (3:12); ★ Tri-loop twist (3:03); ★ Drums first (3:38); Twice is nice (3:12); Radio (verse, pre, chorus) (4:04); Fake drop (3:12); Call and response (3:12) |
| 14 - Green Hills - Eb Major | Eb Major | 140 | yes | yes | no, Melody alt stands in | ★ Arp first (2:58); ★ Tri-loop twist (2:38); ★ Drums first (2:52); Twice is nice (2:44); Radio (verse, pre, chorus) (3:12); Fake drop (2:58); Call and response (2:58); Extended mix (3:40) |
| 15 - Sunbeam Atrium - Gb Major | Gb Major | 140 | yes | no, B part stands in | yes | ★ Arp first (2:58); ★ Tri-loop twist (2:38); ★ Underlick lead (2:58); ★ Drums first (2:52); Twice is nice (2:44); Radio (verse, pre, chorus) (3:12); Fake drop (2:58); Call and response (2:58); Short notes, long notes (2:58); Extended mix (3:40) |
| 16 - Cloud Sync - G Major | G Major | 122 | yes | yes | yes | ★ Arp first (2:53); ★ Tri-loop twist (2:53); ★ Underlick lead (2:53); ★ Drums first (3:25); Twice is nice (2:53); Radio (verse, pre, chorus) (3:56); Fake drop (3:09); Call and response (2:53); Extended mix (4:12) |
| 17 - Liquid Chrome - F Major | F Major | 140 | yes | no, B part stands in | no, Melody alt stands in | ★ Arp first (2:58); ★ Tri-loop twist (2:44); ★ Drums first (2:58); Twice is nice (2:44); Radio (verse, pre, chorus) (3:26); Fake drop (3:12); Call and response (2:58); Short notes, long notes (2:58); Extended mix (3:40) |
| 18 - Glass Orb - G Major | G Major | 122 | yes | yes | no, Melody alt stands in | ★ Arp first (2:53); ★ Tri-loop twist (2:53); ★ Drums first (3:25); Twice is nice (2:53); Radio (verse, pre, chorus) (3:56); Fake drop (3:09); Call and response (2:53); Extended mix (4:12) |
| 19 - Seafoam - Eb Major | Eb Major | 140 | yes | yes | no, Melody alt stands in | ★ Arp first (2:58); ★ Tri-loop twist (2:38); ★ Drums first (2:52); Twice is nice (2:44); Radio (verse, pre, chorus) (3:12); Fake drop (2:58); Call and response (2:58); Extended mix (3:40) |
| 20 - Breeze - Eb Major | Eb Major | 122 | yes | yes | yes | ★ Arp first (2:53); ★ Tri-loop twist (2:45); ★ Underlick lead (2:53); ★ Drums first (3:17); Twice is nice (2:53); Radio (verse, pre, chorus) (3:40); Fake drop (2:53); Call and response (2:53); Extended mix (4:12) |
| 21 - Leaf Gloss - Bb Major | Bb Major | 100 | yes | yes | yes | ★ Arp first (3:31); ★ Tri-loop twist (3:22); ★ Underlick lead (3:31); ★ Float (2:53); Twice is nice (3:31); Radio (verse, pre, chorus) (4:29); Fake drop (3:31); Call and response (3:31) |
| 22 - Clear Horizon - Bb Major | Bb Major | 122 | yes | yes | yes | ★ Arp first (2:53); ★ Tri-loop twist (2:45); ★ Underlick lead (2:53); ★ Drums first (3:17); Twice is nice (2:53); Radio (verse, pre, chorus) (3:40); Fake drop (2:53); Call and response (2:53); Short notes, long notes (2:53); Extended mix (4:12) |
| 23 - Bubble Pop - Gb Major | Gb Major | 110 | yes | yes | yes | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Underlick lead (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29); Call and response (3:12); Short notes, long notes (3:12) |
| 24 - Startup Chime - Gb Major | Gb Major | 122 | yes | yes | no, Melody alt stands in | ★ Arp first (2:53); ★ Tri-loop twist (2:45); ★ Drums first (3:17); Twice is nice (2:53); Radio (verse, pre, chorus) (3:40); Fake drop (2:53); Call and response (2:53); Short notes, long notes (2:53); Extended mix (4:12) |
| 25 - Fresh Install - A Major | A Major | 110 | yes | no, B part stands in | yes | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Underlick lead (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29); Call and response (3:12); Underlick pedal (2:55); Short notes, long notes (3:12) |
| 26 - Wallpaper Dream - Eb Major | Eb Major | 121 | yes | no, B part stands in | yes | ★ Arp first (2:55); ★ Tri-loop twist (2:55); ★ Underlick lead (2:55); ★ Drums first (3:26); Twice is nice (2:55); Radio (verse, pre, chorus) (3:58); Fake drop (3:10); Call and response (2:55); Extended mix (4:14) |
| 27 - Hydro Grove - E Major | E Major | 121 | yes | yes | yes | ★ Arp first (2:55); ★ Tri-loop twist (2:55); ★ Underlick lead (2:55); ★ Drums first (3:26); Twice is nice (2:55); Radio (verse, pre, chorus) (3:58); Fake drop (3:10); Call and response (2:55); Extended mix (4:14) |
| 28 - Prism Rain - G Major | G Major | 110 | yes | yes | yes | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Underlick lead (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29); Call and response (3:12) |
| 29 - Halo Pool - E Major | E Major | 110 | yes | yes | yes | ★ Arp first (3:12); ★ Tri-loop twist (3:12); ★ Underlick lead (3:12); ★ Drums first (3:47); Twice is nice (3:12); Radio (verse, pre, chorus) (4:22); Fake drop (3:29); Call and response (3:12); Short notes, long notes (3:12) |
| 30 - Morning Dew - Ab Major | Ab Major | 118 | yes | yes | yes | ★ Arp first (2:59); ★ Tri-loop twist (2:59); ★ Underlick lead (2:59); ★ Drums first (3:32); Twice is nice (2:59); Radio (verse, pre, chorus) (4:04); Fake drop (3:15); Call and response (2:59); Extended mix (4:20) |
| 31 - Glossy Orbit - B Major | B Major | 105 | yes | yes | yes | ★ Arp first (3:21); ★ Tri-loop twist (3:12); ★ Underlick lead (3:21); ★ Float (2:44); Twice is nice (3:21); Radio (verse, pre, chorus) (4:16); Fake drop (3:21); Call and response (3:21); Underlick pedal (3:03) |
| 32 - Vista Bloom - B Major | B Major | 100 | yes | yes | yes | ★ Arp first (3:31); ★ Tri-loop twist (3:22); ★ Underlick lead (3:31); ★ Float (2:53); Twice is nice (3:31); Radio (verse, pre, chorus) (4:29); Fake drop (3:31); Call and response (3:31); Underlick pedal (3:12) |
| 33 - Aero Lounge - Db Major | Db Major | 100 | yes | no, B part stands in | yes | ★ Arp first (3:31); ★ Tri-loop twist (3:31); ★ Underlick lead (3:31); ★ Float (2:53); Twice is nice (3:31); Radio (verse, pre, chorus) (4:48); Fake drop (3:50); Call and response (3:31) |
| 34 - Bubble Shield - Db Major | Db Major | 160 | yes | yes | yes | ★ Arp first (2:36); ★ Tri-loop twist (2:42); ★ Underlick lead (2:36); ★ Drums first (2:54); Twice is nice (2:36); Radio (verse, pre, chorus) (2:48); Fake drop (2:36); Call and response (2:36); Extended mix (3:12) |
| 35 - Hydro Grove II - E Major | E Major | 145 | yes | no, B part stands in | yes | ★ Arp first (2:52); ★ Tri-loop twist (2:52); ★ Underlick lead (2:52); ★ Drums first (2:52); Twice is nice (2:39); Radio (verse, pre, chorus) (3:19); Fake drop (3:05); Call and response (2:52); Extended mix (3:32) |
| 36 - Hydro Grove III - E Major | E Major | 100 | yes | yes | yes | ★ Arp first (3:31); ★ Tri-loop twist (3:31); ★ Underlick lead (3:31); ★ Float (2:53); Twice is nice (3:31); Radio (verse, pre, chorus) (4:48); Fake drop (3:50); Call and response (3:31); Short notes, long notes (3:31) |
| 37 - Bubble Pop II - Gb Major | Gb Major | 130 | yes | yes | yes | ★ Arp first (2:43); ★ Tri-loop twist (2:57); ★ Underlick lead (2:43); ★ Drums first (3:12); Twice is nice (2:43); Radio (verse, pre, chorus) (3:41); Fake drop (2:57); Call and response (2:43); Underlick pedal (2:57); Extended mix (3:56) |
| 38 - Startup Chime II - Gb Major | Gb Major | 125 | yes | yes | yes | ★ Arp first (2:49); ★ Tri-loop twist (2:41); ★ Underlick lead (2:49); ★ Drums first (3:12); Twice is nice (2:49); Radio (verse, pre, chorus) (3:35); Fake drop (2:49); Call and response (2:49); Extended mix (4:06) |
| 39 - Leaf Gloss II - Bb Major | Bb Major | 125 | yes | yes | yes | ★ Arp first (2:49); ★ Tri-loop twist (2:41); ★ Underlick lead (2:49); ★ Drums first (3:12); Twice is nice (2:49); Radio (verse, pre, chorus) (3:35); Fake drop (2:49); Call and response (2:49); Short notes, long notes (2:49); Extended mix (4:06) |
| 40 - Night Aquarium - E Minor | E Minor | 96 | yes | yes | yes | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Underlick lead (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40); Short notes, long notes (3:40) |
| 41 - Rain on Glass - F Minor | F Minor | 96 | yes | yes | yes | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Underlick lead (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40); Short notes, long notes (3:40) |
| 42 - Blue Hour - F sharp Minor | F sharp Minor | 96 | yes | yes | no, Melody alt stands in | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40); Short notes, long notes (3:40) |
| 43 - Moonlit Lagoon - G Minor | G Minor | 96 | yes | yes | no, Melody alt stands in | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40) |
| 44 - Deep Reef - Eb Minor | Eb Minor | 96 | yes | yes | no, Melody alt stands in | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00) |
| 45 - Silent Snow - A Minor | A Minor | 96 | yes | yes | yes | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Underlick lead (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40); Short notes, long notes (3:40) |
| 46 - Midnight Bubble - E Minor | E Minor | 96 | yes | yes | no, Melody alt stands in | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40) |
| 47 - Aurora Night - F sharp Minor | F sharp Minor | 96 | yes | yes | no, Melody alt stands in | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40); Short notes, long notes (3:40) |
| 48 - Starfield - E Minor | E Minor | 96 | yes | yes | no, Melody alt stands in | ★ Arp first (3:40); ★ Tri-loop twist (3:40); ★ Float (3:00); Twice is nice (3:40); Radio (verse, pre, chorus) (5:00); Call and response (3:40); Short notes, long notes (3:40) |
