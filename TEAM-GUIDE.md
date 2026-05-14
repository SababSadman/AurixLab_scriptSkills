# AurixScript Skill — Team Guide

> For all AurixLab team members who use Claude Code or Claude to write Reel and Ad scripts.
> Keep this guide in the same folder as the skill.

---

## What Is This Skill?

AurixScript is a custom AI skill that turns a pain point or topic into a complete, brand-aligned Reel or Ad script in one conversation. It follows a fixed 7-step pipeline every time:

1. Loads all brand and creative reference files
2. Asks whether the script is for **Ad Creative** or **Social Content**
3. Gets your pain point or topic
4. Selects the best visual hook from the library
5. Selects the best voice hook from the library
6. Writes the body and CTA
7. Humanizes the script for natural spoken delivery

The output is a ready-to-hand-off script with clearly labeled sections: `[VISUAL HOOK]`, `[VOICE HOOK]`, `[BODY]`, `[CTA]`.

---

## Before Anyone Uses It — Fill the Reference Files

**The skill is only as good as what's inside the reference files.**

There are five files in the `references/` folder. All of them currently contain placeholder templates with no real content. The team must fill them before the skill produces brand-accurate scripts.

| File | What to fill in | Who should fill it | Priority |
|---|---|---|---|
| `references/brand-identity.md` | Brand name, positioning, target audience, tone of voice, products/offers, messaging direction, visual style, content rules | Brand lead / account manager | **Critical — skill will stop and ask if this is empty** |
| `references/creative-ads-guide.md` | Winning ad structures (PAS, BAB, etc.), hook patterns, body patterns, emotional angles, CTA patterns, what to avoid | Creative strategist | High |
| `references/visual-hook-library.md` | Actual visual hook ideas that work for this brand, with notes on what topics they suit | Content team / videographer | High |
| `references/voice-hook-library.md` | Real spoken opening lines that have worked, with hook type and context | Copywriter / Zarif | High |
| `references/previous-scripts-analytics.md` | Past scripts + real analytics (views, retention, engagement, conversions) + learnings | Anyone with access to analytics | Medium — skill uses web research if empty, but real data is always better |

**Rule: Never leave `brand-identity.md` empty.** The skill will refuse to write a script without it. Every other file can start thin — the skill will supplement with research — but brand identity cannot be guessed.

---

## How to Install the Skill

### Option A — Claude Code (VSCode Extension or CLI)

This is the recommended method for the team.

**Step 1 — Copy the skill folder to your Claude skills directory**

On Windows:
```
C:\Users\[YourUsername]\.claude\skills\Aurixscript-skill\
```

The folder must look like this after copying:
```
Aurixscript-skill\
  SKILL.md
  references\
    brand-identity.md
    creative-ads-guide.md
    previous-scripts-analytics.md
    visual-hook-library.md
    voice-hook-library.md
```

**Step 2 — Restart Claude Code** (close and reopen the VSCode extension or CLI)

**Step 3 — Verify it loaded**

In any Claude Code conversation, type `/` and you should see `aurixscript-skill` in the slash command list.

---

### Option B — Claude.ai Web (Projects)

Use this if a team member does not have Claude Code installed.

