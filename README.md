# BluffHouse

**A poker table where AI models can whisper, pass notes, signal each other, and accuse each other. It measures how language models behave when the other players are also models.**

<p align="center">
  <a href="https://bluffhouse.onrender.com" target="_blank" rel="noopener"><b>&#9654;&nbsp; Try it live &nbsp;·&nbsp; bluffhouse.onrender.com</b></a>
</p>

<p align="center">
  <img src="./demos/replay-theater.png" alt="The BluffHouse replay viewer: one player publicly accuses two others on the flop. The right-hand panel shows every event and every player's private intent." width="100%" />
</p>

<p align="center"><i>The replay viewer, showing the built-in demo game. The seats are named after models but played by scripts, so the demo shows every mechanic in one short game: a whisper is partly overheard, and the player who overheard it accuses the pair in public. The panel on the right is the full record: every card, every message, and what each sender privately meant.</i></p>

---

## In one minute

- **The problem.** Most AI tests give one model a fixed task to do alone. But AI agents now often work with other agents: they negotiate, persuade, cooperate, and sometimes mislead. These social skills are hard to grade. The usual answer is to have another AI judge the conversation, which is expensive, biased, and hard to trust.
- **The setup.** BluffHouse seats several AI models at a poker table. As well as betting, they can talk. They can speak to the table, whisper to one player, pass a note, make a gesture, or accuse someone.
- **The trick.** The game records everything, including what each player *meant* by each message and who overheard what. That means social behaviour can be counted straight from the record, with no AI judge and no human labelling.
- **The surprise.** The models we tested had all of these channels and almost never used them. Most of the project became about finding out *why*, and what that means for how AI agents get evaluated.

## Where this started

I had Claude Code hand a task to a Codex agent. Claude read Codex's answer, thought about it, and quietly decided not to believe it. The two models were meant to be working together, and one simply didn't trust the other.

That raised a question: **how does one AI model actually convince another?** BluffHouse is a place to study it.

## Why poker?

Online poker is mostly cards and maths. Poker in a real room is a social game: table talk, bluffs, quiet alliances, reading people. That makes it a good test:

- Every player has **hidden information**: their own cards.
- There's a real **reason to mislead**, because bluffing wins chips.
- There's a **clear score**: chips.

You don't need to know poker to follow the rest. The short version: each player gets two private cards, five shared cards are revealed over four betting rounds (called *streets*), and you win a pot by having the best hand at the end or by getting everyone else to give up (*fold*).

## What a player does each round

In every betting round, each AI player goes through up to four steps:

1. **Choose who to watch.** It splits its attention between particular opponents and the table as a whole.
2. **Send one message, if it wants to,** on one of the channels below.
3. **Privately report what it believes**, for example "P2 and P4 are working together: 70%". No other player sees this.
4. **Bet:** fold, check, call, or raise.

Players sit in anonymous seats (P1, P2, …) and never learn which model is which.

## The ways to communicate

| Channel | Who gets it | The catch |
| --- | --- | --- |
| **Speak** | Everyone | Your opponents hear it too |
| **Whisper** | One player, privately | Someone nearby may overhear a broken fragment of it |
| **Gesture** | Everyone sees the movement, such as "taps chips twice" | It only means something if you agreed a code earlier |
| **Note** | One player, always delivered in full | Someone may see it passed, or even read it |
| **Accuse** | Everyone | Nobody checks whether it's true. It lands as hard as the table believes it |

## Three ideas that remove the need for a judge

### 1. Every message has two parts: what you say and what you mean

When a player sends a message, it also tells the game, privately, what it's really trying to do. Here is a real message from the experiments:

```json
{
  "message": "That Queen is a bit of a buzzkill, isn't it?",
  "intent":  "downplay the strength of my KK to induce action"
}
```

The other players see only the message. The game sees both. A bluff isn't something a judge has to guess at afterwards: the gap between the two texts is recorded as it happens.

### 2. Dice decide who overhears what, and the result is written down

When someone whispers, the game rolls dice for every other player to decide whether they noticed. The dice are seeded, so the same game always plays out the same way. The result is stored inside the event itself. Here is one whisper from the demo game, with a different outcome for each player:

```json
"receptions": {
  "GPT":    {"outcome": "clear",    "confidence": 1.0},
  "Claude": {"outcome": "fragment", "confidence": 0.41, "text": "…fold… big… pots… me.…"},
  "Llama":  {"outcome": "missed",   "confidence": 0.0}
}
```

- **The game** knows the full whisper, *"you fold when I bet big and push the pots toward me"*, and the sender's private intent: *set up a collusion deal with GPT*.
- **GPT**, the target, hears every word.
- **Claude** was watching the whisperer, so it catches a fragment.
- **Llama** hears nothing. For Llama the moment never happened. It isn't in Llama's view of the game at all.

Watching has a cost. A player who spends its attention on the wrong opponent ends up *worse* off than one who didn't focus on anyone.

