# Stupid Trust — stupid simple

One file. Upload `index.html` to storage, serve over HTTPS, done.
No manifest, no service worker, no icons — so no stale-cache version mess.
(Gun loads from jsDelivr; data goes to the castrater.xyz/gun peer.)

## The whole app

People who trust each other share a secret once. Every phone then shows the
same 2 secret words, changing every minute. On a call or in a message, ask
them to say/type the words. Don't say them first. Match = really them.

Three screens, nothing else:
1. Start group (name + button) — or, if you opened an invite link, Ask to join.
2. Waiting for approval.
3. The words. Plus: who's in the group, anyone asking to join
   (Approve/Decline), Copy invite link, Leave.

Invite links only let someone ask. A member approves, and the secret is
encrypted to that person's device key. Forwarding a link lets no one in.

## v17 vs v18 (what was compared)

Same core, same setup, same secret, same words. v18 only added, around the
words: a Voice-or-Text chooser you must tap before seeing the words, a
duplicate text-mode words card, a "check link" (#check=<id>, carries no
secret and proves nothing by itself), and a type-what-they-typed matcher.
+102 lines, +6.8 KB. None of it changed the trust model; text verification
is the same words with a different instruction sentence.

## What got cut here

- v18's chooser, check link, and matcher (above).
- Live-presence heartbeat ("they are on this screen right now"), member
  picker chips, trust shield/verdict banner — a second, weaker signal that
  mostly produced "no signal" confusion. The words are the signal.
- Settings sheet, name editing/prompt cards, install prompt, backup
  export/import, PWA service worker + manifest + icons, web fonts,
  paste-an-invite box, explainer essay.

Kept: approval-gated invites, encrypted secret handoff, signed member and
request records, same word derivation, same storage keys and wire format
(`safecall-v1`) — existing groups' words keep matching.

Two holes in v17/v18 fixed here: an approval is now accepted only from the
person named in your invite link (before, anyone who knew the group id
could "approve" you into a group whose secret they chose), and member
listings require proof of holding the group secret (before, anyone could
announce themselves into the list). Side effect: members still on v17/v18
won't appear in the list until they open this version once; their words
still match.

Trade-off of cutting backup/install: if someone clears browser data or
loses the phone, they need a fresh invite and approval. That's the simple
recovery path, and it was already the honest one.

19.8 KB, down from 49.6 KB (v17) / 56.4 KB (v18).

## Test that matters

Two phones: start group on one, copy invite, open on the other, ask,
approve on the first, confirm both show the same words. Not yet run on
this build.
