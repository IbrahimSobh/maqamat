# Maqamat Made Simple

An interactive web page that teaches beginners the maqamat, the melodic modes of Arabic music, through sound. The page itself is in Arabic.

**[Open the page](https://ibrahimsobh.github.io/maqamat/)**

[![The "Try it yourself" section: maqam choices on the right, rhythm choices on the left, and between them a piano with one key lit red while Rast plays with the maqsum rhythm](try-it-yourself.png)](https://ibrahimsobh.github.io/maqamat/)

*The "Try it yourself" section while maqam Rast plays with the maqsum rhythm. The red key is the note you hear, and the round keys are quarter tones.*

## What you can do

- Choose a maqam and a rhythm, then hear each one alone or both together
- Explore eight essential maqamat, each with a short melody
- Play an on-screen piano that includes quarter tones
- Switch between four sounds: piano, oud, ney and voice
- Hear one Arabic sentence as plain speech, then in each of the eight maqamat
- Listen to five rhythms, including maqsum, baladi and saidi
- Compare all the maqamat and rhythms side by side

## How it works

The whole page is one HTML file, `index.html`. It uses no libraries, generates its music in the browser, and works offline once downloaded.

The spoken sentence uses Kareem, a computer voice from [Piper](https://huggingface.co/rhasspy/piper-voices/tree/main/ar/ar_JO/kareem) trained on the [arabicttstrain](https://github.com/AliMokhammad/arabicttstrain) recordings. The page changes its notes and timing with code.

The melodies are simplified examples written for this page, not traditional pieces.

## Fonts

Amiri and IBM Plex Sans Arabic, under the SIL Open Font License 1.1.
