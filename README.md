# Korab Blur

![Korab Blur](SPECIMEN.png)

Korab Blur is a variable display typeface I created for [korab.design](https://korab.design). It is inspired by FF Blur, which Neville Brody designed in 1992 by blurring a grotesque and tracing the softened outlines. I wanted that look in a variable font so the type could animate, and couldn't find a variable alternative. Instead, I applied the same process to [Aileron](https://dotcolon.net/fonts/aileron/), a public-domain grotesque. The family runs from weight 200 to 900 and optical size 18 to 96, and comes with a hover font, Korab Morph, that swells from sharp to blurred without changing width.

**[Download the latest release](https://github.com/xvxsamuel/korab-blur/releases/latest)**

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/xvxsamuel)

## Use

```css
@font-face {
  font-family: 'Korab Blur';
  src: url('KorabBlur-Variable.woff2') format('woff2');
  font-weight: 200 900;
}
h1 { font-family: 'Korab Blur', sans-serif; font-weight: 400; }
```

## Hover

```css
@font-face {
  font-family: 'Korab Morph';
  src: url('KorabMorph-Weight.woff2') format('woff2');
  font-weight: 100 900;
}
a { font-family: 'Korab Morph', sans-serif; font-weight: 100; transition: font-weight 0.6s ease-out; }
a:hover { font-weight: 900; }
```

At weight 100, Korab Morph is sharp Aileron Regular, and at 900 it reaches Korab Blur 700. Both ends keep Aileron's character widths and kerning, so a word swells in place without shifting the text around it.

## How it's made

Each Aileron weight is rasterized, blurred with a Gaussian filter, cut at a set level, and traced back into vector curves. In FF Blur, that blurring thickens some letters more than others, and that uneven weight is a big part of its character. To preserve it, I tuned the blur radius per letter against FF Blur as a visual reference until the weights balanced the same way. All twelve masters (six weights across two optical sizes) share one point structure, so they interpolate as a variable font.

## Files

- `fonts/variable/` the variable TTF, `fonts/web/` the same as WOFF2
- `fonts/static/` eight static weights, ExtraLight to Black
- `fonts/morph/` the Korab Morph and Korab Reveal hover fonts
- `web/korab-blur.css` ready-made `@font-face` rules

## Licence

Korab Blur is released under the [SIL Open Font License 1.1](OFL.txt). It is free to use, modify, and share, including commercially, as long as you keep the copyright notice and licence with the font files. Aileron by Sora Sagano is dedicated to the public domain under CC0; see [`NOTICE.txt`](NOTICE.txt) for provenance and licence details.
