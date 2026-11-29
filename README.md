# Osobní stránka – Jakub Moravec

Responzivní a přístupná osobní prezentace vytvořená pomocí sémantického HTML5 a moderního CSS (přístup mobile-first, CSS proměnné, podpora uživatelských předvoleb systému a soulad s WCAG 2.2 na úrovni AA).

- **Nasazená verze:** https://kubajdino.github.io/osobni-stranka1/
- **Zpráva o přístupnosti:** [ACCESSIBILITY.md](./ACCESSIBILITY.md)

## Media rules

| Pravidlo `@media` | Co se mění a proč |
| :--- | :--- |
| `@media (min-width: 40em)` | Navigace se na tabletu přeskupí ze sloupce do řádku, sekce O mně srovná fotku vedle textu a projekty se rozloží do dvou sloupců pro lepší využití šířky displeje. |
| `@media (min-width: 60em)` | Rozšíří se hlavní kontejner a všechny tři karty projektů se zobrazí vedle sebe v jedné řadě pro přehledné zobrazení na noteboocích. |
| `@media (min-width: 80em)` | Zvětší se základní písmo, maximální šířka obsahu i vnitřní odsazení karet, aby stránka na širokém monitoru nepůsobila stísněně. |
| `@media (prefers-color-scheme: dark)` | Přepne barevné proměnné do tmavého schématu a spolu s `color-scheme: light dark` přizpůsobí i posuvníky prohlížeče. |
| `@media (prefers-contrast: more)` | Nastaví kontrast na úroveň WCAG AAA, vypne průhlednost karet i přechod na pozadí, zesílí rámečky na `2px` a podtrhne všechny odkazy. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Kombinuje čistě černé pozadí s bílým textem a světlými odkazy, aby zůstala zachována čitelnost WCAG AAA i v tmavém režimu. |
| `@media (prefers-reduced-motion: reduce)` | Vypne plynulé rolování stránky, přechody odkazů i posun karet projektů při najetí myší kvůli uživatelům citlivým na pohyb. |
| `@media (prefers-reduced-transparency: reduce)` | Nahradí poloprůhledné pozadí karet plnou barvou a vypne rozostření pozadí (`backdrop-filter`), aby byl text lépe čitelný. |
| `@media (forced-colors: active)` | Použije systémové barvy (`Canvas`, `CanvasText`, `ButtonFace`, `Highlight`, `LinkText`) a vykreslí výrazné rámečky i obrys fokusu pro režim vysokého kontrastu ve Windows. |