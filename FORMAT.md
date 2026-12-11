# Lesson format

Format version 1.5, 2026-12-11 (see Format versions).

## Purpose

This document specifies the files of the library: lessons, tunings and the
path. The Valiha app reads these files as they are. A person can also read
them without the app: a lesson is a standard MIDI file plus a small JSON file.

Words: a **tuning** is the list of strings of one valiha. A **lesson** is a
song or an exercise. A **section** is a part of a lesson that the learner can
loop. A **comment** is a short text of the teacher on a time range of the
lesson. The **lyrics** are the words of a song, cut into **syllables** (see
Lyrics). A **layer** is a set of notes of a lesson (see Layers). The **path**
is the ordered list of lessons.

## Folder layout

```
lessons/
  index.json              the path
  01-cordes/
    lesson.json           metadata
    song.mid              the notes
  02-main-droite/
  ...
tunings/
  valiha-16.json          one file per tuning: the valiha in Do
  valiha-16-sol.json      the valiha in Sol
```

Ids:

- A lesson id is the name of its folder. A tuning id is the name of its file
  without `.json`.
- Use lowercase letters `a` to `z`, digits and `-`. No space, no accent.
- A lesson id starts with its number in the path, for example `09-frere-jacques`.

Text that the learner sees (titles, instructions, section names, comments,
origins, translations of the lyrics) is in French. The lyrics stay in the
language of the song.

## `tunings/<id>.json`

Example (`tunings/valiha-16.json`, first two strings only):

```json
{
  "id": "valiha-16",
  "name": "Valiha en Do",
  "strings": [
    { "midi": 55, "hand": "left" },
    { "midi": 60, "hand": "right" }
  ]
}
```

| Field | Type | Required | Rules |
|---|---|---|---|
| `id` | string | yes | Equal to the file name without `.json`. |
| `name` | string | yes | Name that the app shows, in French. |
| `strings` | array | yes | One entry per string, in tube order (see below). |
| `strings[].midi` | integer, 0 to 127 | yes | The note of the string. 60 is C4 (do 4). Two strings must not have the same number. |
| `strings[].hand` | `"left"` or `"right"` | yes | The hand that plays the string. |

Tube order: the first entry is string 1, at the top centre of the tube. Then
the strings alternate right and left: string 2 on the right, string 3 on the
left, and so on. The app spaces the strings evenly around the tube
(360 / number of strings degrees). The file does not store angles.

The strings of `valiha-16`:

| String | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Note | G3 | C4 | D4 | E4 | F4 | G4 | A4 | B4 | C5 | D5 | E5 | F5 | G5 | A5 | B5 | C6 |
| MIDI | 55 | 60 | 62 | 64 | 65 | 67 | 69 | 71 | 72 | 74 | 76 | 77 | 79 | 81 | 83 | 84 |
| Hand | left | right | left | right | left | right | left | right | left | right | left | right | left | right | left | right |

The valiha in Sol, `valiha-16-sol` ("Valiha en Sol"), is the valiha in Do with
each fa string one semitone up: string 5 is F#4 (66), string 12 is F#5 (78).
The other strings and the hands do not change. A player gets it from a valiha
in Do: raise the two fa strings by one semitone.

## `lessons/<id>/lesson.json`

Example (`lessons/01-cordes/lesson.json`):

```json
{
  "id": "01-cordes",
  "title": "Découvrir les cordes",
  "instruction": "Jouez les 16 cordes une par une, de la plus grave à la plus aiguë.",
  "tuning": "valiha-16",
  "bpm": 60,
  "group": "Premiers pas",
  "sections": [
    { "name": "Cordes 1 à 8", "startBeat": 0, "endBeat": 10 },
    { "name": "Cordes 9 à 16", "startBeat": 10, "endBeat": 18 }
  ],
  "author": "Valiha",
  "source": "Exercice original",
  "licence": "CC BY-SA 4.0"
}
```

