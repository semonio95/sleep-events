# sleep-events

Gli eventi di Pokémon Sleep in un solo file, `events.json`, che la companion Pokémon Sleep di Simone (scheda Sleep di Duo GBA) legge da sola al massimo ogni 12 ore. Qui ci sono solo dati pubblici del gioco, presi dalle News ufficiali: niente dati personali, niente credenziali.

## Formato di `events.json`

```json
{ "asof": "13 dicembre 2026", "events": [ { ... } ] }
```

`asof` è la data dell'ultimo controllo, scritta in italiano: la companion la mostra così com'è. Ogni evento:

| Campo | Obbligatorio | Cosa contiene |
|---|---|---|
| `id` | sì | breve, solo lettere minuscole, cifre e trattini (`holiday26`, `gsd42`). Non cambia mai: un evento con lo stesso `id` sostituisce quello che la companion ha già |
| `name` | sì | il nome ufficiale |
| `start`, `end` | sì | `[anno, mese, giorno]`. La companion mette lei le 4:00 del mattino: un evento che finisce lunedì 28 alle 3:59 ha `end` `[2026, 12, 28]` |
| `where` | sì | dove vale, in italiano (`Tutte le isole`, `Greengrass Isle e Greengrass Isle (Expert)`) |
| `kind` | no | `full` per Good Sleep Day, `new` per New Moon Day |
| `bonus` | sì | elenco di frasi in italiano: cosa cambia, con i numeri esatti |
| `prep` | no | elenco di frasi: cosa fare prima |
| `during` | no | elenco di frasi: cosa fare durante |
| `areas` | no | solo se i bonus valgono su certe isole: `greengrass`, `cyan`, `taupe`, `snowdrop`, `lapis` |
| `team` | no | il bonus ai Pokémon in squadra: `spec` (`skill`, `berry`, `ing`) oppure `types` (elenco di tipi in inglese minuscolo: `ice`, `fire`…), con `skillRate` (quante volte più spesso scatta la skill), `skillLv` (livelli in più), `ingMul`, `berryMul` |
| `favFixed` | no | tipi delle bacche preferite fissate dall'evento |
| `candyBoost` | no | `{ "shard": 5, "cap": 500, "name": "Candy Boost" }`: quante volte costano i Dream Shard, quante caramelle al giorno, il nome |
| `planNote` | no | una frase per «Dove andare lunedì» quando l'evento vale solo su un'isola |
| `skillWeek` | no | `true` per le Skill Week |
| `featured`, `featuredWhere` | no | i Pokémon che compaiono più spesso (nomi in inglese come nel gioco) e dove |

La companion tiene solo questi campi, testi fino a 600 caratteri e al massimo 30 eventi. Tutto il resto lo ignora.

## Come si aggiorna

Una volta alla settimana si legge https://www.pokemonsleep.net/en/news/ e:

1. per ogni notizia di tipo Events non ancora in `events.json`, si apre la notizia e si aggiunge l'evento con date, zone e bonus esatti, scritti in italiano nello stile degli altri;
2. se una notizia corregge un evento già presente, si corregge quello (stesso `id`);
3. si tolgono gli eventi finiti da più di 14 giorni;
4. si aggiorna `asof` con la data di oggi;
5. si controlla che il file sia JSON valido (`python3 -m json.tool events.json`) e si fa un solo commit su `main`.

Si scrive solo quello che la notizia ufficiale dice. Se un dato manca, quel campo si lascia fuori.
