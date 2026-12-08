# Čtečka: dokumentace

Stav k 22. 11. 2026 (apk verze 6: čeština a noční režim, Katka potvrdila, že fungují). Popisuje, co čtečka je, jak je udělaná a proč, co je ověřené,
co nefungovalo a jak se to obešlo.

## 1. Co to je

Vlastní čtečka knížek s překladem slov po kliknutí. Vznikla, protože hotové aplikace jsou placené nebo
s reklamami. Zadání:

1. načíst knížku (původně PDF, teď i EPUB, FB2, TXT),
2. pamatovat si, kde čtení skončilo,
3. po kliknutí slovo přeložit,
4. udělat z knížky slovníček k vytištění,
5. u slova ukázat, jestli už bylo čtené nebo překládané.

Později přibylo: offline provoz, žádný sběr dat, instalace jako aplikace, hledání knížek v telefonu
(až po dotazu), změna jazyka knížky při čtení.

## 2. Tři způsoby, jak ji mít

| Kde | Jak | Poznámka |
|---|---|---|
| Android | `Ctecka.apk` z [Releases](https://github.com/katka1815/ctecka/releases/latest) | Všechny slovníky uvnitř, bez oprávnění k internetu, umí projít úložiště. Neaktualizuje se sama. |
| iPhone, jiný telefon | https://katka1815.github.io/ctecka/ a „Přidat na plochu" | Běží offline po prvním načtení; slovník jazyka se stáhne při prvním použití. |
| Počítač | stejná adresa, nebo `Spustit ctecku.bat` | Bat spustí místní server na portu 8765. |

Každé zařízení (a každá z těch tří cest) má **vlastní knihovnu a vlastní slovíčka**. Přenáší se jen ručně
přes „Záloha do souboru" a „Obnovit ze zálohy".

## 3. Z čeho se skládá

Čistý HTML, CSS a JavaScript bez sestavovacího kroku: soubor se upraví a je hotovo.

| Soubor | Co dělá |
|---|---|
| `index.html`, `style.css` | Stránka a vzhled (knihovna, čtení, slovníček). |
| `app.js` | Jádro: úložiště, načtení PDF, knihovna, čtení, okénko s překladem, slovníček. |
| `lang.js` | Jazyky, načítání slovníků, převod slova na základní tvar, složeniny. |
| `formats.js` | Načtení EPUB, FB2 a TXT (včetně vlastního čtení zip archivu). |
| `more.js` | Nabídka u knížky (obsah, hledání, záložky, vzhled), označený text, výslovnost, kartičky, záloha. |
| `pair.js` | Čtení s překladem vedle: párování vět dvou knížek a zvýraznění odpovídajícího slova. |
| `sw.js`, `manifest.webmanifest`, `icon-*.png` | Instalace z prohlížeče a offline provoz. |
| `dict/` | Slovníky jako datové soubory (175 MB). |
| `vendor/` | pdf.js 3.11 (čtení PDF). |
| `tools/` | Skripty v Pythonu, kterými slovníky vznikly. |
| `android/` | Zdroják androidího obalu a `build.sh`. |

`app.js` zpřístupňuje své funkce přes `window.App`; `more.js` je používá a do jádra se zapojuje dvěma
háčky (`App.hooks.open`, `App.hooks.render`).

## 4. Jak to funguje

### Knížka
Při nahrání se soubor jednou zpracuje na **stránky textu** a uloží do prohlížeče (IndexedDB). Čte se už jen
z toho, původní soubor není potřeba.

Čeština (od 21. 11. 2026) je jazyk knížky bez slovníku (`noDict` v `lang.js`): knížka se jen čte, klepnutí
na slovo nic neotevře a anglický slovník se nenačítá. Funguje i jako druhá knížka u překladu vedle.

- **PDF:** text se bere z pdf.js po kouscích s polohou; z nich se skládají řádky a odstavce (podle mezer
  mezi řádky a odsazení), spojují se rozdělená slova a zahazují čísla stran. Stránka čtečky = stránka PDF.
- **EPUB, FB2, TXT:** nemají stránky, text se dělí zhruba po 1600 znacích, kapitola začíná na nové stránce.
- **Obrázky:** u PDF se zjistí místo obrázku na stránce, stránka se vykreslí a obrázek se z ní vyřízne
  (funguje pro všechny druhy obrázků stejně). U EPUB a FB2 se berou přímo ze souboru. Vkládají se mezi
  odstavce podle polohy.
- **Obsah:** z EPUB (nav nebo ncx), z nadpisů FB2, z osnovy PDF, pokud ji má.
- **Původní PDF** se ukládá zvlášť (úložiště `files`) jen kvůli funkci „původní stránka".

Záznam knížky: `id, title, kind, lang, pages[], imgs{}, toc[], cover, pos{page, scroll}, counted[], marks[],
hls[], ms, chars`. Odstavce na stránce dělí `\n`, odstavec začínající znakem `\x01` je nadpis.

### Slovníky a překlad
Slovník jazyka je jeden soubor `dict/<kód>.js` se třemi tabulkami: hesla (česky, anglicky, původní
pravopis), tvary slov (tvar → základní tvar a popis tvaru) a popisy tvaru česky. Načítá se, až když je
potřeba.

- **Angličtina:** základní tvar se odhaduje pravidly (koncovky, tabulka nepravidelných sloves).
- **Ostatní jazyky:** základní tvar se hledá v tabulce tvarů z Wikislovníku a ze seznamů
  lemmatization-lists.
- **Jazyky bez českého slovníku** (latina, starořečtina, baskičtina, estonština, lužická srbština): ukáže
  se nejdřív anglický výklad, tlačítkem jde dopřeložit do češtiny přes anglicko-český slovník.
- **Složeniny** (němčina, estonština, baskičtina): když slovo ve slovníku není, zkusí se rozložit na známá
  slova; u němčiny se počítá se spojovacími hláskami.
- **Tvar slova:** pád, číslo, osoba, čas se berou z tabulek skloňování a časování ve Wikislovníku
  a převádějí do češtiny (`tools/gram.py`).
- **Anglické fráze:** 16,7 tisíce víceslovných hesel („give up") v `dict/en-phr.js`.

### Překlad vedle (`pair.js`)
Knížka se spáruje s jinou knížkou z knihovny, která je jejím překladem (čeština, angličtina, nebo jiný jazyk).
Stránky dvou vydání si neodpovídají, proto se párují **věty**:

1. Obě knížky se rozdělí na věty (konec věty = . ! ? … a velké písmeno za mezerou; věta nepřechází přes odstavec).
2. Každé slovo originálu dostane klíče ze svého výkladu ve slovníku (u jazyků bez českého slovníku přes angličtinu);
   slovo překladu klíč ze základního tvaru (angličtina) nebo začátku slova bez koncovky (čeština). Navíc se
   porovnávají jména a podobná slova (Gregor, Familie/family).
3. **Kotvy:** věty, které mají v překladu jasný protějšek (hlavně přes vzácná slova), a z nich nejdelší řada jdoucí
   stejným směrem. Platí jen kotvy v řadě aspoň tří, které spolu drží běžný poměr délek (osamocená chybná kotva
   by posunula celý pás). Přesně se pak páruje jen v pásu mezi sousedními kotvami, jinak by to u velké knížky trvalo minuty.
4. **Párování** (dynamické programování): úsek je 0–3 věty vlevo k 0–3 větám vpravo; hodnotí se podíl slov
   s překladem na druhé straně, poměr délek a srážka za vynechanou větu (předmluva, poznámky).

Výsledek se uloží do knížky (`pair: { id, tl, on, anchors, beads, sig, v }`) a počítá se znovu, jen když se změní
rozdělení na věty, jazyk knížky nebo verze postupu (`PV` v `pair.js`). Okno párování odhadne jazyk originálu podle
častých slov (`guessLang`) a upozorní, když knížka má nastavený jiný jazyk – se špatným slovníkem se páruje hůř. Po klepnutí na slovo se zvýrazní odpovídající věty
a slovo s nejbližším klíčem na podobném místě věty. Tlačítko **Opravit**: klepnutí na větu vlevo a pak vpravo
přidá ruční kotvu a věty se od ní spárují znovu. Zkoušeno i s odstavci jako dalším signálem – nepomohly, takže v postupu nejsou.

Ověřeno (Node a Chrome): Kafka *Proměna* německy ↔ anglicky (Gutenberg), i s uměle přidanou předmluvou a vynechaným
kusem; Goethe *Faust* (verše, 10 stran předmluvy navíc); začátek *Proměny* německy ↔ vlastní český překlad.
Kniha o 450 stranách se páruje asi 3 s. Bez slovníku (jazyk překladu „jiný“) sedí na *Proměně* 95 % vět
a žádná neujede o víc než pár vět; pás z kotev dává skoro totéž co pomalé párování bez pásu (Faust 99,6 %).
Sloupec s překladem ukazuje přesně spárované věty, bez okolního textu.

### Paměť slov
Pro každý základní tvar: kolikrát byl přečten, kolikrát přeložen a jestli je označen jako známý. Stránka
se počítá za přečtenou, když se z ní odejde tlačítkem „Další". Slova se pamatují zvlášť pro každý jazyk
a jsou společná pro všechny knížky v zařízení.

### Hledání
- **V jedné knížce:** tlačítko 🔍 v liště čtení (nebo Nabídka → Hledat). Prvních 200 výskytů s kouskem
  okolního textu; klepnutí skočí na stranu a nalezené slovo orámuje.
- **Ve všech knížkách:** pole „Hledat v názvech i textu knížek" v knihovně. Nahoře zůstanou knížky, které
  sedí názvem, pod nimi „V textu knížek": u každé knížky počet výskytů a prvních 5 míst. Klepnutí otevře
  knížku na té straně, „Ukázat všechny výskyty v téhle knížce" ji otevře s hledáním v Nabídce.
- Hledá se přesný řetězec bez ohledu na velikost písmen (ne podle základního tvaru, diakritika se nevynechává).
  Text knížek je už načtený v paměti, takže se nic nového neindexuje. (Přidáno 8. 12. 2026.)

### Vzhled
V Nabídce → Vzhled: barvy (podle systému, světlé, sépie, Živé, tmavé), písmo (Arial jako výchozí, systémové,
patkové, strojopis; stejná nabídka jako v Rozcestníku a Bradbury 1000), velikost, řádkování a okraje. Volba
se ukládá do IndexedDB (`look`) a písmo navíc do localStorage (`ctecka_font`), aby platilo hned při načtení.
Barvy Živé: Rich Mahogany text, Saffron hlavní tlačítka (text na nich Mahogany), na aktivní prvky a odkazy
tmavší teal #1a5f8f (kontrast WCAG AA), bez světle modré. Nad seznamem knížek je poznámka, že se knížky
zpracují jen v prohlížeči, a odkaz na e-knihy Městské knihovny v Praze.

### Noční režim
Tlačítko 🌙 v liště čtení (a Nabídka → Vzhled → Noční režim). Přes celou appku se položí vrstva
`#nightVeil` s `mix-blend-mode: multiply` v barvě `rgb(jas, 0, 0)`: zelená a modrá složka všeho na obrazovce
(text, obrázky, původní stránka PDF) se vynásobí nulou, zůstane jen červené světlo, a červená se ztlumí
podle jasu. Jas jde v krocích 100 až 3 % (výchozí 35 %), takže pod nejnižší jas telefonu. Pod vrstvou se
zapne tmavý motiv a barva lišty prohlížeče se přepne na černou. Červený filtr jde vypnout (pak je to jen
ztlumení). **Zapnutí se neukládá:** po zavření a otevření appky je noční režim vypnutý; pamatuje se jen jas
a filtr (localStorage `ctecka_night`). Když appka zůstane přes noc na pozadí, noční režim se vypne při
návratu po víc než 30 minutách mezi 6. a 20. hodinou.

### Androidí aplikace
Tenký obal: jedno okno s prohlížečem (WebView), které bere stránky čtečky z balíčku aplikace pod
smyšlenou adresou `https://ctecka.app/`. Navíc přidává, co web neumí: projití úložiště, hlas telefonu,
uložení souboru do Stažených, tisk a tlačítko Zpět.

## 5. Rozhodnutí a proč

| Rozhodnutí | Proč |
|---|---|
| Nejdřív verze pro počítač, mobil až potom | Tak znělo zadání; rychleji se na ní ladilo. |
| Slovníky offline, ne překladač po internetu | Nemá nic stát ani nic posílat ven; bezplatné překladače se navíc neosvědčily (viz 6). |
| Bez sestavovacích nástrojů a knihoven (kromě pdf.js) | Úprava = přepsat soubor. Nic se nemusí instalovat. |
| Nejdřív anglický výklad, čeština na vyžádání | Výslovné přání pro jazyky bez českého slovníku. |
| Apk bez oprávnění INTERNET | Záruka, že aplikace nemůže nic odeslat, ani kdyby chtěla. |
| Hledání knížek až po dotazu a povolení | Výslovné přání; povolení dává Android, čtečka jen požádá. |
| GitHub Pages, ne Cloudflare | Cloudflare má limit 25 MB na soubor, čtyři slovníky jsou větší. |
| Apk stavěné ručně (aapt2, javac, d8), bez Gradle | Jedna obrazovka nepotřebuje velký nástroj; stačí přenosná Java a Android SDK. |
| Zip pro EPUB napsaný vlastní | Prohlížeč umí rozbalovat sám (`DecompressionStream`), knihovna není potřeba. |
| Písmo Arial jako výchozí, jednotná nabídka písem ve všech appkách | Přání (2026-11-09): dobře čitelné jednoduché písmo, ve všech appkách stejný výběr. |
| Ukázka na katerinajochova.cz/projekty/ctecka bere slovníky odsud (GitHub Pages) | Tam jsou soubory nad 25 MB. Ukázku skládá web (`tools/projekty/sestav.mjs` v repu katerinajochova) z téhle složky, po změně čtečky ji tam stačí znovu sestavit. |
| Čeština bez slovníku | Překládat česky psanou knížku do češtiny nemá smysl; jde o to, aby šla číst (a mít noční režim). |
| Noční režim jako násobicí vrstva, ne barevný motiv | Vrstva zaručí jen červené světlo úplně všude (i obrázky a PDF), bez úprav každé barvy zvlášť, a jde ztlumit pod jas telefonu. |
| Noční režim se po novém otevření vypne | Přání (2026-11-21): ať ráno nepřijde do úplně tmavé appky. |
| Vynecháno: MOBI, rozpoznávání textu ve skenech, složky v knihovně | MOBI je uzavřený formát; rozpoznávání textu potřebuje desítky MB dat na jazyk; místo složek je hledání a řazení. |

## 6. Co nefungovalo a jak se to obešlo

| Problém | Řešení |
|---|---|
| Bezplatný Google překladač vracel z domácí sítě chybu 429 (příliš mnoho dotazů) a MyMemory překládal jednotlivá slova špatně | Přechod na offline slovníky (FreeDict, Wikislovník). |
| Prohlížeč neotevře čtečku přímo ze souboru tak, aby šla testovat a ukládat data | Spouští se přes místní server (`Spustit ctecku.bat`). |
| Slovníček zaplnila slova jako „the, be, and" | Filtr „přeskočit nejběžnější slova" (jen angličtina, podle seznamu 10 000 slov). |
| Okénko s překladem vyjíždělo mimo obrazovku | Poloha se ořezává do okna. |
| Hesla jako přípony („-ir"), čistě gramatické výklady a jména, která přebíjela běžná slova (šp. „casas") | Filtry při stavbě slovníků; jméno má přednost jen u slova s velkým písmenem. |
| Latinské příčestí vedlo na další tvar, ne na sloveso | Řetězení tvar → tvar → základ (nejvýš dva kroky). |
| Latinské -que, -ne, -ve | Přívěsek se odřízne, když zbytek slovník zná. |
| Estonský slovník měl jen 7,6 tisíce hesel | Hesla doplněna z tabulek překladů u anglických a českých hesel Wikislovníku (16,3 tisíce). Velké slovníky estonského institutu jsou zdarma, ale jen přes účet a klíč, proto použité nejsou. |
| Estonský „akuzativ" a německý „určitý tvar" ve Wikislovníku jen opakují jiné tvary | Při převodu do češtiny se zahazují. |
| PDF mívá obrázek rozsekaný na pruhy | Sousedící kusy se před vyříznutím spojí. |
| Aplikace z prohlížeče nesmí projít celý telefon (jen vybranou složku, a ne Stažené) | Proto vzniklo apk, které to po povolení umí. |
| V androidím okně nefunguje hlas prohlížeče ani stahování souborů | Obal je dělá sám (hlas telefonu, uložení do Stažených). |
| GitHub přihlášení nemá právo nahrávat automatizace, takže apk nejde stavět v cloudu | Staví se na počítači ve složce `C:\Users\42073\android-build`. |
| Hledání v telefonu našlo i vstupenky a účtenky | Filtr podle počtu stran (výchozí: aspoň 3); počet stran dodá v apk telefon, v prohlížeči se PDF kvůli tomu otevře. |
| Překlad vedle ujížděl: německá knížka nahraná s předvoleným jazykem „angličtina“ dostala anglický slovník | Okno párování odhadne jazyk a nabídne přepnutí; po změně jazyka knížky se párování spočítá znovu. |
| Pár chybných kotev (shoda jen podle jmen) posunul celý pás o desítky vět | Platí jen kotvy v řadě aspoň tří, které spolu souhlasí. |
| Nad spárovaným úsekem visel začátek odstavce a dvě „souvislostní“ věty (ve Firefoxu bez posunutí vypadalo jako půl cizí strany) | Sloupec ukazuje jen spárované věty. |
| Service worker bral soubory „nejdřív ze sítě“, ale přes HTTP cache prohlížeče, takže úpravy se projevily až po hodině | Žádost jde s `cache: 'no-cache'`, instalace s `reload`; staré verze cache se při aktivaci mažou. |
| `build.sh` nebalil nový `pair.js`, apk by párování neměla | Doplněno; nový soubor čtečky je nutné přidat do `build.sh` i do `FILES` v `sw.js`. |
| Zobrazení původní stránky potřebuje původní PDF, které se dřív neukládalo | Od verze 2 se ukládá; starší knížky je potřeba nahrát znovu. |

## 7. Co je ověřené a co ne

**Ověřeno v Chromu na počítači** (i na šířce mobilu), na testovacích knížkách:
nahrání PDF, EPUB, FB2 a TXT včetně obrázků a obálek, překlad slova, tvar slova, složeniny, fráze,
překlad označeného textu, zvýraznění, záložky, obsah, hledání, vzhled, kartičky, export, záloha s obnovou,
původní stránka, přejmenování, offline paměť, nahrání víc souborů najednou.

Překlad vedle (Chrome a Node, na textových souborech z Gutenbergu): párování, zvýraznění slov oběma směry,
oprava, upozornění na špatný jazyk, mobilní rozložení, uložení po obnovení stránky.

Hledání ve všech knížkách (8. 12., Chrome, dvě TXT knížky): výsledky, počty výskytů, skok na stranu
s orámovaným slovem, „Ukázat všechny" a tlačítko 🔍.

Čeština a noční režim (21. 11., Chrome): česká TXT knížka se otevře bez slovníku, klepnutí na slovo nic
neotevře; v nočním režimu má snímek obrazovky zelenou i modrou složku nulovou (jen červená, max. 89 z 255
při jasu 35 %); po obnovení stránky je noční režim vypnutý a jas zůstal uložený.

**Ověřeno Katkou na telefonu (apk):** čtení a hledání knížek v úložišti (najde všechna PDF).

**Ověřeno Katkou v prohlížeči (19. 10.):** překlad vedle s estonštinou („jakžtakž ujde“).

**Ověřeno Katkou (22. 11.):** čeština a noční režim po vydání verze 6 fungují („funguje“; na kterém zařízení, neuvedla).

**Ověřeno jen výpisem ze slovníku, ne v prohlížeči:** tvary slov v němčině, španělštině, italštině
a latině.

**Neověřeno:**
- Firefox (na počítači i v mobilu),
- iPhone,
- v apk: hlas telefonu, ukládání zálohy a exportu, tisk slovníčku, výběr jiných souborů než PDF
  a počítání stran u nalezených PDF (přidáno ve verzi 4), překlad vedle (verze 5), noční režim (verze 6),
- překlad vedle na skutečných PDF (zlomy stránek uprostřed vět a odstavců),
- noční režim na iPhonu a reset po návratu z pozadí (30 min, 6–20 h) na skutečném telefonu,
- hledání ve složce v prohlížeči (systémové okno nejde ovládat automaticky).

## 8. Známá omezení

- Skenovaná PDF (stránky jako obrázky) přečíst neumí.
- Kreslené ilustrace v PDF (čáry, grafy) se v textu neukážou, jen přes „původní stránku".
- Překlad je slovo po slovu, celé věty nepřekládá (celé věty ukáže jen překlad vedle, když je knížka v knihovně i přeložená).
- Překlad vedle: slovo se v překladu najde jen tehdy, když jeho výklad ve slovníku obsahuje slovo, které překladatel použil; jinak se zvýrazní jen věta. U jazyka překladu „jiný“ se páruje jen podle jmen a délky vět (na Proměně i tak 95 % vět).
- Hledání bere text přesně: „kocka" nenajde „kočka" a „went" nenajde „go".
- Odhad základního tvaru se u angličtiny občas splete („tired" → „tire").
- Když tvar odpovídá víc pádům, vypíšou se až tři možnosti; z věty se nepozná, která platí.
- Složenina se rozloží jen tehdy, když slovník zná všechny její části.
- Malé slovníky: baskičtina 7,4 tisíce hesel, hornolužická srbština 3,1 tisíce, dolnolužická 2,5 tisíce.
- Výslovnost závisí na hlasech v zařízení; latina se čte italsky, starořečtina novořecky.
- Soubory se stejným názvem se berou jako jedna knížka, i s jinou příponou.
- Záloha neobsahuje původní PDF a při obrázcích nad 15 MB ani obrázky.

## 9. Jak vydat novou verzi

1. Upravit soubory ve složce `ctecka`. Po přegenerování slovníků zvednout `DICT_V` v `lang.js`. Po změně postupu
   párování zvednout `PV` v `pair.js`. Nový soubor čtečky přidat do `FILES` v `sw.js` (a zvednout `SHELL`)
   a do seznamu v `build.sh`.
2. Web: `git add -A`, `git commit`, `git push`. GitHub Pages se přestaví samy do minuty.
3. Apk: v Git Bash `bash C:/Users/42073/android-build/build.sh <číslo verze>` (číslo vždy o jedna vyšší),
   potom `gh release create v<číslo> C:/Users/42073/android-build/Ctecka.apk`.
4. Zkopírovat `android-build/app` a `build.sh` do `ctecka/android/`, ať je zdroják v repozitáři aktuální.

**Podpisový klíč** `C:\Users\42073\android-build\ctecka.keystore` není v repozitáři a nesmí se ztratit.
Bez něj nejde nová verze nainstalovat přes starou; aplikace by se musela odinstalovat i s knížkami.

## 10. Zdroje a licence

- anglicko-český slovník a fráze: FreeDict eng-ces (GPL)
- němčina, francouzština, španělština, italština do češtiny: FreeDict (GPL)
- všechny jazyky: en.wiktionary.org přes kaikki.org a cs.wiktionary.org (CC BY-SA)
- tvary slov: github.com/michmech/lemmatization-lists (ODbL)
- nejběžnější anglická slova: google-10000-english
- čtení PDF: pdf.js (Apache 2.0)
