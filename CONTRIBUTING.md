# Contributing

Thanks for helping. This repository holds the ApplyWize agent skill: plain
instructions that an AI assistant follows. The ApplyWize service itself is
not in this repository.

## Good changes

- Clearer steps, shorter sentences
- Setup steps for an AI app that is not covered yet
- Fixes when an app changes its menus
- Better wording for the tailoring rules

## Changes we will not take

- Removing the confirm-before-spending or the user-clicks-Submit steps
- Steps that get around daily limits or credits
- Automatic submitting, CAPTCHA solving, or signing in to job sites
- A different connector address

## How

1. Fork the repository and make a branch.
2. Keep `skills/applywize/SKILL.md` under 250 lines. Put detail in
   `skills/applywize/references/`.
3. If you use Claude Code, run `claude plugin validate .`
4. Open a pull request and say what you tested, and in which app.

By contributing you agree your change is released under the MIT License.