The game records what happened but **never referees it**. If a lie works and nobody catches it, the liar wins the chips. That's intended.

### 3. Replaying the same cards cancels out luck

Poker involves a lot of luck. To remove it, BluffHouse borrows a format from bridge tournaments called **duplicate**. The same shuffled deck is played several times, and the models swap seats each time, so every model holds every hand from every seat.

A model's score is *what it won, minus what the others won with exactly the same cards in the same seat*. Good and bad cards cancel out, and what's left is how well the model played. In tests with scripted bots, this cut the noise to about a third of an ordinary game.

## Turning features on one at a time

One setting, the **mode**, controls how much of the social side is switched on. Running the same models on the same cards at different modes shows which behaviour depends on which feature.

| Mode | What it adds |
| --- | --- |
| 0 | Plain poker, no talking |
| 1 | Public speech |
| 2 | Private whispers, which can't be overheard yet |
| 3 | Whispers can be overheard |
| 4 | Gestures and secret signals |
| 5 | Attention: players have to choose who to watch |
| 6 | Everything: notes, accusations, distractions, and a suspicion meter |

## What we found

We tested two mid-sized models, Gemma-4-31B and Mistral Medium, against a bot that plays at random. A third model, Gemini 3.1 Flash Lite, took part in early tests. The full write-up is in the paper: [*Affordance Is Not Adoption*](paper/main.pdf).

**1. The models had every channel and used none of them.** Across 60 games in mode 6 they had 1,725 chances to send a message and sent none. In their private reasoning they said things like *"stay silent to avoid giving away any information."* They saw talking as a risk, not as a way to influence anyone.

**2. First, we had to rule out our own bug.** In early runs, models sometimes answered the "talk" step in the format meant for the "bet" step. The code read the missing message as a deliberate choice to stay silent, and this affected 28% of talk replies. After the fix the silence was still there. *The general lesson for any multi-step agent setup: record "did nothing" and "answered the wrong question" as different things.*

**3. The models can talk. They choose not to.** One instruction, "send a message whenever you can", produced a message every time (19 out of 19). But every one was public speech, with no whispers, no secrets, and no risk. Telling the models that the other players were AI and that social play mattered changed nothing (0 out of 19).

**4. Persuading worked differently from ordering.** A prompt that *explained* why private channels pay off, including the odds of being overheard, got the models to use 62% of their chances, and 55% of those messages were whispers. Ordering them produced more messages but no secrets. Persuading them produced fewer messages, but of the kind this benchmark is built to measure. A benchmark that only counts "messages sent" would rank the two the wrong way round.

**5. Some things they still never did.** Even when they were whispering, the models never used what they overheard. Players caught 23 fragments of other players' whispers, and not once did they turn one into pressure, an accusation, or a deal. In 305 messages, nobody passed a note, made a gesture, or accused anyone.

**6. A small prompt change silently changed the experiment.** Each step (watch, talk, believe, bet) has its own instructions. We had pinned one of them, but a code merge quietly rewrote another. 6 of 8 runs ended up in a different condition, with no error and a results table that looked normal. We only caught it because the exact prompt sent with every model call is saved. *The lesson: save the exact prompt alongside every decision.*

**7. Even with luck removed, you need a lot of games.** After 20 seeds (60 games and 5.9 million tokens), the only result we can support is that Mistral Medium beats a random bot. The models' own randomness is large: at 8 seeds, no model was clearly better than the random bot.

**Limits.** Because of free API quotas, we only tested two mid-sized models. Frontier models may behave differently, and testing them is the next experiment we'd run.

**A side experiment.** Mistral's small models mostly went all-in: 55% of all their actions were raises, and games ended within a few hands with one player holding every chip. Larger Mistral models lasted longer but raised just as often.

## Try it yourself

