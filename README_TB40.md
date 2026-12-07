# MSys_TB40_PROG - archivio dei progetti in lavorazione (progetti e pagine)

Cartella e database rinominati da MSys_TB40 a MSys_TB40_PROG il 2026-11-22 (gli oggetti restano MSys_TB40_*:
la chiave di estrazione non cambia). Creato il 2026-11-14 unendo le tabelle 401 e 402 (TAB_CONTROL_MASTER_(401_402_501_502)).

## Database
- `MDB\MSys_TB40_PROG.mdb`      back-end: solo tabelle
- `MDB\GE_MSys_TB40_PROG.mdb`   front-end: query, form, moduli comuni

## Tabelle
| Tabella | Ex | Ruolo |
|---|---|---|
| `MSys_TB40_Tb01_PROGETTI` | `MSys_TAB401_GE_TabContr_MASTER` | progetti MASTER; `Scel_b` = progetto attivo |
| `MSys_TB40_Tb01_PROGETTI_TMP` | `MSys_TAB401_GE_TabContr_MASTER_TMP` | copia di lavoro |
| `MSys_TB40_Tb02_PAGINE` | `MSys_TAB402_VISUAL_PAG_MASTER` | pagine: SottoForm_01..12 e form da caricare |
| `MSys_TB40_Tb02_PAGINE_TMP` | `MSys_TAB402_VISUAL_PAG_MASTER_TMP` | copia di lavoro |

Relazione `REL_TB40_PROGETTI_PAGINE`: Tb01.COD_PROGETTO_s 1 -> N Tb02.COD_PROGETTO_s,
integrita referenziale con aggiornamento ed eliminazione a catena (indice univoco `UQ_COD_PROGETTO_s`).

## Chiave di estrazione
`MSys_TB40_*`  -  query: `MSys_TB40_Qry01_*` (progetti), `MSys_TB40_Qry02_*` (pagine)

## Usato da
Applicazione MASTER `MSYS_ATTIVA_GEST\MDB\MSYS_ATTIVA_GEST_OGGETTI.mdb` (tabelle collegate).

Collegato anche da `MSys_TB99_LINK\MDB\MSys_TB99_LINK.mdb` (catalogo dei collegamenti di tutti i microprogetti).
