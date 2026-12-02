# Between The Lines

> Ever stared at "k." for twenty minutes?

**Between The Lines** reads a text conversation for you. Pick a co-pilot, give it a chat, and it uses data about tone and texting habits to tell you what's going on, then suggests what to do next.

![Screenshot of the demo](docs/screenshot.png)

## Quick start

No install or build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

To host it for free, turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## The pitch (our 10 presentation answers)

| # | Question | Answer |
|---|---|---|
| 1 | What can you show off? | A test run of the app with pre-loaded sample chats, plus writing a conversation live and watching it get analyzed. |
| 2 | What can you visualize? | A co-pilot character reading your texts, leaving notes on messages, and giving its verdict, with big stat tiles and week-by-week charts. |
| 3 | What problem are we solving? | Texts lack the extra signals face-to-face talk has (tone of voice, expressions, pauses, energy). Analyzing tone and habits gets some of that back. |
| 4 | What does it do? | Analyzes exported real conversations or screenshots, or lets you write a conversation and interprets it. |
| 5 | Who does it help? | People who have a hard time reading text conversations on their own. |
| 6 | What makes it unique? | The idea has been done before, but we give it a sillier spin: an alien, a best friend and more, all reading your texts. |
| 7 | How do we catch attention? | Pretty, playful visuals instead of a sterile dashboard. |
| 8 | How do we connect with the audience? | Everyone texts, and almost everyone has struggled to read a conversation. |
| 9 | Next steps? | Refining the actual project itself. |
| 10 | How can it grow? | Eat its vegetables and drink lots of milk. |

## Page layout

1. **The numbers first:** the co-pilot's verdict, how sure it is, a bright spot, a suggested next move with a copy-ready message, six stat tiles (then vs. now) and week-by-week charts.
2. **Your preferences:** pick a conversation (sample, live, or upload) and add context the texts can't show.
3. **The chat:** the conversation with the co-pilot's notes. Tap any message to decode it, or ask a question.
4. **See the full data:** every change in detail, per-person stats, and the ship's log.

A floating face in the bottom-right corner switches co-pilots at any time.

## Co-pilots

| Co-pilot | Personality |
|---|---|
| **Vela** | A cheerful three-eyed alien studying human texting |
| **Bestie** | Your bubbly, supportive best friend |
| **Jamal** | A confident friend who tells it straight and hypes you up |
| **Maria** | Warm, gentle and encouraging, like a kind counselor |
| **Patrick** | Extremely bland. The blandness is the joke. |

The co-pilots differ in personality and wording, not in the facts. All of them read the same numbers.

## Ways to load a conversation

- **Sample chats:** The Slow Fade, New Crush, Mom vs. Theo, Roommate Cold War (all fictional).
- **Write one live:** play both sides and choose how long each reply took.
- **Upload:** paste a WhatsApp export or `[YYYY-MM-DD HH:MM] Name: text` lines, or upload screenshots.

**Privacy:** names are replaced with "You" and "Them". Dates and times are kept.

## How the analysis works

| Signal | Face-to-face cue it stands in for | How it's measured |
|---|---|---|
| Reply time | pauses | Median time before the other person replies (under 8 h) |
| Message length | effort | Average words per message |
| Warmth | energy, tone of voice | Positive words, emoji and `!` add; hedges ("maybe", "busy") and curt "fine." replies subtract |
| Questions | interest | Share of messages with a `?` |
| Texts first | effort | Share of conversations they start (first message after an 8 h gap) |
| Messages a day | overall interest | Messages per day |

The chat is split in half by time, and each signal is compared from the first half to the second. Big changes decide the verdict: **fading, warming up, steady, cold front** (both people cooled) or **mixed**.

## AI features

When the page is opened as a Claude artifact, the co-pilot uses Claude to answer questions, decode single messages, and read screenshots. Everywhere else (GitHub Pages, locally) it falls back to answers built from the numbers, and screenshot upload is turned off. To make the AI features work outside Claude, add a small server that calls an LLM API and keeps the API key off the front end.

## Project structure

```
between-the-lines-v2/
├── index.html          # The whole app: layout, styles, analysis, co-pilots
├── docs/screenshot.png
├── README.md
└── LICENSE
```

## Roadmap

- [ ] Real sentiment model in place of the word list
- [ ] Backend for AI answers outside Claude
- [ ] iMessage, Instagram and Discord imports
- [ ] Detect *when* a change happened, not just first half vs. second half
- [ ] Test the verdicts against chats people have labeled by hand

## Disclaimer

The co-pilot reads patterns, not minds. Texting habits are clues, not proof of how someone feels. Use the reading to start a real conversation. Please don't commit real conversations to this repo.

## License

[MIT](LICENSE)