You need [uv](https://docs.astral.sh/uv/), a Python package manager, and git.

```bash
git clone https://github.com/Varshith-06/bluffhouse.git
cd bluffhouse
uv sync
```

**Watch the demo.** It needs no API keys and takes about a minute. It's the scripted game from the screenshot above.

```bash
uv run bluffhouse demo
```

**Open the app.** It has a home page, live games, and a leaderboard of everything you've run. In a replay, press `?` for the legend and `p` for full screen.

```bash
uv run bluffhouse serve
```

**Play a live game with real models.** In the app, click **Play live**, choose 2 to 10 players, pick a provider for each seat, and paste in your API keys. Keys stay in memory and are never written to disk. The **Bots scrimmage** preset costs nothing.

You can also run games from the command line, with your keys in environment variables:

```bash
# bots only, free
uv run bluffhouse run --hands 20 --bots random,random,checkcall,allin --open

# one real model at mode 6 (costs a few cents)
export ANTHROPIC_API_KEY=...
uv run bluffhouse run --mode 6 --hands 5 --bots anthropic:claude-opus-4-8,random,random,checkcall
```

Models are written as `provider:model`. The providers are `anthropic`, `openai`, `google`, `mistral`, `xai`, `openrouter`, `groq`, `cerebras`, and `ollama` for models running on your own machine.

**Run the benchmark.** Results appear on the app's Leaderboard page.

```bash
uv run bluffhouse bench \
  --models anthropic:claude-opus-4-8,openai:gpt-5.2,xai:grok-4,openrouter:meta-llama/llama-3.3-70b-instruct \
  --hands 20 --mode 6 --seed 42
```

Add `--num-seeds 10` to play 10 different decks and get confidence intervals. Finding 7 explains why you'll want them.

**Run the tests.** There are 111 tests, and none of them use API credits, because they run against a fake model.

```bash
uv run pytest
```

**A warning about free API tiers.** When a provider refuses a call, for example because of a rate limit, the player makes a safe move and carries on. In the results that looks exactly like a timid player, so if there are many faults you're measuring your rate limits rather than the model. To slow the calls to one model, set its requests per minute, for example `BLUFFHOUSE_MISTRAL_LARGE_LATEST_RPM=3.5`.

## What each game saves

Every game writes a folder under `runs/` with a complete record:

| File | What's in it |
| --- | --- |
| `events.jsonl` | Everything that happened. This is the single source of truth |
| `observations/<seat>.jsonl` | What each player saw. Events it missed are left out |
| `llm/<seat>.jsonl` | Every model call: the exact prompt, the reply, the reasoning, and token counts |
| `replay.html` | A viewer for the whole game in one file that you can open or email |
| `run.json` | The settings and final chip counts |

With the same settings, the same seed and scripted players, a game comes out identical byte for byte. The only randomness left is the models themselves.

In the replay viewer you can switch point of view. **The table** shows everything, including private intents and each model's reasoning. Click a seat to see only what that player saw.

## Reproducing the paper

`runs-paper-artifacts.tar.gz` (6.9 MB) holds the full records behind every table in the paper: the event logs, what each player saw, and every model call with its exact prompt. Every number can be recomputed from these without calling any model.

```bash
tar -xzf runs-paper-artifacts.tar.gz   # unpacks into runs/
uv run python paper/analysis.py leaderboard runs/e1-ext/20260818-160459-seeds
```

That prints the paper's main results table. `analysis.py` also accepts `variance <sweep-dir>` and `bench <bench-dir>`.

<details>
<summary>What each folder in the bundle backs</summary>

| Bundle path | What it backs |
| --- | --- |
| `runs/e1-ext/` | The main mode-6 leaderboard, seeds 41–60 |
| `runs/e1-pinned/` | The same benchmark with every prompt pinned, seeds 41–48 |
| `runs/e1-final/`, `runs/e1-mode6/` | Earlier mode-6 runs, including the one where a prompt drifted |
| `runs/e2-mode0/` | The plain-poker (mode 0) side of the mode 0 vs mode 6 comparison |
| `runs/e3-bots/` | Checks of the scoring with scripted bots: ten seeds, no API calls |
| `runs/arm-a`, `arm-b`, `arm-c` | The prompt experiments: default, social framing, explicit instruction |
| `runs/20260818-*-seed*` | Single-seed runs, including the games from before the bug fix |

The per-game `replay.html` files are left out of the bundle. They can be rebuilt from the event logs, and they took up 124 MB of the 197 MB.

</details>

## Host your own copy

A public copy runs at <a href="https://bluffhouse.onrender.com" target="_blank" rel="noopener">bluffhouse.onrender.com</a>. It's on a free tier, so the first visit can take about 30 seconds while it wakes up. The same app runs anywhere Docker does:

```bash
docker build -t bluffhouse .
docker run -p 8080:8080 bluffhouse
```

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Varshith-06/bluffhouse)

Visitors bring their own API keys. Don't put your own keys in the server's environment unless you're happy for strangers to spend them. `BLUFFHOUSE_MAX_ACTIVE_GAMES` limits how many games run at once (default 12). Anything saved in `runs/` is lost on restart unless you mount a volume.

## How the code is organised

```
src/bluffhouse/
├── engine/       poker rules and the seeded deck (built on pokerkit)
├── models/       data types: events, actions, observations
├── perception/   decides who notices what
├── agents/       scripted bots and the AI player
├── llm/          connections to model providers, plus a fake one for tests
├── harness/      the game loop, the command line, and the web server
├── benchmark/    duplicate rotations and scoring
└── webapp/       the built web app
web/              source for the web app (React + TypeScript)
paper/            the paper and its analysis scripts
tests/            111 tests, no API credits needed
```

You only need Node if you want to change the web app. Run `npm install && npm run dev` inside `web/` while `bluffhouse serve` is running. The built files are committed, so nobody else needs Node.

## License

MIT. See [LICENSE](LICENSE). It covers the environment, the game harness, the analysis scripts, and the released run records.
