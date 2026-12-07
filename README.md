# Příloha č. 14 Základních pravidel – data serveru příkladů

Tento repozitář zveřejňuje data serveru příkladů přílohy č. 14 Základních
pravidel pro zpracování archiválií (ZP) – *Závazné příklady popisu původců
a entit v ostatních rolích*. Příklady se upravují v aplikaci ELZA a ukládají
se na server příkladů. Server každou uloženou změnu zapíše jako jeden commit
a hned ji odešle sem. Kdokoli tak může nezávisle na serveru ověřit, co, kdy
a kdo uložil.

Dokumentace pravidel a serveru: <https://stands.nacr.cz/zp/pril14/next/>

## Větve

Každá instalace serveru odesílá data do vlastní větve. Historie větví spolu
nesouvisejí.

| Větev | Instalace |
|---|---|
| `prod` | provozní instalace – platné příklady |
| `test` | testovací instalace |
| `dev` | vývojová instalace; data se mohou kdykoli založit znovu |

Větev `main` obsahuje jen tento popis.

## Obsah větve instalace

| Soubor | Obsah |
|---|---|
| `entities/<číslo>.xml` | jeden příklad (entita) v aktuální revizi, formát CAM v2 (`http://cam.tacr.cz/2025`) |
| `invalid.txt` | zneplatněné příklady |
| `store.json` | verze uspořádání, číslo příštího nového příkladu a transakce, která commit vytvořila |
| `README.md` | podrobný popis uspořádání (anglicky) |

- Číslo příkladu je jeho trvalý klíč: nemění se a znovu se nepřiděluje.
  Soubor zneplatněného příkladu zůstává na místě.
- Jeden commit je jedna transakce serveru. Do větví instalací zapisuje jen
  server a historii nepřepisuje.
- Autorem commitu se změnou z ELZA je uživatel, který ji odeslal, uvedený
  jménem (např. „NArP: Jméno Příjmení“); totéž jméno nese `store.json`
  a revize příkladu. Počáteční import a zásahy správce serveru mají vlastní
  označení.

## Jak změny ověřit

```
git clone https://github.com/elzasw/zp-priloha-14.git
cd zp-priloha-14
git switch prod
git log --format='%h %ad %an  %s' --date=iso      všechny transakce
git log -p -- entities/123.xml                    historie příkladu 123
git show <commit>:entities/123.xml                příklad 123 ve stavu daného commitu
git diff <commit>~ <commit> -- entities/          co transakce změnila
```
