# herdr-bots

A Bots section under Spaces lists long-running agent bots (Claude Code, Codex, …) and rooms of bots. Clicking one opens a floating chat
window that reads like a messenger: your bubbles right, the bot's Markdown replies left, its state live.

![herdr-bots](preview.png)

## What you see

- Sidebar (layout `bots`, Herdr's `main` tree): Spaces, then a `bots` block of 230px, then Agents.
  - "Bots" header (11.5px, `dim`) with a settings button (a 220×160 popup of sorts: Agent Activity, Recent, Name,
    Manual, kept in `localStorage`), `+` (new bot, inline name input; the new bot's chat opens) and a fold chevron.
    A search input below matches names by word prefix, ignoring case; `Esc` clears it.
  - One 44px row per bot: 16px lamb icon in a 1px ring of the bot's color, title (`foreground`, or `muted` when off)
    with a short age (`now`, `5m`, `3h`), a second line (11.5px) of the first that applies: needs you, what the working
    bot reports, its last reply (`botsagent activity`), its schedule. A count badge of `blocked` terminals under the
    bot, a 6px dot: `blocked` "needs you", `working` "working", `done` "done", hollow ring when off. The order holds
    while the pointer is over the list. Double-click the title to rename (Enter or blur saves, `Esc` cancels).
    Right-click: a 240×132 popup with Open chat, Rename, Remove bot (asks once more, in `blocked` color). With no bots,
    a card "Your AI teammate" with a New bot button.
  - "Rooms" header with `+` (creates an untitled room at once), one row per room: overlapping 14px dots of member colors,
    title ("Untitled room" in `muted` when empty), an unread count, a dot in `working` or `blocked` when a member is or
    a bot asked `@user`. Right-click: Open, Rename, Leave room (asks once more).
  - Labels are English, or Korean when it is the first macOS language (`defaults read -g AppleLanguages`).
- Bot chat window (`kind: "window"`, 520×680, key `chat-<bot>`): 52px header with the lamb and a status badge, title,
  model chip (agent, model and effort), "Chats", "Terminal", `–` minimize (to 320×52) and `✕`. Messages in a 760px column with date dividers;
  your bubble `selected`, 18px radius; bot rows: 28px lamb, name, a tool chip "▸ N tool calls · names" that unfolds
  one line per call; time and "Copy" show on hover; "Worked for 2m 5s" after a finished turn; a working line; a blocked
  card. An empty chat shows a 56px lamb, the name and the first paragraph of `SOUL.md`; "Loading chat…" and "Couldn't
  read this chat" with Try again. A round `↓` (Jump to latest) shows when scrolled up. Composer: auto-growing textarea
  (2–8 rows), one button: send `↑`, or stop `■` while working and the draft is empty; `Esc` stops, `↑`/`↓` recall
  earlier prompts.
- Room window (620×720, key `room-<room>`): title, member dots, "N bots", "N need you · M working", "+ Add bot". Bot
  bubbles in a 6% tint of the bot's color, name in that color, a 26px lamb in a 2px ring. A working or waiting member's
  status line has a `■` that interrupts only that member. Hand-offs show as a pill "A asked B · n/3" (rounds). Mentions in messages are
  links (`bot:<id>`) that open that bot's chat. Composer mention buttons (and `@everyone`) are outlined in the bot's
  color and insert a colored token at the end; the draft is kept per room in `localStorage`. "Loading group…", and a
  "Jump to latest ↓" pill when scrolled up.
- Colors: Okabe-Ito `#0072B2 #E69F00 #009E73 #CC79A7 #D55E00 #56B4E9` by bot id order.

## How it behaves

- working: the window shows "Working · m:ss · <what the bot reports> · N workers running"; blocked: a card with the bot's
  question and "Answer in terminal" (`terminal.peek`); done/idle: nothing extra.
- Sending: the bubble appears at once ("sending"), `hc send` runs in the background; an off bot is started first.
- New replies scroll to the start of the reply and your message to the end, only when the view was at the end.
  The transcript is the last 800 records, so ids at its start change as it grows: new messages are the ones after the
  last id seen before.
- Rooms: your message goes to `@mentioned` members, else the first member (host). Mentions ignore case, take the
  longest matching name, wake nobody when two members share a name, and `@everyone` from you wakes all. A message
  starting with `/` is refused. Each member answers in a room-only
  session and wakes with what was said since its last reply as `<quoted_room_history>`. A reply's `@mentions` of other
  members are delivered next, up to 3 rounds and 10 bot replies per message (then a Continue card, up to 5 times). A bot
  mentioning the bot that called it does not wake it. `quiet` stays silent; `@user` marks "needs you".
- Room window: click the title to rename; the member panel shows the host, "Make host", "Remove" and model choices;
  "■ Stop" appears while a member works.
- Memory: a `UserPromptSubmit` hook adds `SOUL.md` / `MEMORY.md` changes to the next turn; every 5 turns a background
  reflection edits them through checks, with `botsmem history` / `undo`.
- Notifications: every toast is also posted through `alerter --sender dev.herdr.app`; for a bot the title is its
  name and the body its last reply; clicking runs `bots.chat-<bot>`.

## Built from

- Layout: `main` with `agents` → `agents-bots`, `tabs` → `tabs-bots`, a `bots` block after `spaces`, root
  `"toast": "desktop-toast"`.
- Mods: `bots` (sidebar, relay, `nextCommand` for `chat-<bot>`, `room-<room>`, `relay`), `bot-chat`, `bot-room`,
  `desktop-toast` (from `toast`), `agents-bots` (from `agents`), `tabs-bots` (from `tabs`). Icons reuse
  `mods/workspace-chrome/*.svg`; the lamb is `mods/bots/lamb.png`.
- Herdr functions: `agents`, `terminals`, `openOverlay` (windows, popup), `run` (`terminal.peek`, `agent.focus`),
  `shared`/`setShared` (`bots.titles`, `bots.colors`), `exec`, `hc`, `TextView.markdown().on_link_click`,
  `TextareaState` tokens.
- Programs: `~/.herdr-bots/bin/herdr-bot` (`hc run --keep --no-parent --label herdr.bot=<bot>`, `terminal.keep`,
  `tab.settle`, launchd plists), `~/.herdr-bots/bin/botsdb` (Python `sqlite3`, `~/.herdr-bots/bots.db`),
  `~/.herdr-bots/bin/botsagent` (per agent: start flags, session files, one parser into `{id, role, text, tools, at}`),
  `claude` or `codex`, `alerter`.

## Watch out

- The mods need the runtime in `runtime/` (`herdr-bot`, `botsdb`, `botsmem`, `RULES.md` in `~/.herdr-bots/`): copying only
  `layouts/` and `mods/` shows the sidebar but cannot make or start bots. Run `./install.sh` from a clone of the repo.
- `terminal.park` ends a `--no-parent` terminal: keep the bot in a settled tab and hide it in the tab bar instead.
  Shipped `tabs` lists settled tabs, hence `tabs-bots`.
- `scroll_to_item` only reaches direct children of the scroll element: give every message row its own wrapper.
- Rebuilding Markdown elements every poll flickers: reuse unchanged message objects.
- `hc send` waits about 3 s of quiet before typing; messages are typed into the bot, so expect that delay.
- Claude Code names transcript folders after the cwd with every non-alphanumeric character turned into `-`.
- Messages typed with `hc send` are recorded as `<hc from="…">…</hc>`, and Claude Code records a multi-line one as
  `<pasted_content id="…">…</pasted_content id="…">`: unwrap both before looking for a room or DM marker.
- Codex cannot take a session id up front and later compresses its rollouts to `.jsonl.zst`: find a room session by the
  message it answered, and read closed ones with `zstd`. Start Codex with `--no-daemon` under `hc` and
  `-c check_for_update_on_startup=false`, or the update prompt waits for a key nobody presses.
- `claude -n` overwrites the session title; don't pass it.
- `herdr-app check` writes `gpui-kit.d.ts` and `jsconfig.json` into the mod folder.
- A list without `id(...).track_scroll(handle)` jumps to the top on every render that changes its children.
- Scrolling does not notify: the chat polls the scroll position every 250 ms (no process calls) to show Jump to latest.
- `botsagent activity` reads every bot's last reply in one call and caches it in `bots.db` by file path and mtime; the
  sidebar calls it at most every 5 s, and polls `hc get` every 4 s only for working bots.
- The room `■` interrupts the member's terminal but records no stop: a mention in its partial reply can still wake
  the next member.
- Room sessions live in the bot's folder too, so "the newest transcript" may be a room: look up the 1:1 session with
  `botsdb chat-session` (also for `--resume`; `--continue` can pick a room session).
- Two reads of the room (after sending and on a folder change) can overlap: drop events at or below the last seen `seq`.
- Every read of `bots.db` touches `bots.db-shm`, which `watchFolder` reports: ignore batches of only `-shm` paths or the relay
  wakes itself in a loop (measured: 377 `botsdb` processes in 45 s while idle). Each `botsdb` call is a python3 start
  (~100 ms), so one pass reads everything with `relay-snapshot` and the timers poll only while something is waiting.
- A headless `claude -p` for reflection loads every skill and MCP description (676,244 tokens measured); run it in an
  empty folder with `--setting-sources project --tools "" --disable-slash-commands --strict-mcp-config --system-prompt`
  (985 tokens).

## Done when

- `herdr-app check` passes for all six mods.
- A bot made with `herdr-bot new` shows in the sidebar; clicking opens its chat window and no tab appears.
- A message typed in the chat appears at once and the reply arrives as a Markdown bubble.
- In a room with two bots, `@A ask @B ...` produces A's reply, a hand-off pill and B's reply, all under one root.
- After adding a line to `MEMORY.md`, the bot answers about it in its next turn without reading the file.
- `herdr-bot remove` moves the bot folder to `.trash` and `botsdb bots` no longer lists it.
- Inserting the same `send` row twice with `botsdb room-append` reports `inserted: [false]` the second time.
