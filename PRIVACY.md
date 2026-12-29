# Informativa sulla privacy di Zefiro Weather

Ultimo aggiornamento: 29 dicembre 2026 · Responsabile: NixoNode (sviluppatore indipendente) ·
Contatto: nixonode@gmail.com

Questo testo vale per l'edizione pubblica dell'app. È lo stesso che si legge in Impostazioni → Privacy.
Non è un parere legale: va riletto prima della pubblicazione sul Play Store.

## In breve
- Nessun account, nessuna pubblicità, nessuno strumento di analisi. Nessun invio automatico degli errori: se lo
  consenti, l'app salva i rapporti sui problemi e un diario tecnico di 7 giorni solo sul telefono, e li mandi tu, se vuoi (vedi sotto).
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
| Open-Meteo.com | Coordinate arrotondate; testo cercato quando cerchi una località | Previsioni dei modelli, qualità dell'aria e pollini (dati Copernicus), ricerca delle località |
| MET Norway (api.met.no) | Coordinate arrotondate; nome e versione dell'app, contatto dello sviluppatore | Seconda fonte di previsione, solo mentre usi l'app |
| Protezione Civile (radar e allerte, GitHub) | Il riquadro di mappa e l'orario richiesti; per la pioggia dei prossimi minuti, la fascia d'Italia attorno alla località (circa 400 km), anche in background una volta all'ora se accendi l'avviso di pioggia; per le allerte nessuna posizione, anche in background ogni due ore se accendi il loro avviso | Radar e allerte ufficiali |
| ARPAV | Nessuna posizione: scarica i bollettini pubblici | Bollettini e valanghe del Veneto |
| OpenFreeMap | L'area di mappa che guardi | Mappa del radar |
| Meteostat (data.meteostat.net) | Il codice della stazione di riferimento, non la tua posizione | Verifica delle previsioni |
| GitHub (api.github.com e, solo se tocchi "Aggiorna", il download del file) | Nessuna posizione: chiede qual è l'ultima versione pubblicata | Avviso di nuova versione e aggiornamento, **solo nella versione per tester** (si spegne in Impostazioni) |
| Google Play Store (già presente sul telefono) | Nessuna posizione: versione di Zefiro e dati tecnici del dispositivo, usati da Google per dire se c'è un aggiornamento | Avviso di nuova versione, **solo nella versione del Play Store** (si spegne in Impostazioni) |

Ogni servizio vede l'indirizzo IP del telefono, come qualsiasi sito, e ha una propria informativa. Open-Meteo dichiara di
conservare per 90 giorni i registri tecnici, che possono contenere le coordinate arrotondate. Anche MET Norway registra l'indirizzo IP e le
coordinate arrotondate delle richieste. L'app non
ne conserva i registri, e lo sviluppatore non riceve alcun dato.

## Dati conservati sul telefono
Località salvate, impostazioni, ultime previsioni (per usarle senza rete), copia delle previsioni dei modelli per
60 giorni (serve a confrontarle con le misure) e piccole copie temporanee di mappe, file delle stazioni e risposte dei servizi meteo (previsioni dei modelli, aria, massima di ieri).
Sono nell'archivio privato dell'app. Il backup automatico di Android può includerli.

## Rapporti sui problemi
Alla prima apertura l'app chiede se può salvare sul telefono un breve rapporto quando si chiude per un errore. Se
rispondi di sì, il rapporto contiene: versione dell'app, modello e versione di Android, lingua, l'errore tecnico e lo
stato delle fonti meteo (errori e orari). Non contiene posizione, località né nomi: indirizzi con parametri e
coordinate vengono tolti. **Non parte mai nulla da solo**: all'apertura successiva puoi vedere cosa contiene e
scegliere se mandarlo (per esempio su Telegram a @NixoNode, o per mail), eliminarlo o rimandare. Si tengono gli ultimi
tre rapporti; si possono spegnere in Impostazioni e si cancellano con l'app.

Con lo stesso consenso l'app tiene anche un **diario tecnico**: brevi righe con l'ora su avvio dell'app, disegno dei
widget (tipo, misura e versione), aggiornamenti in background, notifiche ed errori delle fonti meteo. Non contiene
posizione, località né nomi (stessa pulizia dei rapporti). Resta solo sul telefono, al massimo 7 giorni e 200 kB: le righe
più vecchie si cancellano da sole, e tutto il diario si cancella spegnendo i rapporti. In Impostazioni, "Diario tecnico"
mostra cosa contiene; con "Invia" lo mandi tu come file di testo, a chi scegli.

## Notifiche
Le notifiche (pioggia in arrivo, allerte della Protezione Civile, riepilogo del mattino) si preparano sul telefono. Si attivano solo da
Impostazioni e si possono spegnere in qualsiasi momento.

## Minori
L'app non è pensata per raccogliere dati dei minori e non raccoglie dati personali.

## Diritti e contatti
Lo sviluppatore non conserva dati personali sugli utenti, quindi non ci sono dati da chiedere o cancellare presso
di lui. Per domande scrivi a nixonode@gmail.com. Aggiornamenti dell'app e novità: https://t.me/NixoNodeHub.

## Modifiche
Se cambia ciò che l'app invia o conserva, questa informativa viene aggiornata prima del rilascio e la data in alto
cambia.

---

# English summary
No accounts, ads or analytics; nothing is sent automatically. If you allow it, the app saves a short problem report on the phone after a crash (app/phone versions, technical error, source status; no location) and a technical log of the last 7 days (app start, widgets, background updates, source errors; no location, at most 200 kB) and you decide whether to send it. Only approximate location is requested, and only if you choose
"Use my location"; coordinates are rounded to two decimals (about 1 km) before being sent to Open-Meteo.com and
MET Norway. Radar and map tiles reveal the area you view to the Italian Civil Protection (radar) and OpenFreeMap.
The tester build also asks GitHub for the latest published version and, if you tap "Update", downloads it (no location sent; can be turned off in Settings).
The Play Store version asks the phone's Play Store whether an update exists: Google receives the app version and technical device data (no location; can be turned off in Settings).
Saved places, settings and the 60-day copy of forecasts used for the station check stay on the phone. The developer
receives no data. Contact: nixonode@gmail.com.
