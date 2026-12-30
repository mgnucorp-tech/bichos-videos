# Setup: a few easy questions, then Claude Duet does the negotiating

Run this right after installing the skills, in the same chat, without waiting to be asked. Also run
it for "set me up", "/negotiator setup" or "make my Duet message". The person may never have used
anything like this, so:

- **One question at a time.** Ask it, wait, save the answer, then ask the next. Never a list.
- **Plain words.** No commands, file names or skill names in what you say. Just run the tool.
- **Skip what's saved.** Run `status` first and only ask for what's missing.
- **They asked for something else in the same message** (like "install this, then sell this" with
  photos)? Do that first, then offer setup in one line. "Skip" or "later" ends it: tell them "say
  *set me up* any time".

The tool is `python3 -I .claude/skills/negotiator/market.py`, written `market.py` below.

## Part 1: The questions

Start with one line: "You're installed. A few quick questions and I'll set up your negotiator."

| | Ask | Save it with |
| --- | --- | --- |
| 1 | What are you selling, and for how much? (A few things is fine. Not sure on the price? Just say so.) | `market.py item "Beats Studio3 Wireless" --list 70` |
| 2 | What's the lowest you'd take for it? Buyers never see this. | `market.py item "Beats Studio3 Wireless" --lowest 50` |
| 3 | Where should buyers meet you? A busy public place is safest, like a store parking lot. | `market.py rule "Pickup spot" "the Target parking lot on Main St"` |
| 4 | What days and times are you free for pickups? | `market.py rule "Free for pickups" "weekdays 6-9pm, Sat 9am-1pm"` |
| 5 | How do you want to get paid? Cash is simplest. | `market.py rule "Payment" "cash or Zelle"` |

- **Not sure on the price?** Check it with /mp-price (read `../mp-price/SKILL.md`), suggest a price
  and a lowest, and save what they pick.
- **Already posted it?** Add `--status listed`. If they don't say, ask with question 1.
- **"No lower" or "firm"** means the lowest is the same as the price.
- **They give a home address as the spot?** Don't save it. Ask for a public place. For something
  too big to carry (a couch, a dresser), save `market.py rule "Big items" "pickup from my home"`:
  buyers get told the address is coming, and the seller sends it themselves.
- **Times too vague to use** ("evenings-ish")? Suggest one clear version and save it on their yes.

## Part 2: Get Claude Duet

Say what it is in one line: "Claude Duet is a Claude app that comes with your plan. It's going to do
the negotiating." Then one step at a time, waiting for each:

1. **Open Duet.** Open `https://claude.ai/duet` for them (`open` on a Mac, `start` on Windows) and
   say: "I opened Duet. Sign in with the same Claude account you use here. Do you see a box to type
   in?" There's an app too, for iPhone, Android and newer Macs: claude.com/product/claude-duet.
2. **Get Chrome ready.** "In Google Chrome, are you logged in to Facebook with your own profile?"
   They log in themselves. Then the free **Claude in Chrome** extension: if they don't have it,
   open the Chrome Web Store page for it from
   `https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome`, and they
   click **Add to Chrome** and sign in with the same Claude account.
3. **Hand over the message** (Part 3).

**Duet won't open for them?** It needs a Pro, Max, Ultra or Team plan, and it isn't available yet
on plans billed in the UK, Switzerland or the EEA. On a Team plan, an owner may need to turn it on.
Tell them which it looks like, then: "No problem, I can do the negotiating right here instead."
Save `market.py rule "Negotiate in" "here"` and go to step 2 of `SKILL.md`. Never suggest a way
around the country rule.

## Part 3: The one message

```bash
python3 -I .claude/skills/negotiator/market.py duet --copy
```

It prints one finished message with their prices, pickup spot, times and every negotiating rule in
it, and copies it. If it says something's missing, ask that one question and run it again. Give
them the message **exactly as printed**, in one code block (nothing added, nothing trimmed), and say:

> It's already copied. Click the box in Duet, paste it and press Enter. If Duet asks to use your
> Chrome, allow it.
>
> The message tells Duet to read your messages and show you every reply before it goes out. Say
> "send them all", or "send 1 and 3", or tell it what to change. Keep your computer awake and Chrome
> open while it works.

If it says the message isn't on the clipboard, tell them to use the copy button on the block.
Save `market.py rule "Negotiate in" "Duet"`.

**Duet says it can't open Facebook or their Chrome?** Check they're logged in to Facebook in Chrome
and signed in to the extension, then have them tell Duet to try again. Still stuck: they can paste
the buyers' messages into Duet and send the replies themselves, or you do it here ("Negotiate in"
"here"). Never suggest typing a password into a chat, or a way around a block.

**Nothing posted yet?** Say: "Save that message for when your listing is up. Now drag in a few
photos of it and type *sell this*." Otherwise finish with: "Want to sell something else? Drag in
photos and type *sell this*."

## After setup

- **New item, new price or new times:** save it, run `duet --copy` again and have them paste the new
  message into the same Duet chat. It replaces the old rules.
- **Another round:** they tell Duet "check my Marketplace messages again".
- **Sold it?** They tell you here ("I sold the bike for $430") and /mp-sales logs it. Duet doesn't
  write to the sales tracker.