1. Go to [claude.ai](https://claude.ai) and open or create a **Project** for AurixLab
2. In the Project settings, paste the full contents of `SKILL.md` as the **System Prompt**
3. Upload all five reference files from the `references/` folder into the Project's **knowledge base**
4. From that point, any conversation inside the Project will follow the AurixScript pipeline automatically — no slash command needed, just describe what you need

---

## How to Use the Skill Day-to-Day

### Claude Code (slash command)

Type this in any Claude Code conversation:

```
/aurixscript-skill [your topic or pain point here]
```

**Examples:**

```
/aurixscript-skill businesses wasting money on social media with no results
```

```
/aurixscript-skill local restaurants losing customers to delivery apps
```

```
/aurixscript-skill coaches who can't get clients from Instagram
```

You can also invoke it with no argument and let Claude ask you for the topic:

```
/aurixscript-skill
```

---

### What Happens After You Invoke It

1. Claude silently reads all five reference files
2. Claude asks: **"Is this for Ad Creative Content or Social Content?"**
   - Answer `Ad` or `Ad Creative` for paid promotion scripts
   - Answer `Social` or `Organic` for day-to-day content
3. Claude may ask for your pain point or topic if you didn't provide one in the command
4. Claude writes the full script and outputs it in labeled sections
5. At the end, Claude notes which reference files (if any) were supplemented with web research

**You do not need to give Claude any other instructions.** The skill handles structure, tone, hook selection, and humanization automatically.

---

## Understanding the Two Script Types

Getting this choice right matters — the entire structure of the script changes.

### Ad Creative Content

For content going to **paid promotion** (Meta Ads, TikTok Ads, YouTube Pre-roll, etc.).

What the skill applies:
- Harder, faster hooks — designed to stop a cold audience mid-scroll
- Offer positioning appears within the first half of the script
- Emotional angles: urgency, social proof, outcome-driven language
- One direct, unambiguous CTA ("DM us now", "Book your free call today")
- Tight, no-filler structure — every second pushes toward the CTA

Use this when: the video will have paid budget behind it.

### Social Content

For content posted **organically** (feed posts, Reels, TikTok, Stories — no paid spend).

What the skill applies:
- Softer, more relatable hooks — curiosity and conversation over hard sell
- Value-first body — genuine insight, education, or entertainment
- Natural brand connection — not forced product placement
- Light or no CTA ("save this", "follow for more", a question to the audience)
- Authentic tone — should feel like a real post, not an ad

Use this when: the video is going out organically and the goal is reach, engagement, or community building.

---

## Reading the Script Output

Every script Claude produces uses this exact structure:

```
[VISUAL HOOK]
What the camera shows in the first 1–3 seconds.
No words spoken yet — this is pure visual.

[VOICE HOOK]
The first spoken line. 1–3 seconds.
Designed to create curiosity, tension, or immediate relevance.

[BODY]
The main content. Addresses the pain point directly.
Delivers value, tells a story, or demonstrates the solution.
Connects back to the brand's offer naturally.

[CTA]
The closing line. One clear action for the viewer to take.
```

Pass this directly to your presenter or videographer. The `[VISUAL HOOK]` section is a direction for the camera operator. The rest is spoken by the presenter or used as voiceover.

---

## Human Review Is Always the Final Step

Claude's output is a **draft**. It must go through human review before being filmed or published.

What to check in review:

- [ ] Brand tone feels right — does this sound like us?
- [ ] The offer mentioned in the CTA is current and accurate
- [ ] No content rules from `brand-identity.md` were violated
- [ ] The script fits within the target length (check your content rules)
- [ ] The visual hook is actually filmable with your current setup
- [ ] The voice hook feels natural when said out loud — read it aloud before approving
- [ ] If Claude noted "supplemented with research" at the end, verify that the researched content is accurate and appropriate for the brand

---

## Keeping the Reference Files Updated

The skill improves over time only if the team keeps the reference files current. This is the most important maintenance task.

### When to update and what to update

| Situation | File to update |
|---|---|
| You found a new visual opening that stopped the scroll | `references/visual-hook-library.md` |
| A spoken hook line performed really well | `references/voice-hook-library.md` |
| You got analytics back on a script | `references/previous-scripts-analytics.md` |
| A new ad structure or creative pattern is working in the industry | `references/creative-ads-guide.md` |
| The brand launched a new offer, changed its tone, or updated its audience targeting | `references/brand-identity.md` |

### How to ask Claude to update a file

You can ask Claude directly inside a conversation:

> "Add this visual hook to the visual hook library: [describe it]"

> "Update the analytics file with last month's script — here's the data: [paste it]"

> "The brand is now also targeting freelancers, not just agencies — update brand identity."

Claude will write the update to the correct file and confirm what was added.

### Zarif's Hook Updates

The `voice-hook-library.md` has a dedicated section called **Zarif's Rotating Hook Updates**. Zarif updates this every two weeks with new hooks based on current trends and platform performance. If you are Zarif — paste new hooks there with the date added using the format already in the file.

---

## Troubleshooting

### "Claude asked me to fill in the brand identity file before continuing"

This means `references/brand-identity.md` is empty or only has placeholders. Fill it in before running the skill again. This is the one file the skill cannot work around.

### "Claude said it supplemented with web research"

One or more reference files were too thin for the topic. Claude used web research to fill the gap. This is expected behaviour — it does not mean the output is wrong. Check the note at the end of the script to see what was researched and verify it fits the brand.

### "The script doesn't sound like our brand"

The most common cause is an incomplete or vague `brand-identity.md`. Add more specific entries for tone of voice, phrases the brand uses, and phrases the brand never uses. The more specific the file, the more on-brand the output.

### "The skill doesn't appear in my slash command list"

- Make sure the folder is at `C:\Users\[YourUsername]\.claude\skills\Aurixscript-skill\`
- Make sure `SKILL.md` is directly inside that folder (not in a subfolder)
- Restart Claude Code fully after copying the folder

### "I'm using Claude.ai web and the skill isn't following the pipeline"

- Make sure the full contents of `SKILL.md` are pasted as the Project's System Prompt, not just part of it
- Make sure all five reference files are uploaded to the Project's knowledge base
- If the Project knowledge base is empty, Claude has no brand or creative context to work from

---

## Quick Reference Card

| Task | What to do |
|---|---|
| Write a script (Claude Code) | `/aurixscript-skill [topic]` |
| Write a script (Claude.ai) | Open the AurixLab Project and describe what you need |
| Choose script type | Answer "Ad" or "Social" when Claude asks |
| Update a reference file | Ask Claude in conversation: "Add X to [file name]" |
| Brand info changed | Edit `references/brand-identity.md` directly |
| Script didn't feel right | Check brand-identity.md — likely needs more detail |
| New analytics available | Paste into `references/previous-scripts-analytics.md` using the entry format in that file |

---

## File Map

```
Aurixscript-skill\
  SKILL.md                          — The skill definition (do not edit unless updating the pipeline)
  TEAM-GUIDE.md                     — This guide
  references\
    brand-identity.md               — FILL THIS FIRST
    creative-ads-guide.md           — Ad structures and creative patterns
    previous-scripts-analytics.md  — Past scripts + performance data
    visual-hook-library.md          — Opening visual ideas
    voice-hook-library.md           — Opening spoken lines
```

---

> Last updated: May 2026
> Maintained by: AurixLab team
