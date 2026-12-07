---
project: 'peace'
version: '1.39.0'
date: 2026-12-03
breaking: false
---

### What's new

- Bank messages now learn from how you filed the same shop or person before, even when the bank only shows a masked name or a phone number.
- Gemini sees your similar earlier records with their figures hidden. Turn it off under Settings › AI › Bank messages.
- Peace now uses Gemini 4 Hydrogen unless you chose another model. Bank messages are read about four times faster on it.
- A new icon: a pothos leaf on the wallet. It thrives on a little attention, and so does your money.

### Changes

- refactor(bank): one draft for "Add it" and for opening a message
- feat(ai): default to Gemini 4 Hydrogen; offer only text models
- fix(ai): wait as long as Gemini actually takes
- fix(bank): spin only while a message is being read
- feat(bank): learn from how earlier records were filed (1.39.0)
- ci(play): also put the build on open testing