| Field | Type | Required | Rules |
|---|---|---|---|
| `id` | string | yes | Equal to the folder name. |
| `title` | string | yes | Short title, in French. |
| `instruction` | string | yes | One sentence that tells the learner what to do, in French. |
| `tuning` | string | yes | A tuning id: `tunings/<tuning>.json` must exist. The app plays `valiha-16` (valiha in Do) and, since version 1.2, `valiha-16-sol` (valiha in Sol). |
| `bpm` | number | yes | Base tempo in beats per minute. Equal to the tempo in `song.mid` (see MIDI rules). |
| `group` | string | no | Since version 1.4. The group of the lesson in the repertoire of the learner app, in French, 1 to 40 characters (example: "Premiers pas"). Neighbour lessons of the path with the same group show under one heading. With no group, the lesson has no heading. |
| `sections` | array | no | The sections, in song order. With no section, the learner can only play the whole lesson. The starter lessons have 2 to 4. |
| `sections[].name` | string | yes | Name that the app shows on the section button, in French. |
| `sections[].startBeat` | number | yes | Start of the section, in beats from the start of `song.mid`. Beat 0 is the start of the file. |
| `sections[].endBeat` | number | yes | End of the section, in beats. Larger than `startBeat`. Not after the end of the song. |
| `comments` | array | no | Since version 1.1. The comments of the teacher, sorted by `startBeat`. Two comments can overlap. Put the field after `sections`. With no comment, leave the field out. |
| `comments[].startBeat` | number | yes | Start of the range, in beats. 0 or more. |
| `comments[].endBeat` | number | yes | End of the range, in beats. Larger than `startBeat`. Not after the end of the song. |
| `comments[].text` | string | yes | 1 to 200 characters, spaces at the start and the end removed. In French. |
| `artist` | string | no | Since version 1.5. 1 to 80 characters after trim. The composer or the performer, or "Traditionnel". |
| `origin` | string | no | Since version 1.5. 1 to 80 characters after trim. The region or the people, for example "Merina, Hautes Terres". In French. |
| `recording` | string | no | Since version 1.5. An `https://` URL of an original recording (Wikimedia Commons for the Malagasy songs). |
| `lyrics` | array | no | Since version 1.5. The lines of the lyrics, sorted by `startBeat` (see Lyrics). |
| `lyrics[].startBeat` | number | yes | Start of the line, in beats. 0 or more, before the end of the song. Two lines must not have the same `startBeat`. |
| `lyrics[].text` | string | yes | 1 to 300 characters after trim. The syllables and the chords of the line (see Lyrics). |
| `lyrics[].translation` | string | no | 1 to 300 characters after trim. A translation of the line, in French. |
| `lyricsSource` | string | with `lyrics` | Since version 1.5. Required when `lyrics` is present. Where the lyrics come from and their licence, for example "Paroles traditionnelles, domaine public". |
| `author` | string | yes | Who wrote the lesson. |
| `source` | string | yes | Where the music comes from (see Licence and credits). |
| `licence` | string | yes | `"CC BY-SA 4.0"`. |

A beat is a quarter note. Beats can have decimals: `0.5` is an eighth note.

A comment is on a range of time (a section or any range), never on one note.
Example:

```json
"comments": [
  { "startBeat": 8, "endBeat": 12, "text": "Main gauche plus légère ici." }
]
```

While the time is in the range of a comment, the app shows its text. When
two comments overlap, the app shows the one with the later start. The app
skips a comment that does not follow the rules; the lesson still plays.

Put the fields of version 1.5 after `comments` and before `author`, in the
order of the table. Leave out a field with no value.

## Lyrics

Since version 1.5. A song can have lyrics: `lyrics` in `lesson.json`, one
entry per line. Example (`lessons/09-frere-jacques/lesson.json`, first line):

