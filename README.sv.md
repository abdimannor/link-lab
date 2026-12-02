# Link Lab

En besökt länk under muspekaren matchar `:visited` och `:hover` samtidigt, och de två reglerna har samma specificitet, så den som står senast bestämmer färgen. Efter lektionen kan du ordna länkens fem tillstånd så att vart och ett kan synas, och förklara varför webbläsaren säger till skript att du aldrig har besökt en enda länk.

Lektion 3 av 4 i Webbkursen, en kort webbkurs byggd på mina första kursuppgifter. Live: [link-lab-flax.vercel.app](https://link-lab-flax.vercel.app/) · English: [README.md](README.md)

## En länk, fem tillstånd, en vinnare

En länk är antingen obesökt (`:link`) eller besökt (`:visited`), och utöver det kan den ha tangentbordsfokus (`:focus-visible`), ligga under pekaren (`:hover`) eller vara nedtryckt (`:active`). Flera av dem matchar på en gång. Alla fem selektorerna har samma specificitet, så kaskaden faller tillbaka på ordningen i koden: den matchande regeln som står sist vinner. Därav den gamla minnesregeln LoVe HAte, för link, visited, hover, active. `:hover` måste stå efter `:visited`, annars reagerar en besökt länk aldrig på pekaren. `:active` måste stå efter `:hover`, eftersom en nedtryckt länk också är hovrad. Den här sidan lägger till `:focus-visible` mellan `:visited` och `:hover`, så att tangentbordsanvändare får en tydlig ram medan pekarens tillstånd fortfarande vinner.

Övningen från 2023 hade fyra av reglerna, i grönt, rosa, rött och gult, och tre länkar ritade som rutor med inline-stilar. Ett fel i den visar vad ordningen inte kan laga: den första rutan hade gul bakgrund och `:active` gjorde texten gul, så etiketten försvann medan man tryckte. På lektionssidan klarar varje tillstånd kontrastkravet i WCAG AA, och `:active` är mörk text på gul markering.

## Vad sidan ber dig göra

Lekplatsen tvingar fram valfri blandning av tillstånd på en länk och låter dig dra eller flytta de fem reglerna till en ny ordning, eller blanda dem. Reglerna byggs om som riktig CSS i den ordning du valt, så det är webbläsaren som avgör färgen. Bredvid länken anger en förklaring vilken regel som vann för varje egenskap och vilka den slog, och varnar när ordningen gör att ett tillstånd aldrig kan synas.

Utmaningen, "Order the rules", börjar med de fem reglerna i omvänd ordning. Flytta dem upp och ner tills tre scenarier visar sin målfärg: en besökt länk under pekaren, en obesökt länk som trycks ned och en länk med tangentbordsfokus som pekaren också vilar på. Ett scenario godkänns först när den beräknade färgen på exemplet stämmer med målet. När alla tre är godkända markeras lektionen som klar i kursraden.

Sedan följer tre avsnitt som tar länken bortom färgen:

- Varför `:visited` håller tyst. Sidor kunde förr läsa ut besökarens webbhistorik genom att styla `:visited` och mäta resultatet. I dag får besökta länkar bara byta färger, och `getComputedStyle` svarar som om ingen länk var besökt ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors/Privacy_and_:visited)). En knapp frågar efter färgen på en länk till sidan du står på: du ser den besökta rosa färgen, skriptet får höra den obesökta gröna.
- Fokus. Tre knappar, stylade med `:focus`, med `:focus-visible` och med ramen borttagen, och en logg över vilka pseudoklasser som matchade med mus och med tangentbord. Den tredje knappen visar varför [WCAG 2.4.7](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) och [2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) finns.
- Länkar som säger sanningen. En granskare pekar ut vaga länktexter ("läs mer", "click here"), nakna adresser, mycket korta texter och dubbletter. En andra knapp listar varje länk på sidan med dess namn, ungefär som en skärmläsares länklista. Avsnittet förklarar också `target="_blank"` med `rel="noopener noreferrer"` ([MDN: noopener](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/noopener), [MDN: noreferrer](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/noreferrer)).

## Hur sidan är byggd

Ren HTML, CSS och JavaScript, utan byggsteg. Sidan är på engelska.

- `index.html` är lektionen. Reglerna för länkens tillstånd står i sidans eget `<style>`-block i LVHA-ordning, så att lektionen går att läsa i koden lika väl som på skärmen. Layout och färgvariabler ligger i `style.css`.
- `original.html` är övningen från 2023 som den skrevs, förutom att de tre länkarna nu går till den första webbplatsen hos CERN, Wikipedias artikel om hyperlänkar och Wayback Machine. Första commiten (`git show 785d476:index.html`) har sidan med de ursprungliga länkarna.
- `playground.js` och `challenge.js` skriver var för sig in reglerna i ett `<style>`-element i den ordning som visas och läser tillbaka vad webbläsaren räknade fram. `truth.js` sköter `:visited`-provet, fokusloggen och granskaren av länktexter.
- `course.css` och `course.js` ritar kursraden, länkarna mellan lektionerna och rörelseknappen, byte för byte lika i alla fyra lektioner. Framstegen sparas i `localStorage` och följer med mellan lektionssajterna som `#done=` på kurslänkarna. Rörelse är på från början; pausknappen stänger av den och valet sparas.

Sajten ligger på Vercel och byggs om vid varje push till `master`.

## Köra och testa

```
git clone https://github.com/abdimannor/link-lab.git
cd link-lab
python3 -m http.server 8743
```

Öppna sedan http://127.0.0.1:8743/.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

Playwright-sviten körs i Chromium, Firefox och WebKit och startar en egen server på port 8743. `npx playwright test --project=chromium` kör den i en enda webbläsare. Den kontrollerar att sidan laddar utan fel och klarar axe-core i ljust och mörkt läge, att `original.html` är övningen från 2023 med bara länkarna utbytta, att `getComputedStyle` rapporterar den obesökta färgen för en besökt länk, att musfokus bara matchar `:focus` medan tangentbordsfokus också matchar `:focus-visible`, att granskaren pekar ut vaga, nakna och dubblerade texter, att de tre länkarna öppnas i ny flik med `noopener noreferrer`, och att rörelseknappen och de gemensamma kursfilerna fungerar som i de andra lektionerna. CI kör samma svit (`.github/workflows/test.yml`) och en kontroll av HTML och lokala länkar (`check.yml`).

## Kursen

1. [Hello Web](https://github.com/abdimannor/hello-web): vad ett element betyder, oberoende av hur det ser ut ([live](https://hello-web-kappa.vercel.app/))
2. [Tech World](https://github.com/abdimannor/tech-world): en extern stilmall, och varför en klass slår en elementselektor ([live](https://tech-world-zeta.vercel.app/))
3. Link Lab: länkens tillstånd, och varför ordningen avgör färgen (den här lektionen)
4. [Dress Code](https://github.com/abdimannor/dress-code): extern, intern och inline-CSS, och vilken regel som vinner kaskaden ([live](https://dress-code-bay.vercel.app/))

Föregående lektion: [2, Tech World](https://github.com/abdimannor/tech-world) · Nästa lektion: [4, Dress Code](https://github.com/abdimannor/dress-code)

## Licens

MIT, se [LICENSE](LICENSE).
