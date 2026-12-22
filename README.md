# Arcanum Renaissance · Italiano

Traduzione italiana amatoriale di *Arcanum: Of Steamworks and Magick Obscura* per [Arcanum Renaissance](https://github.com/adraenor/arcanum-modern), da usare con l'edizione inglese del gioco.

*Fan-made Italian translation for the English edition of Arcanum, with Renaissance's UAP 2.0.2 (Base and Race Mod) and Dergash Hotfixes 1.2.0.*

## Crediti

La traduzione italiana è opera di **Tommaso ([Sololuminoso](https://github.com/Sololuminoso))** e nasce dal suo progetto [**arcanum-traduzione**](https://github.com/Sololuminoso/arcanum-traduzione). Tommaso ha tradotto i testi inglesi originali, presi dai vecchi CD del gioco. Questo repository la adatta al formato dei language pack di Arcanum Renaissance.

*The Italian translation is by Tommaso (Sololuminoso), from his project [arcanum-traduzione](https://github.com/Sololuminoso/arcanum-traduzione), translated from the original English CD release.*

Altri crediti:

- *Arcanum* è stato creato da Troika Games.
- Arcanum Renaissance è sviluppato da adraenor e collaboratori, a partire da Arcanum Community Edition di Alex Batalov.
- La Unofficial Arcanum Patch (UAP) è di Drog Black Tooth, gli hotfix successivi sono di Dergash.
- Arcanum Improved Descriptions (AID) è di SCARaw e collaboratori, con licenza MIT.
- Durante l'adattamento, 25 testi mancanti sono stati aggiunti partendo dal [pack spagnolo](https://github.com/adraenor/arcanum-renaissance-spanish-pack) (Clan DLAN), poi corretti sui testi inglesi del gioco.

## Requisiti

- Arcanum in edizione inglese
- Arcanum Renaissance 2.6.0 o successivo
- UAP 2.0.2 e Hotfix 1.2.0, installabili dal launcher

## Installazione

1. Scarica `arcanum-it-1.0.3.zip` dalla pagina [Releases](../../releases) e confronta lo SHA-256 con quello pubblicato.
2. Copia lo ZIP, senza estrarlo, in `modern-ui/language-packs/` dentro la cartella del gioco.
3. Nel launcher apri **Languages** (dalla 2.6.5: **Game language**, poi **Manage languages…**), trova lo ZIP con le frecce, scegli **Import** e seleziona l'italiano.

Scegliendo **Disabled** si torna ai testi inglesi. Le voci restano in lingua originale.

## Contenuto

- `pack/interface.tsv`: interfaccia di Renaissance e del launcher
- `pack/global/` e `pack/module/`: dialoghi, diario, oggetti, libri, giornali e note
- `pack/notices/`: crediti e licenze

## Limiti noti

- Dalla 1.0.3 i personaggi si rivolgono al femminile a una protagonista donna in 1.259 battute che prima erano al maschile. Può restare qualche caso isolato: le segnalazioni sono benvenute.
- Le razze che il gioco riserva ai soli uomini (nani, gnomi, halfling e mezzogre) restano al maschile.
- Il filtro testuale `text_filter_sleep.mes` non è tradotto e resta quello del gioco.
- Le voci non sono doppiate.

## Modificare la traduzione

Tutti i testi sono in UTF-8 senza BOM. Nei file MES e DLG modifica solo i testi: identificatori, condizioni, effetti e coordinate devono restare invariati. In `interface.tsv` mantieni la chiave inglese, un tabulatore e la traduzione, con segnaposto come `%s` e `@s4@` nello stesso ordine.

Aggiorna la versione in `pack/pack.json`, poi esegui `python3 build.py` con Python 3.10 o successivo. ZIP e SHA-256 vengono creati in `dist/`.

## Licenza

Traduzione: [GPL-3.0-or-later](LICENSE). Descrizioni AID: [MIT](pack/notices/aid-mit.txt). I dettagli sono in [credits.txt](pack/notices/credits.txt). Il repository non contiene eseguibili, grafica, audio o archivi del gioco: serve una copia legittima di Arcanum.
