# pona

*to heal — a private space for two people working through something hard, together.*

pona is a couples-therapy app for macOS. Each of you talks to the same AI
therapist **privately**, and nothing crosses between you unless one of you
deliberately shares it. There's also a shared room — like a real couples
session — where the therapist works with you both.

**Your words never touch our servers, because there are none.** Everything is
end-to-end encrypted on your own Macs and syncs directly between the two of
you. The AI runs on your own Anthropic key, so your conversations go straight
from your Mac to Anthropic — never through anyone else. That's math, not a
promise.

## Download

Grab the latest `.dmg` from **[Releases →](../../releases/latest)**
(universal — runs on Apple Silicon and Intel Macs, macOS 12+).

## Install

1. Open the `.dmg` and drag **pona** into **Applications**.
2. First launch: **right-click pona → Open → Open.**
   (This build isn't signed by Apple yet, so macOS is cautious the first time.
   If it still refuses: open Terminal and run
   `xattr -dr com.apple.quarantine /Applications/pona.app`)
3. The app walks you through the rest — your name, a passphrase only you know,
   and your Anthropic key (free to create at
   [console.anthropic.com](https://console.anthropic.com) → API keys; at the
   pace most couples talk it costs about a coffee a month).

## Using it as two

One of you sets up first; the other chooses "My partner already started."
Your two Macs pair directly with [Syncthing](https://syncthing.net) (free,
ten minutes, no server in the middle) — the in-app invite and setup guide walk
you through it.

## The whole deal, honestly

- What you write privately is encrypted on your laptop. Your partner cannot
  read it — no one can, including us.
- The shared room is sealed to both of you; everything there, you both see.
- Sharing something private into the shared room is deliberate, one message at
  a time, and can't be undone.
- Voice, if you use it, is heard and spoken entirely on your laptop — never
  uploaded.
- pona is a steady place to think — a tool, not a licensed therapist. If
  things feel unsafe, it will always point you to real humans first.
