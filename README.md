# Link Lab

A visited link under the pointer matches `:visited` and `:hover` at the same time, and the two rules have the same specificity, so whichever is written later sets the colour. After this lesson you can put the five link states in an order where each of them can show, and explain why the browser tells scripts that you have never visited a single link.

Lesson 3 of 4 in Webbkursen, a short web course built from my first coursework pages. Live: [link-lab-flax.vercel.app](https://link-lab-flax.vercel.app/) · Svenska: [README.sv.md](README.sv.md)

## One link, five states, one winner

A link can be unvisited (`:link`) or visited (`:visited`), and on top of that it can have keyboard focus (`:focus-visible`), sit under the pointer (`:hover`) or be pressed (`:active`). Several of these match at once. All five selectors have the same specificity, so the cascade falls back on order of appearance: the matching rule written last wins. Hence the old mnemonic LoVe HAte, for link, visited, hover, active. `:hover` must come after `:visited`, or a visited link never reacts to the pointer. `:active` must come after `:hover`, because a pressed link is also hovered. This page adds `:focus-visible` between `:visited` and `:hover`, so keyboard users get a clear outline and the pointer states still win.

The exercise from 2023 had four of those rules, in green, pink, red and yellow, and three links drawn as boxes with inline styles. One flaw shows what the order cannot fix: the first box had a yellow background and `:active` turned its text yellow, so the label vanished while you pressed it. On the lesson page every state passes WCAG AA contrast, and `:active` is dark text on a yellow highlight.

## What the page asks of you

The state playground forces any mix of states onto one link and lets you drag or move the five rules into a new order, or shuffle them. The rules are rebuilt as real CSS in the order you set, so the browser decides the colour. Beside the link, a verdict names the winning rule for each property and the rules it beat, and warns when the order keeps a state from ever showing.

The challenge, "Order the rules", starts with the five rules in reverse. Move them up and down until three scenarios show their target colour: a visited link under the pointer, an unvisited link being pressed, and a keyboard-focused link that the pointer also rests on. Each scenario passes only when the computed colour of its specimen matches the target. When all three pass, the course bar marks the lesson as done.

Three sections then follow the link past its colour:

- Why `:visited` keeps a secret. Pages once read your browsing history by styling `:visited` and measuring the result. Browsers now let visited links change only colours, and `getComputedStyle` answers as if no link were visited ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors/Privacy_and_:visited)). A button asks for the colour of a link to the page you are on: you see the visited pink, the script is told the unvisited green.
- Focus. Three buttons styled with `:focus`, with `:focus-visible` and with the outline removed, and a log of which pseudo-classes matched for mouse and for keyboard. The third button shows why [WCAG 2.4.7](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) and [2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) exist.
- Links that tell the truth. A checker flags vague link texts ("läs mer", "click here"), bare addresses, very short texts and duplicates. A second button lists every link on the page by its name, roughly as a screen reader's links list would. The section also explains `target="_blank"` with `rel="noopener noreferrer"` ([MDN: noopener](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/noopener), [MDN: noreferrer](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/noreferrer)).

## How it is built

Plain HTML, CSS and JavaScript, with no build step. The page is in English.

- `index.html` is the lesson. The link-state rules sit in its own `<style>` block in LVHA order, so the lesson reads in the source as well as on screen. Layout and colour tokens are in `style.css`.
- `original.html` is the 2023 exercise as it was written, except that its three links now point to the first website at CERN, Wikipedia's article on hyperlinks and the Wayback Machine. The first commit (`git show 785d476:index.html`) has the page with its original links.
- `playground.js` and `challenge.js` each write the rules into a `<style>` element in the order on screen and read back what the browser computed. `truth.js` runs the `:visited` probe, the focus log and the link-text checker.
- `course.css` and `course.js` draw the course bar, the links between lessons and the motion button, byte-identical in all four lessons. Progress is stored in `localStorage` and carried between the lesson sites as `#done=` on the course links. Motion is on by default; the pause button turns it off and the choice is remembered.

The site is hosted on Vercel, and every push to `master` redeploys it.

## Run and test

```
git clone https://github.com/abdimannor/link-lab.git
cd link-lab
python3 -m http.server 8743
```

Then open http://127.0.0.1:8743/.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

The Playwright suite runs in Chromium, Firefox and WebKit and starts its own server on port 8743. `npx playwright test --project=chromium` runs it in one browser. It checks that the page loads without errors and passes axe-core in light and dark mode, that `original.html` is the 2023 exercise with only its links replaced, that `getComputedStyle` reports the unvisited colour for a visited link, that mouse focus matches `:focus` only while keyboard focus also matches `:focus-visible`, that the link-text checker flags vague, bare and duplicate texts, that the three links open in a new tab with `noopener noreferrer`, and that motion and the shared course files behave as in the other lessons. CI runs the same suite (`.github/workflows/test.yml`) and an HTML parse and local-link check (`check.yml`).

## The course

1. [Hello Web](https://github.com/abdimannor/hello-web): what an element means, apart from how it looks ([live](https://hello-web-kappa.vercel.app/))
2. [Tech World](https://github.com/abdimannor/tech-world): one external stylesheet, and why a class beats an element selector ([live](https://tech-world-zeta.vercel.app/))
3. Link Lab: the states of a link, and why their order decides the colour (this lesson)
4. [Dress Code](https://github.com/abdimannor/dress-code): external, internal and inline CSS, and which rule wins the cascade ([live](https://dress-code-bay.vercel.app/))

Previous lesson: [2, Tech World](https://github.com/abdimannor/tech-world) · Next lesson: [4, Dress Code](https://github.com/abdimannor/dress-code)

## License

MIT, see [LICENSE](LICENSE).
