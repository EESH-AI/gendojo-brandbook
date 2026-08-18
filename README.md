<div align="center">

<img src="02_Social/banner-cover@1500x500.png" alt="GenDojo" width="640">

# GenDojo Brand Kit

**Everything you need to put GenDojo in front of people correctly.**
Vermilion on warm ink-black, handwritten headings, brushed marks — and the work in front.

### *You've always had the ideas. Now you've got the hand.*

</div>

---

## Start here

Open **[`06_Brandbook/index.html`](06_Brandbook/index.html)** in a browser. It is the whole
brand on one page — marks, colour, type, voice, the paper it all sits on, how a post is
composed, and how to use the artwork. Self-contained, so it works offline with nothing installed.

Then take what you need from the folders:

| Folder | What's inside |
|---|---|
| [`01_Logo_and_Icon/`](01_Logo_and_Icon) | Every lockup and mark, in two-tone and single-ink, plus favicons |
| [`02_Social/`](02_Social) | Profile pictures, and the X header and link-preview image (each with and without the headline) |
| [`03_Color/`](03_Color) | The palette — a swatch sheet to eyedrop, and CSS / SCSS / JSON for developers |
| [`04_Typography/`](04_Typography) | The four typefaces, where to download them free, and the sizes |
| [`05_Brand_Elements/`](05_Brand_Elements) | The dot paper, the ink bloom and the surface steps — backgrounds for when you haven't got artwork |

---

## The brand in 30 seconds

|  | |
|---|---|
| **Accent** | Vermilion `#e2421f` — the *one* accent. Once per post, on the one thing you want clicked. |
| **Ground** | Warm ink-black `#0e0d0b`. Not black, not grey. **There is no light version.** |
| **Text** | `#ece6d8` primary, `#a39c8b` secondary. Never pure white. |
| **Headings** | Coming Soon — **every** heading is handwritten, set large, tracking zero |
| **Body** | Hanken Grotesk, 16px minimum |
| **Paper** | Work sits on a 22px dot grid, mounted on an 8px mat, taped, a degree off-square |
| **Mark** | A brushed hexagonal doorway, split cream / vermilion, beside a painted wordmark |
| **The line** | *You've always had the ideas. Now you've got the hand.* |
| **The rule** | The work is the hero and the brand gets out of its way |

> **Don't sample colour off the logo.** The brush vermilion in the mark (`#c25d47`) is softer
> and browner than the accent (`#e2421f`). They are different on purpose — one is pigment,
> the other is a button.

---

## Saying what GenDojo is

The headline is **"You've always had the ideas. Now you've got the hand."** It is the line to
reach for first: it credits the reader rather than the software, which is the whole of the
brand voice in one sentence. Set it on two lines, broken at the full stop, in **Hanken Grotesk
— the body face, not the handwriting.** That is the one deliberate exception to "every heading
is handwritten": this is a sentence, and nine words of handwriting at poster size is a shape
you decode rather than a line you read.

For anything longer, use the **approved boilerplate** — it is in the brandbook under §02 Voice, in three lengths
(one line, short, full), with a copy button on each. It is worded to claim only what the
product actually does. Paste it rather than rewriting it, and if you need a version it does
not cover, ask instead of improvising one.

---

## Which file do I use?

| Situation | File |
|---|---|
| Dark background | `lockup-two-tone-cream` |
| Light background | `lockup-two-tone-black` |
| Over a picture | `lockup-mono-white` (or `-grey` if the corner is pale) |
| Avatar, app icon, anywhere the name won't fit | `mark-two-tone-cream` |
| Browser tab | `favicon-light` / `favicon-dark` — one per browser theme |
| iOS home screen | `apple-touch-icon` |

The lockup is **2306 × 668** (3.45 : 1); the mark is **556 × 664**. Scale by height and let
the width follow. Minimum sizes: lockup 120 px wide on screen or 25 mm in print, mark alone
24 px. Below that the brush texture silts up and the two-tone split stops reading.

### Rules

- **Do** keep clear space of at least half the mark's height on every side.
- **Do** switch to a mono lockup the moment the background is busy, photographic or mid-tone.
- **Don't** re-set the wordmark in a brush font — it is painted artwork, and no font matches it.
- **Don't** recolour either half, swap which side is which, or add a gradient.
- **Don't** rotate, skew, outline, emboss, or drop-shadow it.
- **Don't** stretch. Non-uniform scaling is instantly obvious in brush strokes.
- **Don't** re-fade the mono lockups; they are already softened in the file.

---

## Using the artwork

Most of what you publish will be generated art. Four rules:

1. **The GenDojo mark on a delivered image stays on it.** Every picture arrives with a small
   lockup bottom-right. Don't crop, blur, clone out or cover it — it is how a picture stays
   traceable to us, and often the disclosure that it was generated.
2. **Say it's generated when the context doesn't.** "Generated with GenDojo" in the caption
   is enough. Never present generated art as a photograph or as a record of a real event.
3. **Someone else's art needs their permission.** Work a user made belongs to them. Only the
   sample art shipped in this kit is cleared for GenDojo marketing by default.
4. **Pick pictures that survive a thumbnail.** Strong silhouette, one subject, real contrast.

---

## Colour

The swatch sheet in [`03_Color/`](03_Color) is there to eyedrop: every colour you would ever
pick, its hex, and what it is for. Two things worth knowing:

- **There is no light theme.** No cream deck template, no white one-pager. The contrast of
  art against warm ink-black is most of the identity.
- **One thing is red.** The vermilion is the only saturated colour on a layout apart from the
  artwork. If two things are red, one of them is wrong.

*Building a web page with this?* Ask us for the tokens as CSS, SCSS or JSON rather than
retyping the hexes — they exist, they are generated from the running product, and they carry
a few values this sheet deliberately leaves out.

---

## Typography

| Face | Use it for | Licence |
|---|---|---|
| **Coming Soon** | Every heading, everywhere | SIL OFL 1.1 |
| **Hanken Grotesk** | Everything you read | SIL OFL 1.1 |
| **Kolker Brush** | One hero line, once | SIL OFL 1.1 |
| **Fraunces** | Long formal documents only | SIL OFL 1.1 |

**Every heading is handwritten.** It is the rule most likely to be broken by accident, because
a serif heading looks perfectly good — it is just not this brand. Fraunces is kept for terms,
policies and contracts, and is a mistake anywhere else.

All four are free for commercial use, including self-hosted webfonts, and download from
Google Fonts. Sizes and substitution guidance:
[`04_Typography/README.md`](04_Typography/README.md).

---

## Licence

Brand assets © GenDojo. See [`LICENSE.md`](LICENSE.md).

The **GenDojo name, wordmark and mark are trademarks** — permission to copy this kit is not
permission to use the marks as your own.

**Something not covered here?** Ask before improvising. A one-line answer is cheaper than a
recall.
