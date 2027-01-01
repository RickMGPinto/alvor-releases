---
title: "Informativa sulla privacy di Alvor"
---

[Português](../) · [English](../en/) · [Español](../es/) · [Français](../fr/) · [Deutsch](../de/) · **Italiano** · [한국어](../ko/) · [日本語](../ja/) · [繁體中文](../zh-TW/)

# Informativa sulla privacy di Alvor

Ultimo aggiornamento: 28 dicembre 2026.

Alvor è un'app di widget per la schermata Home: mostra ora, meteo ed eventi del calendario. Non ha account, pubblicità né strumenti di analisi o tracciamento.

## Cosa resta solo sul tuo dispositivo

- Calendario: se concedi l'autorizzazione, Alvor legge gli eventi dei prossimi giorni per mostrarli nel widget. Gli eventi non lasciano mai il dispositivo.
- Musica in riproduzione (opzionale): se concedi l'accesso alle notifiche, Alvor chiede ad Android quale app è in riproduzione, titolo, artista e copertina per mostrarli nel widget con i controlli. Non legge, non riceve e non salva le tue notifiche, e nulla esce dal dispositivo.
- Impostazioni dei widget: temi, colori e opzioni restano solo sul dispositivo e non entrano nei backup sul cloud. Se vuoi, puoi salvare una copia su file nella cartella che preferisci; include la località scelta a mano, ma non eventi né calendari.
- Ultima posizione nota: posizione e nome della località restano sul dispositivo per permettere al widget di mostrare il meteo ad app chiusa.

## Cosa viene inviato e dove

Per mostrare le previsioni meteo, Alvor invia coordinate arrotondate a due decimali (circa 1 km) a questi servizi, anche quando la posizione è precisa:

- Open-Meteo (open-meteo.com): previsioni meteo e ricerca località. Riceve coordinate approssimative o il nome che hai digitato.
- MET Norway (api.met.no): previsioni di riserva se Open-Meteo non risponde. Riceve coordinate approssimative.
- IPMA (api.ipma.pt): allerte meteo in Portogallo. Non riceve nulla su di te: l'elenco delle allerte è pubblico e uguale per tutti.
- AEMET (aemet.es): allerte meteo in Spagna, solo se il meteo mostrato è di quella zona. Anche questo è un elenco pubblico uguale per tutti.
- INMET (apiprevmet3.inmet.gov.br): allerte meteo in Brasile, solo se il meteo mostrato è di quella zona. Anche questo è un elenco pubblico uguale per tutti.
- NWS (api.weather.gov) negli Stati Uniti, ECCC (api.weather.gc.ca) in Canada, DWD (maps.dwd.de) in Germania, GeoSphere Austria (warnungen.zamg.at) in Austria e MET Norway (api.met.no) in Norvegia: allerte meteo, solo se il meteo visualizzato è di quel paese. Ricevono coordinate approssimative, per rispondere solo con le allerte di quel luogo.
- GitHub (github.com): solo nella versione installata da GitHub, per cercare e scaricare gli aggiornamenti. Non riceve nulla su di te: l'elenco delle versioni è pubblico e uguale per tutti.

Alvor richiede la posizione e Android ti lascia scegliere tra precisa e approssimativa. Quella precisa serve a indovinare il nome esatto della località (con l'approssimativa Android sposta la posizione di 2–3 km); per le previsioni le coordinate sono sempre arrotondate come sopra. Alvor usa soprattutto la posizione che il telefono ha già. Se ne serve una più recente, la chiede ad Android, che può attivare il GPS per qualche secondo senza mai tenerlo acceso. Se preferisci, scegli una località a mano e l'app smetterà di usare la posizione del dispositivo.

Per mostrare il nome della località, Alvor usa il servizio di geocodifica integrato di Android, che può essere fornito da Google e riceve la posizione così come fornita da Android. Puoi anche fissare il nome mostrato sul widget.

Come in qualsiasi connessione internet, questi servizi vedono l'indirizzo IP del dispositivo. Alvor non invia alcun identificativo personale o del dispositivo.

## Cosa non facciamo

- Non vendiamo né condividiamo dati con terze parti per pubblicità.
- Non creiamo profili né conserviamo cronologie di posizione su server.
- Non abbiamo server propri: non viene salvato nulla dal nostro lato.

## Autorizzazioni

- Posizione (precisa o approssimativa, a tua scelta): per mostrare il meteo dove ti trovi e il nome giusto della località. Se rifiuti, scegli la località a mano.
- Calendario: per mostrare i tuoi eventi nel widget. Se rifiuti, il widget mostra solo ora e meteo.
- Accesso alle notifiche (opzionale): per il lettore musicale. Android comunica cosa è in riproduzione solo alle app con questo accesso. Alvor chiede ad Android di non consegnargli alcuna notifica. Se rifiuti, il widget non mostra il lettore.
- Sveglie esatte: per mantenere l'orologio del widget preciso al minuto. Se rifiuti, l'orologio può ritardare leggermente.
- Internet: per ottenere le previsioni. Senza connessione, le previsioni non appaiono.

## Cancellare i dati

Disinstallando l'app viene cancellato tutto ciò che ha salvato sul dispositivo. Puoi anche cancellare i dati in Impostazioni › App › Alvor › Spazio di archiviazione.

## Minori

Alvor non è destinato specificamente ai minori e non raccoglie dati personali di nessuno.

## Modifiche e contatti

Se questa informativa cambia, la nuova versione viene pubblicata qui con la data aggiornata.

Contatto: rickpintodev@gmail.com
