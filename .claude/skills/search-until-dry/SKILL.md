---
name: search-until-dry
description: Use when the person wants every problem of one kind found in a big folder or site and needs a finished prompt to paste.
---

# Search Until Dry

You write the prompt. The person pastes it into Claude Code as a new message. Don't start the search here.

Details from the person: $ARGUMENTS

You need two things: what to look for, and where to look (a folder or a site). If one is missing, ask for both in one message, then wait.

Then give the finished prompt in one code block, with nothing left in brackets. Keep the word ultracode at the start:

```
ultracode: find every [problem] in [this folder]. Work in rounds.
Give each finding to a fresh agent whose only job is to prove it wrong.
Stop when two rounds in a row find nothing new. Don't edit any files.
Finish with one table: the problem, the exact place, the proof.
```

Under the block, tell the person that this starts many agents and can use a lot of their limit, so a small folder is a good first try.
