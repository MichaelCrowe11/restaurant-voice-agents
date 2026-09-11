# restaurant-voice-agents

A Node command-line demo of eleven scripted restaurant staff personas, with optional ElevenLabs text-to-speech for their canned lines.

## Status

experimental

One commit, dated 2025-09-14. No work since. The code installs and the command-line entry runs (checked 2026-09-10, Node v26.5.0). The personas reply with fixed strings picked by keyword match. Speech is written to an mp3 file and never played. This was a demo, not a finished tool.

## Install and first run

Requires Node. There is no lockfile; `npm install` resolves from `package.json`.

```
npm install
node src/cli.js --help
```

Output on 2026-09-10:

```
Usage: restaurant-agents [options] [command]

ElevenLabs voice-first restaurant management team

Commands:
  start [options]   Start the restaurant voice agent system
  list              List all available agents
  deploy [options]  Deploy agents to a restaurant scenario
  config            Configure ElevenLabs API and agent settings
```

`node src/cli.js start` loads the eleven personas and opens an interactive picker. Without an ElevenLabs key it prints a warning and continues in text-only mode.

## What runs today

- `start`: builds the eleven `Agent` objects from `src/agents/definitions.js`, tries to read `ELEVENLABS_API_KEY` from a `.env` in the working directory, then shows a checkbox menu (`src/cli.js`, `src/cli/display.js`).
- `deploy`: prompts for a restaurant type and seat count, writes six default scenario JSON files to `./scenarios/`, and picks a persona set from them (`src/config/ScenarioManager.js`).
- `config`: prompts for an ElevenLabs key and model name and writes them to `./.env` in plain text (`src/voice/VoiceService.js`).
- `list`: prints a header and nothing else. It never calls `AgentManager.initialize()`, so the agent map is empty. Known bug.
- Speech: `VoiceService.synthesizeSpeech` posts text to the ElevenLabs text-to-speech endpoint with one of ten hard-coded stock voice ids and saves the result to `./temp/voice_<timestamp>.mp3`. Nothing plays it.
- Replies: `Agent.generateResponse` matches a few keywords (`?`, `please`, `problem`) and returns one of four template strings per persona. There is no language model and no conversation state.
- Tests: none. `npm test` runs `node --test` against no test files.

## Roadmap

No one is working on this. If it is picked up, the first fixes in the code are: make `list` call `initialize()` before printing; play the generated audio instead of leaving it in `temp/`; replace the keyword templates in `Agent.js` with real dialogue handling.

## Limits

- Not a restaurant management system. It takes no orders, reservations, payments, or inventory.
- The personas do not understand text. Their answers are fixed strings.
- With a configured key, `start` and speech calls hit the ElevenLabs API and use paid credits. `config` stores that key unencrypted in `./.env`.
- No tests, no CI, no releases.

## License and contact

MIT. See LICENSE.

Contact: michael@crowelogic.com
