# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 88 / 100 | 100 / 100 |
| WAVE (Errors a Contrast Errors) | 2 Errors, 3 Contrast Errors | 0 Errors, 0 Contrast Errors (0 Alerts) |
| Test klávesnicí | Chybějící fokus a přetékání na 320 px | Plně průchozí přes Tab / Shift+Tab, funkční skip-link |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkazy v navigaci a kontaktech měly malou klikací plochu pro dotykové ovládání | Ruční kontrola | `95d0a68` | 2.5.8 |
| Dlouhé odkazy a buňky tabulky mohly při zvětšení rozestupů textu přetéct | DevTools | `217a79c` | 1.4.12 |
| Prvek se zaměřením mohl být při posunu stránky příliš blízko horního okraje | Test klávesnicí | `6d8f12b` | 2.4.11 |



## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Změna barvy pozadí na tmavou | Splněno |
| prefers-contrast: more | Text má kontrast a odkazy jsou podtržené | Splněno |
| prefers-reduced-motion: reduce | Karty se při najetí myší nezvedají | Splněno |
| prefers-reduced-transparency: reduce | Pozadí karet je neprůhledné | Splněno |
| forced-colors: active | Okraje tlačítek a karet | Splněno |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ 

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny tři obrázky mají atribut alt |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video ani audio vyžadující titulky |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video vyžadující audiokomentář |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý přenos |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video vyžadující audiokomentář |
| 1.3.1 | Info and Relationships | A | Splněno | header, nav, main, section, article, table s caption a th scope, footer |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá pořadí čtení shora dolů |
| 1.3.3 | Sensory Characteristics | A | Splněno | Navigace a popisy se nespoléhají pouze na tvar, barvu ani polohu prvku |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na šířku i na výšku v řežimu mobil |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný formulář |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou odlišeny nejen barvou, ale i podtržením při najetí nebo v režimu kontrastu |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Ověřeno přes WAVE (0 chyb kontrastu, text #111827 na #ffffff má kontrast 17.73:1 a splňuje AA i AAA) |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma a mezer jsou v pořádku i přes 400% zoomu |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je zapsán v HTML, nejsou použity obrázky textu |
| 1.4.10 | Reflow | AA | Splněno | Na šířce 320 px (ověřeno v DevTools) se obsah přeskládá do jednoho sloupce bez vodorovného posuvníku |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet a tabulky |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvětšení řádkování a rozestupů písmen nedochází k ořezání textu |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Žádný vyskakovací okno |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a přeskočení na obsah jsou plně ovladatelné z klávesnice (Tab, Shift+Tab, Enter) |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus klávesnice nikde neuvízne a lze projít celou stránku tam i zpět |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednoznakové klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky běžící, rolující ani blikající obsah |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz „Přejít na obsah“ |
| 2.4.2 | Page Titled | A | Splněno | Stránka má titulek „Kryštof Vocílka – osobní stránka“ v elementu title |
| 2.4.3 | Focus Order | A | Splněno | Ověřeno přes záložku Order ve WAVE – pořadí fokusu odpovídá logickému toku stránky shora dolů |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají srozumitelný text |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce mají jasné a popisné nadpisy h2/h3 |
| 2.4.7 | Focus Visible | AA | Splněno | Všechny interaktivní prvky mají výrazný obrys (pravidlo :focus-visible) |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Žádný prvek se zaměřením není zakrytý pevnou lištou a posuv je ošetřen přes scroll-padding-top |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani tažená gesta |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až při uvolnění tlačítka myši |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů odpovídá jejich přístupnému názvu |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka se neovládá pohybem ani nakláněním zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetahováním |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci a kontaktech mají zvětšenou klikací plochu |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk stránky je určen atributem lang="cs" |
| 3.1.2 | Language of Parts | AA | Splněno | Celý text je v češtině, cizojazyčné výrazy jsou jen názvy dovedností |
| 3.2.1 | On Focus | A | Splněno | Zaměření prvku klávesnicí nevyvolá žádnou neočekávanou změnu kontextu ani přesměrování |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy měnící nastavení |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace v záhlaví má neměnnou strukturu a pořadí položek |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy na GitHub a e-mail jsou na celé stránce označeny a stylovány jednotně |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontaktní údaje jsou přehledně umístěny v sekci Kontakt na konci stránky |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář s validací vstupů |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná vstupní pole pro uživatele |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou žádné formuláře |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá žádná uživatelská data |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není žádný vícekrokový formulářový proces |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlášení uživatele |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity standardní HTML elementy se správnými atributy |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka negeneruje dynamické stavové zprávy bez fokusu |
