# Informativa sulla privacy di Zefiro Weather

Ultimo aggiornamento: 20 dicembre 2026 · Responsabile: NixoNode (sviluppatore indipendente) ·
Contatto: technicallynixo@gmail.com

Questo testo vale per l'edizione pubblica dell'app. È lo stesso che si legge in Impostazioni → Privacy.
Non è un parere legale: va riletto prima della pubblicazione sul Play Store.

## In breve
- Nessun account, nessuna pubblicità, nessuno strumento di analisi o di segnalazione automatica degli errori.
- La posizione resta sul telefono. Verso i servizi meteo parte solo una versione approssimata (circa 1 km).
- Le località salvate, le impostazioni e le previsioni conservate per la verifica restano sul telefono.
  Disinstallando l'app si cancellano.

## Posizione
- L'app chiede solo la posizione **approssimata** (permesso `ACCESS_COARSE_LOCATION`), e solo se scegli "Usa la mia
  posizione". Puoi anche usare solo le località cercate a mano.
- Per scaricare le previsioni le coordinate vengono arrotondate a due decimali (circa 1 km) prima di uscire dal
  telefono. Non viaggiano né il tuo nome né un identificativo del dispositivo o dell'installazione.

## Con chi parla l'app
| Servizio | Che cosa riceve | Perché |
|---|---|---|
| Open-Meteo.com | Coordinate arrotondate; testo cercato quando cerchi una località | Previsioni dei modelli, ricerca delle località |
| MET Norway (api.met.no) | Coordinate arrotondate | Seconda fonte di previsione |
| Protezione Civile (radar e allerte, GitHub) | Il riquadro di mappa e l'orario richiesti; per le allerte nessuna posizione | Radar e allerte ufficiali |
| ARPAV | Nessuna posizione: scarica i bollettini pubblici | Bollettini e valanghe del Veneto |
| OpenFreeMap | L'area di mappa che guardi | Mappa del radar |
| Meteostat (data.meteostat.net) | Il codice della stazione di riferimento, non la tua posizione | Verifica delle previsioni |
| GitHub (api.github.com) | Nessuna posizione: chiede qual è l'ultima versione pubblicata | Avviso di nuova versione, **solo nella versione per tester** (si spegne in Impostazioni) |

Ogni servizio vede l'indirizzo IP del telefono, come qualsiasi sito, e ha una propria informativa. L'app non
ne conserva i registri, e lo sviluppatore non riceve alcun dato.

## Dati conservati sul telefono
Località salvate, impostazioni, ultime previsioni (per usarle senza rete), copia delle previsioni dei modelli per
60 giorni (serve a confrontarle con le misure) e piccole copie temporanee di mappe e file delle stazioni.
Sono nell'archivio privato dell'app. Il backup automatico di Android può includerli.

## Notifiche
Le notifiche (pioggia in arrivo, riepilogo del mattino) si preparano sul telefono. Si attivano solo da
Impostazioni e si possono spegnere in qualsiasi momento.

## Minori
L'app non è pensata per raccogliere dati dei minori e non raccoglie dati personali.

## Diritti e contatti
Lo sviluppatore non conserva dati personali sugli utenti, quindi non ci sono dati da chiedere o cancellare presso
di lui. Per domande scrivi a technicallynixo@gmail.com. Aggiornamenti dell'app e novità: https://t.me/NixoNodeHub.

## Modifiche
Se cambia ciò che l'app invia o conserva, questa informativa viene aggiornata prima del rilascio e la data in alto
cambia.

---

# English summary
No accounts, ads, analytics or crash reporting. Only approximate location is requested, and only if you choose
"Use my location"; coordinates are rounded to two decimals (about 1 km) before being sent to Open-Meteo.com and
MET Norway. Radar and map tiles reveal the area you view to the Italian Civil Protection (radar) and OpenFreeMap.
The tester build also asks GitHub for the latest published version (no location sent; can be turned off in Settings).
Saved places, settings and the 60-day copy of forecasts used for the station check stay on the phone. The developer
receives no data. Contact: technicallynixo@gmail.com.
