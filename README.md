# Web Tereza Mrhálková · koučink

**Web:** https://terezamrhalkova.github.io/terezamrhalkova-web/

## Jak upravit text

1. V tabulce klikni u sekce na **upravit**.
2. Přepiš text.
3. Vpravo nahoře klikni na zelené **Commit changes…** a v okně ještě jednou na **Commit changes**.

Za minutu až dvě je změna na webu. Když ji nevidíš, obnov stránku.

| Sekce na webu | |
|---|---|
| Úvod: motto, věta pod ním a tlačítko | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/01-uvod.md) |
| Co u mě najdeš: text vlevo a body vpravo | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/02-co-u-me-najdes.md) |
| O mně | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/03-o-mne.md) |
| Vzdělání a praxe | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/04-vzdelani-a-praxe.md) |
| Kde se se mnou ještě můžeš potkat | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/05-kde-me-potkas.md) |
| Jak spolupracujeme | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/06-jak-spolupracujeme.md) |
| Tři kroky: konzultace, dotazník, setkání | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/07-tri-kroky.md) |
| Cena a praktické informace | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/08-cena.md) |
| Blog: nadpis a úvodní věta | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/09-blog.md) |
| E-book Chvilka pro sebe (teď skrytý, na webu není) | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/09-chvilka-pro-sebe.md) |
| Kontakt: Ozvi se | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/10-kontakt.md) |
| Stránka Zásady ochrany osobních údajů | [upravit](https://github.com/terezamrhalkova/terezamrhalkova-web/edit/main/texty/11-zasady.md) |

## Jak přidat článek na blog

1. Otevři **[nový článek](https://github.com/terezamrhalkova/terezamrhalkova-web/new/main?filename=_posts/2027-01-31-nazev-clanku.md&value=---%0A---%0A%23%20Nadpis%20%C4%8Dl%C3%A1nku%0A%0A%C3%9Avod%20%C4%8Dl%C3%A1nku.%20Uk%C3%A1%C5%BEe%20se%20i%20na%20hlavn%C3%AD%20str%C3%A1nce%20pod%20nadpisem.%0A%0A%23%23%20Mezinadpis%0A%0AZbytek%20%C4%8Dl%C3%A1nku.%0A)**. Otevře se stránka s předvyplněnou kostrou.
2. Nahoře přepiš název souboru: nejdřív datum, pak krátký název bez háčků, čárek a mezer. Třeba `2027-01-31-jak-nastavovat-hranice.md`. Název se objeví v adrese článku.
3. Přepiš nadpis a text. Dva řádky s pomlčkami úplně nahoře nech být.
4. Klikni na zelené **Commit changes…** a v okně ještě jednou na **Commit changes**.

Článek se sám zařadí podle data, nejnovější je nahoře. Na hlavní stránce jsou poslední tři, ostatní najdeš pod odkazem Všechny články. Zveřejní se hned po uložení, i když má v názvu pozdější datum.

**Co se ukáže na hlavní stránce:** nadpis a všechno až po první mezinadpis (`## …`). Ten je klikací a rozbalí zbytek článku. Když článek mezinadpis nemá, ukáže se první odstavec a odkaz „Číst celý článek“.

**Číslovaný seznam rozdělený mezinadpisem** začne znovu od 1. Aby pokračoval třeba od 6, dej těsně nad jeho první bod řádek `{: start="6"}`.

Hotový článek upravíš nebo smažeš ve [složce _posts](https://github.com/terezamrhalkova/terezamrhalkova-web/tree/main/_posts) (objeví se s prvním článkem).

Kdyby se kostra nepředvyplnila, zkopíruj si ji odsud:

```
---
---
# Nadpis článku

Úvod článku. Ukáže se i na hlavní stránce pod nadpisem.

## Mezinadpis

Zbytek článku.
```

## Značky v textu

| Napíšeš | Na webu bude |
|---|---|
| prázdný řádek | nový odstavec |
| `## Nadpis` | nadpis (počet křížků nech, jak je) |
| `**slovo**` | **tučně** |
| `*slovo*` | *kurzívou* |
| `- text` | bod v seznamu |
| `> text` | velká modrá věta |
| `[text](adresa)` | odkaz |
| `**[text](adresa)**` na samostatném řádku | tlačítko |

U odkazů a tlačítek měň jen text v hranatých závorkách. Adresu v kulatých závorkách nech být, pokud nechceš, aby vedly jinam.

## Na co si dát pozor

- Soubory ve složce `texty` nepřejmenovávej a nemaž. Web by se přestal aktualizovat.
- Když se něco pokazí, na webu zůstane poslední funkční verze. Předchozí znění každého souboru najdeš pod tlačítkem **History**.

## Ostatní soubory (vzhled, není potřeba měnit)

- `index.html`, `blog.html`, `zasady.html`: rozvržení stránek
- `_layouts`, `_includes`: společná kostra, hlavička a patička
- `styles.css`: barvy a písmo podle brand manuálu
- `fonts`: písmo Karla (licence OFL)
- `nahled.png`: obrázek při sdílení odkazu
