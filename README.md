# WonderSwan translations in progress

Who is translating which WonderSwan or WonderSwan Color game right now, so two of us do not spend a week
(and a lot of AI usage) on the same game. Check here before starting a game; put your name on it when you
start; take it off when you release or give up.

Finished patches are not listed here. They are in
[WonderSwan_bps_repo](https://github.com/mariovirgili/WonderSwan_bps_repo/blob/main/TITLES.md), which finds
them by itself every day.

## In progress

<!-- board:start -->
| Game | System | Who | Language | Status | Since | Last update | Patches already out | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Digimon Adventure Campaign** | WonderSwan | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-09 | 2026-12-09 | [PokemonGoDB English v1.0](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/digimon-adventure-campaign-v1.0) |  |
| **Judgement Silversword - Rebirth Edition** | WonderSwan Color | [mariovirgili](https://github.com/mariovirgili) | English | working | 2026-12-25 | 2026-12-25 | [mariovirgili English v2](https://github.com/mariovirgili/WonderSwanColor-AI_Translation/releases/tag/JSS_Arrange_2.7) |  |
| **Keiba Yosou Shien Soft - Yosou Shinkaron** | WonderSwan | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-10 | 2026-12-10 | [PokemonGoDB English v1.1](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/keiba-yosou-shinkaron-v1.1) |  |
| **Shanghai Pocket** | WonderSwan | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-10 | 2026-12-10 | [PokemonGoDB English v1.0](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/shanghai-pocket-v1.0) |  |
| **Shougi Touryuumon** | WonderSwan | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-10 | 2026-12-10 | [PokemonGoDB English v1.0](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/shougi-touryuumon-v1.0) |  |
| **Soccer Yarou! - Challenge the World** | WonderSwan | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-10 | 2026-12-10 | [PokemonGoDB English v1.0](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/soccer-yarou-v1.0) |  |

6 games in progress. ⚠️ = no update for more than 30 days: ask before assuming it is still being worked on.
<!-- board:end -->

The table is redrawn about a minute after every change to [`claims.json`](claims.json).

## No translation needed

Games that were checked and turn out to be in English already, so there is nothing to translate. Do not claim
these unless you find Japanese text the check below missed.

| Game | System | Checked by | Date | What was checked |
| --- | --- | --- | --- | --- |
| **Crazy Climber** (Japan), checked on a copy with CRC32 `C995274B` (No-Intro lists `0CB57376`) | WonderSwan | [PokemonGoDB](https://github.com/PokemonGoDB) | 2026-12-04 | The only font is A-Z, digits and symbols; no Japanese text in the ROM. Seen: power-on demo, both modes (Arcade and WonderSwan), the top of all four buildings in both modes (helicopter, next building), two-player screens, game over, high-score name entry, and every graphics tile in the ROM. |
| **GunPey** (Japan), CRC32 `A1656BBB` | WonderSwan | [PokemonGoDB](https://github.com/PokemonGoDB) | 2026-12-04 | Every word is English lettering drawn as pictures; no font or text strings in the ROM. Seen: power-on demo, every mode (Endless, Stage, Puzzle, Free, Story), all 14 story scenes and the ending, results, records, cleared stages, CONGRATULATIONS!, two-console link play (character select, handicap, WIN/LOSE, RESULT), and all 83 compressed graphics. |
| **Tetris** (Japan), CRC32 `7B0CAEA9` | WonderSwan Color | [PokemonGoDB](https://github.com/PokemonGoDB) | 2026-12-04 | Every screen in English: power-on and demo, all menus and options, Marathon, 40 lines and 3 min play, pause, game over, results, new-record name entry (A-Z, 0-9 and symbols only), all three rankings, credits, and two-console VS play. No Japanese text in the ROM and none in the graphics seen. |
| **Wasabi Produce - Street Dancer** (Japan), CRC32 `1860B655` | WonderSwan | [mariovirgili](https://github.com/mariovirgili) | 2026-12-08 | Confirmed by mariovirgili to be fully in English already, so there is nothing to translate. |

## What people want

Anyone can vote for the games they want translated at
[Retro Retold](https://retroretold.com/games/?show=open). No account is needed. You get one vote per
game. That page shows the claims below beside each game. `python3 claim.py wanted` prints the totals with each
game's state (`FREE`, `TAKEN by …`, `ALREADY TRANSLATED by …`); programs can read
`https://retroretold.com/api/wanted.json`.

## Using it

Get the one file you need (Python 3.8 or newer, no packages):

```bash
curl -fsSLO https://raw.githubusercontent.com/PokemonGoDB/wonderswan-claims/main/claim.py
```

| You want to | Run |
| --- | --- |
| See everything in progress | `python3 claim.py list` |
| Know whether a game is free | `python3 claim.py check "Blue Wing Blitz"` |
| Put your name on a game | `python3 claim.py claim "Blue Wing Blitz"` |
| Say you are still on it (refreshes the date) | `python3 claim.py claim "Blue Wing Blitz"` again |
| Pause it, or leave a note | `python3 claim.py claim "Blue Wing Blitz" --status paused --note "back in December"` |
| Take your name off | `python3 claim.py done "Blue Wing Blitz"` |
| See what people want most | `python3 claim.py wanted` (add `--free` for games nobody has claimed or translated) |

The game can be a full title, part of one (`"blue wing"`), or the ROM's CRC32. For a language other than
English add `--lang Spanish`; two people can hold the same game in different languages.

`check` also looks in the patch catalog and ends with one of three answers:

| Answer | Exit code | Meaning |
| --- | :---: | --- |
| `FREE` or `YOURS` | 0 | Nobody else has claimed it and no patch in that language is out. |
| `TAKEN` | 1 | Someone else is working on it. Do not start; ask them. |
| `FREE, BUT ALREADY TRANSLATED` | 2 | Nobody is working on it, but someone has released a patch in that language. |

## Contributor pilot

Reading is public. [Apply for access](https://github.com/PokemonGoDB/wonderswan-claims/issues/new?template=access.yml)
to manage your own projects. No repository write access is needed.
Update your copy once with the download above or `git pull --ff-only` in a clean clone.
Sign in with `gh auth login` or use a token with Issues read and write permission.

Writes open **public GitHub issues**. Keep private details out of notes. The bot processes only the
original body. Editing or reopening a request will not apply it again. The CLI prints a link and waits
up to about two minutes. Check that link before retrying.
A preview that would require review closes automatically. Submit without `--dry-run` to request review.
Exit codes are 0 for accepted, 1 for taken,
3 for review, 70 for errors or rejection and 75 for pending. Try a preview without publishing changes:

```bash
python3 claim.py --dry-run claim "Blue Wing Blitz"
```

- Claim, refresh, pause and drop your own projects. Use plain text notes. Shared claims
  (`--anyway`), links in notes and more than ten current claims by default need review.
- Use `done` after publishing. The separate WonderSwan catalog tracks releases.
- For other sources or exceptions, a maintainer reviews the open issue. Without the CLI,
  open a regular issue describing your project or correction.

### Maintainers

Verify the application author and repository ownership. Use `gh api users/LOGIN --jq .id`
and `gh api repos/OWNER/REPO --jq .id` to obtain numeric IDs. Add the account to
[contributors.json](contributors.json) with a stable `who`, unique alternative `credits`
and exact release repository names mapped to IDs. Keep names unique ignoring case.
Remove the entry to disable automated requests. GitHub write access is separate. Source checks establish provenance, not file safety.

For exceptions, apply a reviewed correction manually or register a new source and have the
contributor resubmit. Closing or editing the issue never authorizes a change. Check the
board before retrying a failed run.

## For your AI agent

Paste this into the instructions your agent reads at the start of a session (`AGENTS.md`, `CLAUDE.md`, or
the custom instructions of your tool):

```text
Before starting work on any WonderSwan game, run
    python3 claim.py check "<game title>"
(claim.py: https://raw.githubusercontent.com/PokemonGoDB/wonderswan-claims/main/claim.py).
- Exit code 1 (TAKEN): stop. Do not start the game. Tell me who has it.
- Exit code 2 (ALREADY TRANSLATED): stop and ask me whether to go on.
- Exit code 0: run  python3 claim.py claim "<game title>"  and start only after it is accepted.
While working on a game for more than a few weeks, run the claim command again to refresh the date.
When the patch is released, or the game is abandoned, run  python3 claim.py done "<game title>".
When I ask what to translate next, run  python3 claim.py wanted --free  and show me the list.
```

## Rules

1. Check before you start, claim when you start. A claim is one line; a duplicated game is days of work.
2. One claim means "I am working on this now or will this month". Do not reserve a backlog.
3. A claim with no update for 30 days is marked ⚠️. Ask its owner; if they do not answer in a week, the game
   is free.
4. Release or give up: take your name off. The patch catalog picks the release up within a day.

## Files

- `claims.json`: the list. One block per game and language.
- `claim.py`: the command above.
- `titles.json`: the 448 released titles and their ROM checksums (plus four other dumps that patches are made
  for, marked with a `note`), taken from
  [WonderSwan_bps_repo](https://github.com/mariovirgili/WonderSwan_bps_repo) (No-Intro names).
- `.github/workflows/board.yml`: checks `claims.json` and redraws the table above.

For programs: `https://raw.githubusercontent.com/PokemonGoDB/wonderswan-claims/main/claims.json`.
