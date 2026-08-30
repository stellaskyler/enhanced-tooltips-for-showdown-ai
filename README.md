# Safari Extension: Enhanced Tooltips for Showdown
A Safari Addon that enhances the tooltips on [Pokemon Showdown](http://play.pokemonshowdown.com/)  by displaying additional information:

- Type weaknesses and respective multipliers
- Move type and category (physical or special) icons
- Move base power
- Click Pokemon name to open their Smogon page in a new tab
- Height and weight
- Damage calculator, courtesy of [Showdex](https://github.com/doshidak/showdex)
- Base stats

Additionally, this includes the very useful functionality from [Pokémon Showdown Randbats Tooltip](https://www.smogon.com/forums/threads/pokémon-showdown-randbats-tooltip.3686306/).

### Installation
Available for iPhone, iPad and Mac.

[![Download on the App Store](screenshots/download-on-the-app-store.svg)](https://apps.apple.com/de/app/enhanced-tooltips-for-showdown/id1612964050?l=en)

### Contributing
Bug reports and pull requests are welcome!  If you'd like to request a feature, please open an issue.  This project is intended to be a safe, welcoming space for collaboration.

### This code is so messy!
This repository incorporates code from multiple plugins:
- [Showdex](https://github.com/doshidak/showdex)
  - Provides the damage calculator
  - Responsible for most of the code and structure in this repository
- [Enhanced Tooltips](https://github.com/rowin1/Pokemon-Showdown-Enhanced-Tooltips)
  - Provides type weaknesses, move details, etc.
  - Responsible for `src/{index.js, chrome, css, firefox, icons}`
    - `index.js` is loaded by `src/main.ts`
- [Randbats Tooltips](https://addons.mozilla.org/en-US/firefox/addon/pkmn-randbats-tooltip/)
  - Provides information about randbat sets
  - Responsible for `src/index-randbats.js`
      - `index-randbats.js` is loaded by `src/main.ts`

### Local Development

Showdex v1.4+ needs Node 24 and pnpm:

```bash
brew install node@24
brew unlink node@24 # to not let it be the default on the system
export PATH="/opt/homebrew/opt/node@24/bin:$PATH"
corepack enable
pnpm install && pnpm build:chrome
```

(`./build-cbruegg-mac.sh` does the same thing.)

This will create a `dist/` folder. The Xcode project in `src/safari` references files from the dist folder and can then be used to build the Safari extension. After that, make sure to configure Safari to allow unsigned extensions and enable the extension in Safari's preferences.

Note that the Safari extension is built from the **chrome** target — the webpack config keeps the MV3 fields Safari needs (see the `case 'chrome':` block in `webpack.config.js`). There is no separate `safari` build target.

#### Running it on an iPhone

iOS has no way to load an unpacked extension: a Safari web extension has to be wrapped in a native app and installed through Xcode. So the loop is:

1. `pnpm build:chrome` on a Mac.
2. Open `src/safari/Pokemon Showdown Enhanced Tooltips/Enhanced Tooltips for Showdown.xcodeproj`.
3. Pick the **iOS** target, select your iPhone, set a signing team (a free Apple ID works — the build just expires after 7 days), and Run.
4. On the phone: **Settings → Apps → Safari → Extensions**, enable the extension, and grant it permission on `play.pokemonshowdown.com`.

## AI Advisor

The AI Advisor adds a panel to the Calcdex that tells you what to do on the current turn — either a move to click or a Pokémon to switch to — with the reasoning behind it.

### How it works

It's split deliberately into two halves:

1. **The numbers are computed locally, exactly.** Before anything is sent anywhere, the extension runs the Showdown damage calculator (`@smogon/calc`, the same engine behind the rest of the Calcdex) over every one of your moves against their active Pokémon, every move they might use against you, and every switch-in you could bring in. That produces real damage rolls and KO chances.
2. **Only the decision is delegated.** Those exact numbers, plus the field state, hazards, speed order and what's been revealed, are sent to Claude, which picks a line and explains it.

The model is explicitly told to treat the calculated damage as ground truth and never to estimate it itself. This matters: LLMs are unreliable at arithmetic and very good at judgement, so the split plays to each half's strengths.

### Setup

1. Get an API key from [console.anthropic.com](https://console.anthropic.com).
2. Open Showdex settings → **AI Advisor**.
3. Turn on **Show AI Advisor** and paste your key.

By default nothing is sent until you tap **What do I do?**. Turn on **Auto-Ask Each Turn** if you'd rather it fire automatically whenever the turn changes — convenient, but you pay for a request every turn, including the obvious ones.

### Settings

| Setting | What it does |
| --- | --- |
| **Model** | `claude-opus-5` (default, best play) or `claude-sonnet-5` (cheaper & quicker, weaker in messy positions). |
| **Thinking** | How long the model deliberates: Quick / Normal / Deep / Max. Normal is a good ladder default; Max is worth it in games where a few seconds don't matter. |
| **Auto-Ask Each Turn** | Requests advice automatically on every new turn. |
| **Show Reasoning** | Shows the explanation, expected opponent play and the main risk. |
| **Show Alternatives** | Lists the lines that were considered and rejected. |
| **Show Token Usage** | Displays tokens per request so you can track what a game costs. |

### About your API key

- It's stored on your device only and sent only to `api.anthropic.com`.
- It is **deliberately excluded from exported/dehydrated settings**, so you can't leak it by sharing your settings string with someone.
- Showdex runs inside Showdown's own page context, so treat the key the way you'd treat one pasted into any web app: **use a dedicated key with a spend limit rather than your main one.**

### A note on fair play

This is an *advice* panel — it tells you what to do, you still play the game. It does not read your opponent's hidden information (it only ever sees what the Showdown client already shows you), and it does not click anything for you. Automating actual play would violate [Pokémon Showdown's rules](https://pokemonshowdown.com/rules), so it's not something this extension does.

### Special Thanks
Special thanks to [Karl Hughes](https://github.com/karllhughes), [rowin1](https://github.com/rowin1/Pokemon-Showdown-Enhanced-Tooltips), pkmn.cc, doshidak and any other developers of Showdex.

### License
GNU AGPL (as required by Showdex)