```json
"lyrics": [
  { "startBeat": 0, "text": "[Do]Frè-re Jac-ques, [Do]frè-re Jac-ques," }
],
"lyricsSource": "Paroles traditionnelles, domaine public"
```

Syntax of `text`:

- A space separates two words.
- `-` separates two syllables of a word. The app does not show it.
- `--` separates two syllables, and the app shows a hyphen at the end of the
  first one: `di-rai--je` shows "dirai-je", in 3 syllables.
- `_` alone, as a word, extends the syllable before it over one more note
  (a melisma).
- `[X]` puts the chord X on the syllable after it (ChordPro notation). X is
  free text, 1 to 12 characters, with no `]`. Example:
  `[Do]Frè-re Jac-ques, [Sol]dor-mez vous ?`.
- Punctuation stays with its syllable: `ques,` is one syllable, shown
  "ques,". A word with only punctuation, as the French "?" after a space,
  goes with the syllable before it. An opening mark ("«", "(") goes with the
  syllable after it.

Alignment: you do not type a time for each syllable. An **onset** is the
start time of one or more notes of layer 1 that start within 0.03 s of the
first one: a chord is one onset. Each syllable takes the next onset of
layer 1, from the `startBeat` of its line. `_` takes one onset for the
syllable before it. A line uses the onsets at or after its start and before
the start of the next line (or the end of the song). A syllable with no
onset left has no time: the app shows it but never lights it. A lesson of
the library must have no such syllable: write one syllable per note of
layer 1.

Licence: the lyrics follow the rules of Licence and credits. Lyrics with an
unknown licence or under copyright do not go into the library.

## `lessons/<id>/song.mid`

A standard MIDI file (type 0 or 1).

- **Tempo**: the first tempo event of the file is the base tempo of the
  lesson. With no tempo event, the tempo is 120. Use one tempo for the whole
  song: the app shows one tempo and the learner changes it from there.
- **Tracks and channels**: the app reads the notes of all tracks and all
  channels. Put only the notes that the learner plays. No accompaniment, no
  drums. The name of a track can give a layer to its notes (see Layers).
- **Note to string**: a note goes to the string with the same MIDI number.
  There is no transposition and no nearest string.
- **Note with no string**: the app removes it from the lesson. A lesson of
  the library must have no such note. Use only the notes of the tuning.
- **Notes together**: notes that start at the same time are played together
  (two strings at once).
- **Duration**: the app draws each note with its duration. The lesson ends
  1 second after the end of the last note.
- **Ignored**: velocity, instrument, pedal, pitch bend.
- **Start**: start the first note at beat 2. The learner then sees it come.
  The first section starts at beat 0.

## Layers

Since version 1.3. A lesson can have notes in layers 1, 2 and 3. Layer 1 has
the base notes. Layers 2 and 3 add notes to them.

- A track of `song.mid` named `Palier 2` or `Palier 3` holds the notes of
  that layer. The app removes the spaces at the start and the end of the name
  and ignores the case.
- All the other notes are in layer 1: a track with no name, a track named
  `Palier 1`, a track with another name.
- `lesson.json` has no field for the layers.

The learner chooses a version of the lesson. The app takes the layers that
the lesson has, in order. Their number gives the versions:

| Layers in the lesson | Versions |
|---|---|
| 1 | No choice. |
| 2 | "Simple", "Complète" |
| 3 | "Simple", "Enrichie", "Complète" |

Version k has the notes of the k-th layer of the lesson and of the layers
below it. Example: a lesson with layers 1 and 3 has 2 versions. "Simple" has
the notes of layer 1. "Complète" has all the notes.

The notes above the version of the learner are ghost notes. The app shows
them pale and plays them itself, with no score.

Example in MuseScore: write the base notes on one staff. Add one staff for
each other layer and name it `Palier 2` or `Palier 3`. The MIDI export then
makes one named track per staff. Lesson `10-ah-vous-dirai-je` adds the
octave of the first note of each bar in layer 2, and the octave of the note
on beat 3 of each bar in layer 3.

