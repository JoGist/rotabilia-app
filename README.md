<p align="center">
  <img src="https://rotabilia.eu/static/icone/icona-192.png" width="96" height="96" alt="Rotabilia">
</p>

<h1 align="center">Rotabilia per Android</h1>

<p align="center">
  Il catalogo del fermodellista, il tuo deposito e le composizioni reali dei treni, anche dal telefono.<br>
  <a href="https://rotabilia.eu"><b>rotabilia.eu</b></a> · <a href="https://rotabilia.eu/app">Pagina dell'app</a> · <a href="https://github.com/JoGist/rotabilia-app/releases/latest">Ultima versione</a>
</p>

---

Questo repository contiene **solo le versioni pubblicate dell'app Android** (file `.apk`), create automaticamente
a ogni aggiornamento. Il codice sorgente non è pubblico.

> **Versione beta.** L'app è in prova: può avere difetti e cambiare spesso. Le segnalazioni sono benvenute.

## Cosa fa

- **Catalogo**: decine di migliaia di modelli ferroviari di tutti i produttori, con foto, dati tecnici, simboli e
  versioni. Funziona anche **offline**.
- **Scanner**: inquadra il codice a barre o l'etichetta della scatola e il modello viene riconosciuto e aggiunto.
- **Il tuo deposito**: la collezione con quantità, indirizzi DCC, decoder, note e preferiti. È **privata**: la vedi
  solo tu.
- **Composizioni**: i treni reali, carrozza per carrozza, e quali modelli servono per riprodurli. Scopri in quali
  composizioni puoi usare i rotabili che hai già.
- **Desideri e borsa scambio**: segna i modelli che cerchi e ricevi un avviso quando qualcuno li mette in vendita.
  Nessun pagamento passa da Rotabilia.
- **Eventi**: fiere e borse scambio di modellismo, con «Parteciperò» e i promemoria.
- **Amici e messaggi**, notifiche, sondaggi sui modelli da produrre.
- **10 lingue**: italiano, inglese, francese, spagnolo, tedesco, olandese, sloveno, croato, polacco, ungherese, ceco.

## Installazione

1. Apri dal telefono la pagina dell'[**ultima versione**](https://github.com/JoGist/rotabilia-app/releases/latest)
   (oppure [rotabilia.eu/app](https://rotabilia.eu/app)) e scarica il file `rotabilia-….apk` in fondo, sotto *Assets*.
2. Apri il file scaricato. La prima volta Android chiede di **consentire l'installazione da questa fonte** (il browser
   o il gestore file): consentila e torna indietro.
3. Premi **Installa**.

**Requisiti:** Android 8.0 o successivo.

**Aggiornamenti:** l'app controlla da sola se c'è una versione nuova e la propone. Ogni versione è firmata con la
stessa chiave, quindi si installa sopra la precedente senza perdere i dati.

### Verificare che il file sia originale

Le versioni ufficiali sono firmate con un certificato con questa impronta **SHA-256**:

```
A5:E6:82:D7:73:3D:D8:38:30:A2:43:0C:FB:B4:46:25:86:81:4F:6F:A7:14:CF:FC:3B:12:40:09:21:A2:A0:A1
```

Puoi controllarla con `apksigner verify --print-certs rotabilia-….apk` (Android SDK). Scarica l'app solo da qui o da
rotabilia.eu.

## iPhone e iPad

L'app per iOS arriverà sull'App Store. Intanto, da Safari, puoi aggiungere [rotabilia.eu](https://rotabilia.eu) alla
schermata Home: menu Condividi → «Aggiungi alla schermata Home».

## Assistenza e segnalazioni

- **Problemi con l'app:** apri una [segnalazione (Issue)](https://github.com/JoGist/rotabilia-app/issues) indicando
  la versione dell'app, il modello del telefono e cosa è successo. Gli errori imprevisti dell'app vengono anche
  segnalati in automatico, senza dati personali.
- **Dati del catalogo sbagliati:** usa «Completa o correggi i dati» nella scheda dell'articolo, nell'app o sul sito.

## Privacy e condizioni

- [Informativa sulla privacy](https://rotabilia.eu/privacy)
- [Termini di utilizzo](https://rotabilia.eu/termini)
- [Regole della comunità](https://rotabilia.eu/regole)

## Licenza

L'app è **gratuita** ma non è software libero: vedi [LICENSE](LICENSE). I nomi e i marchi dei produttori di modelli
appartengono ai rispettivi titolari e sono usati solo per identificare i prodotti.

---

## English

**Rotabilia** is a catalogue of model railway items, a private collection manager and a database of real train
compositions. This repository only hosts the **Android app releases** (`.apk`); the source code is not public.

- **Download:** [latest release](https://github.com/JoGist/rotabilia-app/releases/latest) → `rotabilia-….apk`
  under *Assets*. Allow installation from this source when Android asks. Requires Android 8.0+.
- **Updates:** the app checks for new versions by itself; all releases are signed with the same key (SHA-256
  fingerprint above).
- **Issues:** please use [GitHub Issues](https://github.com/JoGist/rotabilia-app/issues).
- **License:** free of charge, all rights reserved — see [LICENSE](LICENSE).
