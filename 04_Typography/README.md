# Typography

![GenDojo typography specimen](specimen.png)

Four faces. The thing to learn first is which one carries the headings, because it is
not the one most brands would pick: **every heading is handwritten.** All four faces are
**SIL Open Font License 1.1** — free for commercial use, including self-hosted webfonts.

| Face | Use it for | Download |
|---|---|---|
| **Coming Soon** | Every heading, everywhere | [Google Fonts](https://fonts.google.com/specimen/Coming+Soon) |
| **Hanken Grotesk** | Everything you actually read | [Google Fonts](https://fonts.google.com/specimen/Hanken+Grotesk) |
| **Kolker Brush** | One hero line, once | [Google Fonts](https://fonts.google.com/specimen/Kolker+Brush) |
| **Fraunces** | Long formal documents only | [Google Fonts](https://fonts.google.com/specimen/Fraunces) |

All four download free from Google Fonts at the links above — install them locally for
design work, or self-host them on a partner site. Copies are also mirrored in
[`fonts/`](fonts) if you would rather not go and fetch them.

**If a font is unavailable to you** — a platform's post composer, a client's locked-down
machine — set headings in Comic Neue or Patrick Hand, and body in any plain grotesk
(Helvetica, Arial, Inter). Reaching for a serif is the one substitution that reads as a
different brand entirely: it is the choice this system deliberately does not make.

---

## The faces

### Coming Soon — the hand, and the heading face

Every heading on the site is set in it, from the page title down to the smallest
sub-heading. This is the single most load-bearing rule here. A heading in a serif is not
a GenDojo heading, however good it looks.

It is an even, unfussy hand rather than a flowing script, and that evenness is why it can
carry a hierarchy at all. Three rules keep it working:

- **Set it a step larger than you think.** The face runs small and light on its em, so
  matching the point size of a serif will make a heading read as a caption.
- **Tracking stays at zero.** Never negative. Tightening an open, loose-jointed hand is
  exactly what turns a word into a shape the reader has to decode.
- **Never italic, never bold.** It ships one upright cut, so both are synthesised by the
  software — a slanted or smeared copy of the real thing, and it reads as a rendering
  fault rather than emphasis.

Its second job is the one it has always had: an aside in the margin, a note pointing at
something, the way you would annotate a printout. A line or two, not a paragraph.

### Hanken Grotesk — body

Running copy, labels, buttons, captions, numbers. Weights 400 / 500 / 600 / 700 — that is
the whole range, and 400 does most of the work. It is also the right face for anything
that is *data* rather than language: an email address, a filename, a figure in a table.

Never set body text below 16px. Below that it stops being readable on a phone, which is
where most of it will be read.

### Kolker Brush — the hero line

**Three words, once.** A wet brush script with no second weight and very open letterforms:
it earns its keep on a short hero line and is unreadable on a sentence. Set it *very*
large — larger than any other face on the page, roughly double a heading — and give it a
hair of positive tracking (`+0.01em`), never negative.

One per layout at most. Never a subhead, never a button, never body copy, and never a
page title: at title size it turns a single word into a shape you decode.

> The **wordmark is not set in Kolker Brush**, or in any other font. It is painted artwork,
> and no font will reproduce it. Always use the supplied files:
> [`../01_Logo_and_Icon/`](../01_Logo_and_Icon).

### Fraunces — documents only

A high-contrast display serif, kept for one job: the titles and section headings of long
formal documents — terms, policies, a contract, a whitepaper. These are texts someone
might cite, and the hand undercuts them; it reads as an aside on exactly the pages that
must not sound like one.

Everywhere else, a Fraunces heading is a mistake. It is a *variable* font with an
optical-size axis, so if your tool offers an "optical size" slider, push it up above
~28px. Documents are also the one place negative tracking belongs.

---

## The scale

Two scales, and they do not mix. Which one you are in depends on whether you are making a
page or a document.

**Headings and interface** — set in the hand, tracking zero:

| Role | Size | Line-height | Tracking |
|---|---|---|---|
| Hero line (brush) | 108px (min 58px) | 1.02 | +0.01em |
| Page title | 42px (min 30px) | 1.12 | 0 |
| Section heading | 24px | 1.22 | 0 |
| Body | 16px | 1.5 | normal |
| Small | 14px | 1.45 | normal |
| Label | 12px, uppercase | 1 | +0.08em |

**Formal documents** — set in Fraunces, and only here:

| Role | Size | Line-height | Tracking |
|---|---|---|---|
| Document title | 36px (min 26px) | 1.1 | −0.02em |
| Document section | 22px | 1.2 | −0.015em |

Sizes shrink on small screens and grow on large ones; the figures above are the desktop
end, with the smallest they are ever allowed to get in brackets. Below the section
heading, a document goes straight to body copy — three faces down one page is one too
many.

Two habits carry most of the look: **headings set large and open**, and **body text given
room** (1.5 line-height, roughly 65 characters a line). Resist the urge to bold a
heading — see the rule above; the hand has no bold, and asking for one damages it.