## `lessons/index.json`

```json
{
  "path": ["01-cordes", "02-main-droite", "03-main-gauche"]
}
```

`path` is the list of lesson ids, in learning order. The app shows the
lessons in this order. The first lesson is always open. The next lesson opens
when the learner gets one star on the lesson before it. A lesson folder that
is not in `path` does not show in the app.

## Licence and credits

The library is under CC BY-SA 4.0 (`LICENSE`). Every file must allow this
licence.

Accepted:

- your own work;
- a melody in the public domain, for example a traditional melody;
- a work under CC0, CC BY 4.0 or CC BY-SA 4.0, with its credits.

Refused: a work with an unknown licence, "all rights reserved", or a licence
with NC (no commercial use) or ND (no changes).

Every lesson has `author`, `source` and `licence`:

- `author`: the person or group that wrote the lesson, for example `"Valiha"`.
- `source`: the origin of the music. Examples: `"Exercice original"`,
  `"Mélodie traditionnelle"`. For a transcription, write the player, the
  recording and the instrument maker when known. Ask the player first.
- `licence`: `"CC BY-SA 4.0"`.
- `lyricsSource` (with `lyrics`): the origin and the licence of the lyrics,
  for example `"Paroles traditionnelles, domaine public"`.

## Contribute a lesson

You do not need to write code.

1. Write the song in a score editor, for example MuseScore (free). Use only
   the notes of the tuning (table above) and one tempo.
2. Export the score as a MIDI file. Name it `song.mid`.
3. Make a folder. Its name is the lesson id, for example `11-ma-lecon`.
   Put `song.mid` in it.
4. Copy the `lesson.json` of a lesson of this library into the folder.
   Change each field: title, instruction, tempo, sections, author, source.
5. Send the folder. Open an issue at
   https://github.com/valiha-mg/valiha-library and attach the folder as a
   zip file, or open a pull request.

A maintainer adds the lesson id to `lessons/index.json`. Then the tests of
the code repository check the lesson: every note has a string, the tempo is
equal to `bpm`, the sections are in the song, the credits are there, each
syllable of the lyrics has a note.

## Format versions

This is format version 1.5. No field in the files holds the version. A new
optional field makes a minor version (1.1, 1.2): an app of an older version
ignores the field, and an old file stays valid. A change that breaks old files
makes version 2: this document then says what changed and how to update a
lesson.

### Changes

- 1.5 (2026-12-11): optional fields `artist`, `origin`, `recording`,
  `lyrics` and `lyricsSource` in `lesson.json` (the song card and the lyrics,
  see Lyrics). An app of version 1.4 ignores them. A lesson of version 1.4 is
  a valid lesson of version 1.5.
- 1.4 (2026-12-10): optional field `group` in `lesson.json` (the heading of
  the lesson in the repertoire). An app of version 1.3 ignores it. A lesson of
  version 1.3 is a valid lesson of version 1.4.
- 1.3 (2026-12-10): layers. A track of `song.mid` named `Palier 2` or
  `Palier 3` holds the notes of that layer (see Layers). The learner chooses
  a version of the lesson. An app of version 1.2 reads all the tracks: it
  plays the full version. A lesson of version 1.2 is a valid lesson of
  version 1.3: all its notes are in layer 1.
- 1.2 (2026-12-09): new tuning `valiha-16-sol` (valiha in Sol). The field
  `tuning` of `lesson.json` can be `valiha-16` or `valiha-16-sol`. The name of
  `valiha-16` is now "Valiha en Do". An app of version 1.1 does not play a
  lesson in Sol. A lesson of version 1.1 is a valid lesson of version 1.2.
- 1.1 (2026-12-09): optional field `comments` in `lesson.json` (comments of
  the teacher on time ranges). An app of version 1 ignores it. A lesson of
  version 1 is a valid lesson of version 1.1.
- 1 (2026-12-07): first version.
