---
project: 'peace'
version: '1.41.0'
date: 2026-12-03
breaking: false
---

### What's new

- "Now" on Records is now called Available. Money you have put away, like an emergency fund, can stay out of it: open the account and turn off Count as available. Available then shows only what you can spend, and moving money into the fund lowers it without counting as spending.
- Accounts lists set-aside accounts in their own group and says how much of your total they hold.
- Bank messages in another currency can now fetch today's exchange rate by themselves, both when you add one from the list and when you open it. Turn it on under Settings › AI › Bank messages › Fetch exchange rates.

### Changes

- position sheet: drop the set-aside hint and the note under the table
- copy: say set-aside accounts in the position sheet's hint
- copy: call the running position Available
- feat(accounts): set an account aside, out of Now (1.41.0)
- ci(play): release to open testing at once by default
