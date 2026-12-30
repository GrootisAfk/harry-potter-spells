# Harry Potter Spells

An interactive spellbook with 159 spells. Tap a wax seal to hear a spell, or tap **Slow** to hear it slowly. Each spell has its meaning in Bangla and a visual effect that matches what it does.

**Live site:** https://grootisafk.github.io/harry-potter-spells/

## Features

- Pronunciation audio for every spell, at normal and slow speed
- What each spell does, written in Bangla
- Themed effects: Lumos lights the page, Alohomora opens the card like a door, Serpensortia sends a snake across the screen
- Search, and a filter by books, films, games, Fantastic Beasts and extended canon
- Original looping background music that gets quieter while a spell plays
- Works on phones, and turns the effects off for visitors who have reduced motion switched on

## Built with

- HTML, CSS and plain JavaScript, with no framework and no build step
- SVG for the castle, candles, owl and seals
- Canvas for the particles
- Web Audio for the music
- [Kokoro](https://github.com/hexgrad/kokoro) text-to-speech for the voice, from hand-written phonetic spellings
- Python and NumPy to compose and render the music

Made with the help of Claude.

## Files

| File | Contents |
|---|---|
| `index.html` | The whole page: markup, styles, effects and player |
| `a0.json` to `a7.json` | Audio at normal speed, 20 spells per file |
| `s0.json` to `s7.json` | Audio at slow speed, 20 spells per file |
| `music.mp3` | Background music |
| `sitemap.xml` | Sitemap for search engines |

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly will not play audio, because browsers block loading the audio files that way.

## Credits

Spell list and meanings are based on the [Harry Potter Wiki](https://harrypotter.fandom.com/wiki/List_of_spells) and a [StudyLib spell list](https://studylib.net/doc/8754825/the-complete-list-of-all-spells-used-in-the-harry-potter).

This is an unofficial fan project. It is not affiliated with or endorsed by J.K. Rowling or Warner Bros. Harry Potter names belong to their owners. 
