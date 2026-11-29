## Media rules

| Pravidlo `@media` | Co se mění a proč |
| :--- | :--- |
| `@media (min-width: 40em)` | Navigace se na tabletu přeskupí ze sloupce do řádku, sekce O mně srovná fotku vedle textu a projekty se rozloží do dvou sloupců pro lepší využití šířky displeje. |
| `@media (min-width: 60em)` | Rozšíří se hlavní kontejner a všechny tři karty projektů se zobrazí vedle sebe v jedné řadě pro přehledné zobrazení na noteboocích. |
| `@media (min-width: 80em)` | Zvětší se základní písmo, maximální šířka obsahu i vnitřní odsazení karet, aby stránka na širokém monitoru nepůsobila stísněně. |
| `@media (prefers-color-scheme: dark)` | Přepne barevné proměnné do tmavého schématu a přizpůsobí i posuvníky prohlížeče, aby stránka neoslňovala v tmavém prostředí. |
| `@media (prefers-contrast: more)` | Nastaví kontrast na úroveň WCAG AAA, zesílí rámečky, podtrhne všechny odkazy a odstraní přechod na pozadí pro maximální čitelnost textu. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Kombinuje tmavé pozadí s nejvyšším kontrastem bílého textu a světlých odkazů, aby zůstala zachována čitelnost WCAG AAA i v tmavém režimu. |
| `@media (prefers-reduced-motion: reduce)` | Vypne plynulé rolování stránky, přechody odkazů i posun karet projektů při najetí myší kvůli uživatelům citlivým na pohyb. |
| `@media (prefers-reduced-transparency: reduce)` | Nahradí poloprůhledné pozadí karet plnou barvou a vypne rozostření pozadí (`backdrop-filter`), aby byl text lépe čitelný. |
| `@media (forced-colors: active)` | Použije systémové barvy (`Canvas`, `CanvasText`, `ButtonFace`, `Highlight`, `LinkText`) a vykreslí výrazné rámečky i obrys fokusu pro režim vysokého kontrastu ve Windows. |
