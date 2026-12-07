# The repo is IPO Countdown now (2026-12-07)

Astra, 2026-12-07: "Also, on the GitHub, it shouldn't be AI IPO countdown. It should just be IPO The name of the repo,
that is. countdown."

- The repo is `findastra/ipo-countdown` (was `findastra/ai-ipo-countdown`), and the README and AGENTS.md titles are
  "IPO Countdown". The apps keep their names: Anthropic IPO Countdown and OpenAI IPO Countdown.
- Links use the new address: the Download buttons, the app READMEs, both controls pages (now "IPO Countdown on
  GitHub ↗") and `package.json`'s name.
- The count pictures load from `raw.githubusercontent.com/findastra/ipo-countdown/...` (`ART_BASE` in each app's
  `src/countdown-art-20261115.js`). The old address still serves the same pictures: GitHub answers for a renamed
  repo, checked on 2026-12-07 with a cache miss. So copies already downloaded keep their count. Never make a new repo
  called `ai-ipo-countdown`: that would end it.
- Both downloads rebuilt with `node scripts/package.mjs`. Inside them, only the three files above changed, plus the
  line endings of `src/server-20261115.js` and `src/presence-runtime-20261127.js`: the 2026-11-27 build had Windows
  (CRLF) endings in those two, and the rebuild gives them the LF the repo keeps. Their code is the same.
- Not changed: the dated `changes/` notes (they describe the past) and the README's two app pictures, taken on
  2026-11-15, whose small print still says "AI IPO Countdown on GitHub".
- `CLAUDE.md` still names the PC folder `ai-ipo-countdown`, because that is where the repo is on Astra's PC. The folder
  follows the repo name through File Master, with her OK ([hub #615](https://github.com/findastra/astras-pet-os/issues/615)).

Claude Opus 5.5 (`claude-opus-5-5`).
