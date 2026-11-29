# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 / 100 | 100 / 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 1 Contrast Error (nízký kontrast sekundárního textu na průhledné kartě) | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Funkční skip link i viditelný fokus, ale odkaz na e-mail měl výšku pod 24 px | Všechny interaktivní prvky dostupné přes Tab/Shift+Tab, zřetelný fokus, žádná past klávesnice |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Klikací plocha odkazu na e-mail v sekci Kontakt byla menší než 24 × 24 px | Ruční kontrola v DevTools | `6a423cd` | 2.5.8 |
| Dlouhá e-mailová adresa přetékala z karty při zvětšení rozestupů písma a slov na úzkém displeji | Test rozestupů textu v DevTools (400 % přiblížení) | `2725294` | 1.4.12 |
| Nízký kontrast ohraničení (`#cbd5e1`) a sekundárního textu (`#475569`) na poloprůhledné kartě | WAVE a kontrola kontrastu v DevTools | `4e2b9dd` | 1.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka se přepnula do tmavých barev (`#0f172a` pozadí, světlý text) a posuvníky prohlížeče se přizpůsobily tmavému režimu. | Ano |
| prefers-contrast: more | Pozadí se změnilo na čistě bílé s černým textem (WCAG AAA), zmizel přechod i průhlednost karet, zesílily rámečky a podtrhly se všechny odkazy. | Ano |
| prefers-reduced-motion: reduce | Vypnulo se plynulé rolování stránky, animace najetí na odkazy i posun karet projektů při najetí myší. | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí karet se změnilo na plnou neprůhlednou barvu a vypnulo se rozostření (`backdrop-filter`). | Ano |
| forced-colors: active | Aplikovaly se systémové barvy (`Canvas`, `CanvasText`, `ButtonFace`, `Highlight`, `LinkText`) a zůstaly viditelné okraje karet, navigačních tlačítek i fokusový obrys. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky (profilová fotografie v `#o-mne` i tři náhledy v `#projekty`) mají výstižný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný předtočený zvukový ani obrazový záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje žádné video vyžadující titulky. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje žádné video vyžadující audiokomentář nebo textovou alternativu. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádné živé audio ani video vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Stránka používá sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`, `address`), hierarchii nadpisů `h1`–`h3` a tabulku s `caption`, `thead` a `th` s atributy `scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá logickému pořadí čtení na mobilu i desktopu (hlavička, navigace, O mně, Projekty, Dovednosti, Kontakt, patička). |
| 1.3.3 | Sensory Characteristics | A | Splněno | Odkazy a navigace se neodvolávají výhradně na tvar, barvu, velikost ani polohu prvků na stránce. |
| 1.3.4 | Orientation | AA | Splněno | Responzivní rozvržení funguje na výšku (portrait) i na šířku (landscape) bez omezení orientace displeje. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje žádné formulářové vstupy pro zadávání osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným rozlišovacím znakem; odkazy v textu jsou podtržené (`text-decoration-thickness: 2px`) a aktivní prvky mění i pozadí nebo obrys. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nespouští žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Běžný text (`#1e293b` na `#ffffff`, kontrast přes 14:1) i sekundární text (`#334155`, kontrast přes 9:1) splňují minimum 4,5:1 ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Použity relativní jednotky (`rem`, `em`, `%`), takže při přiblížení stránky na 200 % zůstává veškerý text čitelný bez ořezání. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je vykreslen pomocí HTML a CSS, nikoli jako obrázek textu. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px (400 % přiblížení) se obsah přeskupí do jednoho sloupce a dlouhý e-mail se zalomí (`overflow-wrap: anywhere`) bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámečky karet, obrázků a tabulky (`--border: #94a3b8`) i fokusový obrys (`outline: 3px solid var(--primary)`) mají dostatečný kontrast vůči okolí. |
| 1.4.12 | Text Spacing | AA | Splněno | Při přepsání `line-height`, `letter-spacing` a `word-spacing` v DevTools se žádný text nepřekrývá ani neořezává. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje žádný dodatečný vyskakovací obsah při najetí myší nebo zaměření fokusem. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky (`skip-link`, odkazy v navigaci i e-mail v kontaktu) jsou ovladatelné klávesnicí (`Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus klávesnice nikde neuvízne a lze jím projít celou stránku vpřed i vzad (`Shift+Tab`). |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje žádný automaticky běžící pohyb, animaci ani aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz `<a class="skip-link" href="#obsah">Přejít na obsah</a>`, který přeskočí hlavičku a navigaci přímo na hlavní obsah. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný titulek `<title>Jakub Moravec – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení klávesnicí odpovídá logickému pořadí prvků v HTML (skip link → navigace → kontakt). |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají srozumitelný text vyjadřující svůj cíl („Přejít na obsah“, „O mně“, „Projekty“, „Dovednosti“, „Kontakt“, „jakubmor2008@seznam.cz“). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci, nikoli web s více podstránkami. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce i projekty mají výstižné nadpisy (`h1`–`h3`) a tabulka má `caption` i záhlaví sloupců a řádků. |
| 2.4.7 | Focus Visible | AA | Splněno | Pravidlo `:focus-visible` vykresluje viditelný `3px` obrys (`outline`) kolem každého prvku se zaostřením. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Hlavička není pevně ukotvená (`position: sticky` ani `fixed`), takže žádný prvek se zaostřením není při posunu stránky zakryt. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková gesta ani složité pohyby ukazatelem. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až při uvolnění tlačítka ukazatele (`click`), nikoli při stisknutí. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se shoduje s jejich přístupným názvem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá žádné funkce ovládané pohybem zařízení ani uživatele. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje žádné prvky ovládané tažením (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají dostatečný `padding` (`0.5rem 1rem`) a odkaz v kontaktu má nastaveno `min-width: 24px` a `min-height: 24px`. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element `<html>` má nastaven atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Veškerý text na stránce je v českém jazyce (včetně popisku tabulky „Přehled dovedností“). |
| 3.2.1 | On Focus | A | Splněno | Zaostření žádného prvku nevyvolává automatickou změnu kontextu ani přesměrování. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje žádné vstupní prvky formuláře. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jedna stránka, navigace se neopakuje napříč více podstránkami. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy v navigaci i karty projektů používají jednotnou strukturu, vzhled i pojmenování. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Jde o jednostránkovou prezentaci bez opakovaných prvků nápovědy či chatu. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář s ověřováním chyb vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná formulářová pole vyžadující popisek. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje žádný formulář, u kterého by se navrhovaly opravy chyb. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá žádná právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícekrokový formulář ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není žádné přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Stránka využívá standardní validní HTML značky (`a`, `nav`, `table`, `th`) se správnými rolemi a popisky (`aria-label`, `aria-labelledby`). |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy vyžadující `aria-live`. |