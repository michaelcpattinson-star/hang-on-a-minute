# Hang On a Minute

A small fact-check helper for the family.

Live at https://michaelcpattinson-star.github.io/hang-on-a-minute/

Paste a post or type a question. It asks a few quick questions, then shows what to look at and where to check it.

It does not decide what is true. It points out the usual tricks, explains how that kind of claim tends to get stretched, and builds search links to Full Fact, Google Fact Check, the BBC, the NHS and others.

## How it works

One file: `index.html`. No server, no accounts, no tracking. Nothing typed into it leaves the device until someone taps a search link or asks the AI helper.

Every result runs four checks in order: who's behind it, is it real, is the number right, does the conclusion follow.

## The AI helper

Optional. It calls the Claude API straight from the browser with web search switched on. It needs an Anthropic API key pasted in under **AI helper settings** at the bottom of the page, once per device. The key is kept in that browser's local storage. **Never put the key in this repo**: the repo is public. Set a monthly spend limit on the account. The model name and the agent's rules are `MODEL` and `AGENT_RULES` in `index.html`. Without a key the page offers a prompt to copy into any AI instead.

### Family password

So the family doesn't each need the key, the owner can lock it with a password: open **Owner: set a family password** at the bottom of the page, paste the key, choose a long password, and save the output as `family.json` in this repo. Family members then type the password once per device. `family.json` holds the key encrypted (AES-GCM, PBKDF2 with 600,000 rounds). It is only as strong as the password, and the file is public, so use a long one and keep the spending limit on. To change the password or the key, make a new `family.json`. Never commit the key itself or the password.

## Putting it online

1. In this repo go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. After a minute it is live at the address above.

The page asks search engines not to list it, but anyone with the link can open it.

## Keeping it honest

The **Common worries** briefings hold figures that go out of date. They live in the `BRIEFS` list in `index.html`. Each has a fair part, a stretched part and source links. When you update a figure, update `CHECKED` too. The rule for sources is the same whoever the claim suits: official statistics, auditors, independent fact-checkers, university research units.

## Changing it

The patterns it looks for are in the `FLAGS` and `TOPICS` lists near the top of the script. The questions are in `QUESTIONS`. The wording of the advice is in `build()`.
