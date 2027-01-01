# Cardboard Hell

[Play in your browser](https://micha42-dot.github.io/cardboard-hell/) · [Privacy](#privacy-notice) · [Safety and liability](#safety-and-liability)

A first-person horror experiment for one to three players. Crawl through cardboard tunnels, search for a way out and listen for something moving behind you.

## Privacy notice

This notice covers the official GitHub Pages game. You can also read a summary under **Privacy & disclaimer** in the game.

**If you want to keep your IP address private from other players, choose Crawl alone.** A direct multiplayer connection can disclose it during setup, even if you never enter the maze. Closing a connection cannot undo information already exchanged.

### What each mode shares

| Your choice | What happens |
| --- | --- |
| Crawl alone | The maze runs in your browser. The game makes no connection to other players or to matchmaking services. |
| Play with friends | The invitation and reply contain WebRTC connection details and a maze seed. Codes may include IP addresses. Share them privately with trusted friends. **Copy code** writes a code to your clipboard. |
| Find someone | Starting a search connects to PeerJS Cloud for introductions and uses Google STUN to discover network addresses. These services process network information including your IP address. PeerJS handles temporary connection identifiers and setup messages. The game then connects browsers directly, without a relay that hides your IP address. |

### Other players and whispers

One player's browser hosts the session. It receives game data such as your temporary player identifier, position, direction, actions, inventory and messages. The host sends other players the updates they need to share the maze. Leaving as host ends the session.

**The host can read every whisper**, including a conversation between two guests. The game displays text chat to the talking pair and keeps up to three recent lines in the active conversation. Older lines expire on chat updates after about ten seconds. The game has no permanent chat archive. Other people can still copy or record messages.

There is no account or identity check, microphone access or live chat moderation. Keep names, contact details, passwords and other personal information out of chat. If someone makes you uncomfortable, press **Esc → Main menu** or close the tab. On touchscreens, use the pause button.

### Hosting and browser storage

GitHub Pages serves the online game. GitHub receives technical request information and logs visitors’ IP addresses for security. See [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection) and the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

The game sets no cookies. It uses local storage for your mouse sensitivity and session storage for the mute setting in the current tab. Local settings stay until you change them or clear site data. Closing the tab normally clears session storage.

### Optional play statistics

**Share play stats** starts off. You can play every mode with it off. If you turn it on, the game stores that preference and the last day it counted a first start in this browser. The counter helps measure how many people play and how long they stay.

The game sends the UTC day the run started, whether it was your first counted start that day, your role (solo, host or guest), the start, a five-minute milestone if reached, the outcome (caught, escaped or quit) and active play time in seconds. These reports exclude chat, invite codes, player IDs, the maze seed and the precise start time.

The counter runs on ChatGPT Sites with Cloudflare. Its database stores daily totals only. The report shows the last 30 days. Totals have no scheduled deletion date. Unchecking **Share play stats** in the menu stops further reports and removes the saved statistics preference and date. It cannot remove a single contribution from existing totals. The game disables reporting when it detects Global Privacy Control or Do Not Track.

### Providers and your choices

Networks and hosting providers can process IP addresses and technical logs in the countries where they operate. Their own policies govern their logs and retention. See [PeerJS Cloud](https://peerjs.com/server/cloud), [Google](https://policies.google.com/privacy), [OpenAI](https://openai.com/policies/privacy-policy/) and [Cloudflare](https://www.cloudflare.com/privacypolicy/).

The game uses connection information to deliver the game, establish multiplayer sessions you request and keep them running. Optional statistics rely on your consent. You can withdraw that consent at any time without affecting earlier processing.

Depending on your location, you may have rights to access, correct, delete, restrict, object to or obtain a copy of personal data and to complain to a data protection authority. The project is maintained by [micha42-dot on GitHub](https://github.com/micha42-dot). Please keep private information out of public issues.

## Safety and liability

This game contains dark, confined spaces, sudden sounds, frightening imagery and first-person camera movement. Start at a low volume. Stop if you feel dizzy, anxious or unwell.

Cardboard Hell is an experimental game provided as is. Features may change, multiplayer services may become unavailable and progress can be lost when a session ends. The developer cannot guarantee continuous availability, error-free operation or the conduct of other players.

To the extent permitted by law, the developer disclaims warranties and limits liability for interruptions, lost game progress, third-party services and other players’ conduct. This does not exclude liability for intentional misconduct, gross negligence, injury to life, body or health, or any liability that cannot lawfully be limited. Mandatory consumer rights remain unaffected.
