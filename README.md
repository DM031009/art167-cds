# Sovraccarico+ | Art. 167 C.d.S.

Web app per il calcolo del sovraccarico dei veicoli secondo l’art. 167 del Codice della Strada (prontuario § 167.A – 167.F). È pensata per l’uso da smartphone e sta tutta in un unico file HTML.

## Funzionalità

- **Tipologie di veicolo:** isolato oltre 10 t, isolato fino a 10 t, complesso veicolare (autotreno o autoarticolato).
- **Calcolatore del complesso:** determina la massa ammissibile a partire dai dati del documento di circolazione.
- **Tolleranza per fonte di prova:** pesa statica 5%, pesa dinamica 10%, documenti (DDT) 5%.
- **Franchigia per alimentazione alternativa con ESC:** metano, GPL, elettrica o ibrida.
- **Riepilogo del calcolo:** massa di riferimento, massa corretta ed eccedenza.
- **Sanzioni:** pagamento entro 5 giorni, PMR, oltre 60 giorni, limiti edittali e punti patente.
- **Avvisi operativi:** livello di gravità (§ 167.F), intimazione a ridurre il carico, pagamento diretto o fermo.
- **Testo del verbale precompilato**, modificabile e copiabile negli appunti.

## Come si usa

1. Scegli il tipo di veicolo, la categoria internazionale e la fonte di prova.
2. Inserisci in chilogrammi la massa consentita (F.2) e la massa pesata.
3. Se vuoi, compila i dettagli opzionali per il verbale.
4. Controlla l’esito e copia la scheda o il solo verbale.

Il pulsante **Test §167** carica un esempio (27 t consentite, 31 t pesate). Il pulsante **Azzera** svuota i campi delle masse e i dettagli testuali.

## Avvio

Apri `index.html` nel browser. Serve una connessione a Internet, perché la grafica usa Tailwind CSS caricato da CDN.

### Pubblicazione con GitHub Pages

1. Carica `index.html`, `README.md` e `LICENSE` nel repository.
2. Vai in **Settings → Pages**.
3. In **Source** scegli **Deploy from a branch**, poi il ramo `main` e la cartella `/ (root)`.

## Privacy

I calcoli avvengono nel browser. L’app non invia né salva i dati inseriti. Il browser contatta solo il CDN di Tailwind per scaricare la libreria grafica.

## Avvertenza

Strumento di ausilio, non ufficiale. Importi, soglie, codici e testi sono scritti nel codice e non si aggiornano da soli: verificali sempre sulla normativa e sul prontuario in vigore prima di usarli in un verbale.

## Licenza

Distribuito con licenza MIT. Vedi il file [LICENSE](LICENSE).
