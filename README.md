# GPF Erfurt 6

**A Hebrew typeface drawn from a medieval Ashkenazi Torah scroll.**

![The Hebrew alphabet set in GPF Erfurt 6](docs/images/alphabet.png)

GPF Erfurt 6 is an idealised drawing of the large Ashkenazi script of the Torah scroll known as Erfurt 6, now in the Staatsbibliothek zu Berlin. It keeps the scribe’s letterforms and evens out the accidents of hand and parchment. It includes crowns (*tagin*), stretched letters, the scroll’s unusual letters, and optional nekudos.

It is made for **design and artwork**. It is not a model for soferim or for teaching *ksav*, and nothing in it has been checked for halachic validity.

## Download

**[Download the latest version (zip)](https://github.com/Goldstein-Press/gpf-erfurt-6/releases/latest/download/GPF-Erfurt-6.zip)**

Unzip it, then open `GPFErfurt6-Regular.ttf` and choose **Install**. Restart any design programs that were open.

The zip holds the desktop font (TTF), the web font (WOFF2), a short guide, and the licence.

## What’s in the font

- All 27 letters, with crowns by default, and without
- Stretched versions of 15 letters, in three lengths, for justified lines
- Curled, large, small, and turned letters, and letters with extra crowns
- Nekudos, placed individually for every letterform, which can be hidden without retyping
- Dots above and below letters
- Maqaf, sof posuk, paseq, geresh, gershayim, colon, full stop, and comma

There are no numerals or Latin letters. Ta’amim and the rafe take no space and are not shown, so pointed text can be pasted in without leaving empty boxes.

![Samples of the alternates, with details of the scroll beside the font](docs/images/specimen.png)

## Alternates

The alternates are OpenType stylistic sets. In InDesign, select the letter, open the Character panel menu, and choose **OpenType › Stylistic Sets**.

| Set | What it does | Letters | Apply to |
| --- | --- | --- | --- |
| 1 | Removes the crowns | ב ג ה ז ח ט י ן נ ע ץ צ ק ש | Any text |
| 2 | Stretched, short | א ב ד ה ח ך כ ל ם נ ע ף ק ר ת | Single letters |
| 3 | Stretched, medium | As set 2 | Single letters |
| 4 | Stretched, long | As set 2 | Single letters |
| 5 | Roof runs past the box | ם | Single letters |
| 6 | Curled | ו ז ן נ ע פ | Single letters |
| 7 | Extra crowns | א ד ה ם ס ק | Single letters |
| 8 | Large letters | All | Single letters |
| 9 | Small letters | All | Single letters |
| 10 | Turned nun inside a word, with crowns | נ | Single letters |
| 11 | Joined kuf, he with a square foot, nun with a raised head | ה נ ק | Single letters |
| 12 | Hides the nekudos | – | Any text |

These are typed as characters. The dots go straight after their letter.

| Character | Code |
| --- | --- |
| Dot above | U+05C4 |
| Dot below | U+05C5 |
| Turned nun, standing alone | U+05C6 |

**Leading:** pointed text needs more leading than plain text, and so do large and hooked letters, which reach well below the line.

## Using it on a website

```css
@font-face {
  font-family: "GPF Erfurt 6";
  src: url("GPFErfurt6-Regular.woff2") format("woff2");
  font-display: swap;
}

.erfurt {
  font-family: "GPF Erfurt 6", serif;
  direction: rtl;
}

/* Example: without crowns */
.erfurt-plain {
  font-feature-settings: "ss01";
}
```

## Where the letters come from

The letters are based on Erfurt 6 (Ms. or. fol. 1215), a complete scroll by an unknown German scribe, dated to the 13th or 14th century. [Provenance and method](docs/PROVENANCE.md) describes the scroll, how the letters were drawn, and where each unusual form appears.

If you mention the source, please use this credit:

> Based on the Torah scroll Erfurt 6, Ms. or. fol. 1215, Stabi Berlin, http://resolver.staatsbibliothek-berlin.de/SBB00005AA700000000

## Licence

Copyright 2026 Tomáš Kříha Goldstein, Goldstein Press (goldsteinpress.com)

GPF Erfurt 6 is free to use under the [SIL Open Font License 1.1](OFL.txt).

- **You can** use it in personal and commercial work, including printed books, PDFs, logos, and websites, and you can change it and share it.
- **You can’t** sell the font by itself.
- **If you share it**, changed or unchanged, keep this licence and the copyright notice with it.

This is a summary only. The [full licence](OFL.txt) is what applies.

## Feedback

Please report problems by [opening an issue](https://github.com/Goldstein-Press/gpf-erfurt-6/issues), or write to [editor@goldsteinpress.com](mailto:editor@goldsteinpress.com).

GPF Erfurt 6 is a Goldstein Press Foundry typeface, published by [Goldstein Press](https://goldsteinpress.com).
