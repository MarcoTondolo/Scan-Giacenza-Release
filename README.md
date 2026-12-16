# Giacenze – Guida all'uso

Con **Giacenze** controlli prezzo e disponibilità di un articolo scansionandone il codice a barre, e consulti il venduto per marca o per punto vendita.

**Cosa serve:** un telefono o tablet con Android 7.0 o successivo, una connessione internet e le credenziali RetailCloud della tua azienda.

## Indice

- [Installazione](#installazione)
- [Accesso](#accesso)
- [Scanner prodotti](#scanner-prodotti)
- [Venduto per marca](#venduto-per-marca)
- [Venduto per punto vendita](#venduto-per-punto-vendita)
- [Tema, aggiornamenti e uscita](#tema-aggiornamenti-e-uscita)
- [Messaggi di errore](#messaggi-di-errore)

## Installazione

1. Dal telefono, apri la [pagina dei download](https://github.com/MarcoTondolo/Scan-Giacenza-Release/releases) e scarica il file più recente, con nome che finisce in `.apk`.
2. Apri il file. Se Android lo chiede, autorizza il browser a installare app da origini sconosciute.
3. Avvia **Giacenze**.

## Accesso

<img src="docs/screenshots/01-login.png" alt="Schermata di accesso con i campi Username, Password e Azienda" width="280">

Inserisci **Username**, **Password** e codice **Azienda**, poi premi **Accedi**. Il codice azienda viene convertito in maiuscolo automaticamente; l'icona a forma di occhio mostra la password.

**L'accesso si fa una volta sola.** Al primo accesso riuscito le credenziali vengono salvate sul telefono, con la password cifrata: alle aperture successive l'app entra direttamente.

Le credenziali restano salvate finché non premi **Esci**. Dopo l'uscita vanno inserite di nuovo.

## Scanner prodotti

<img src="docs/screenshots/02-scanner-iniziale.png" alt="Scanner prima di concedere il permesso alla fotocamera" width="280"> <img src="docs/screenshots/03-scanner-articolo-trovato.png" alt="Scanner con articolo trovato, prezzo e saldo di magazzino" width="280">

*A sinistra, il primo avvio senza permesso fotocamera. A destra, un articolo trovato.*

### Cercare un articolo

- **Con la fotocamera:** premi **Consenti fotocamera** la prima volta, poi inquadra il codice. Dopo la lettura lo scanner va in pausa.
- **A mano:** scrivi il codice a barre o il codice articolo e premi la lente.
- **Dalle ricerche recenti:** tocca uno degli **Ultimi codici scansionati** (al massimo 10).

L'app legge i comuni codici a barre dei prodotti e i QR Code. Sul riquadro della fotocamera ci sono i pulsanti per la torcia e per mettere in pausa o riprendere la lettura.

### Leggere il risultato

La scheda mostra prezzo, codice articolo, codice EAN, descrizione e saldo di ogni magazzino. Il magazzino dell'operatore è sempre il primo. Se l'articolo ha più varianti, i menu **Taglia** e **Colore** (oppure **Variante**) aggiornano EAN, prezzo e saldi.

Il colore del saldo ne indica il livello:

| Colore | Saldo | Significato |
|---|---|---|
| Verde | Più di 5 | Disponibile |
| Arancione | Più di 0, fino a 5 | Scorta bassa |
| Rosso | 0 o negativo | Esaurito |

Premi **Nuova scansione** per ricominciare.

## Venduto per marca

<img src="docs/screenshots/04-venduto-per-marca.png" alt="Filtri del venduto per marca: periodo, magazzino e marca" width="280">

1. Apri la scheda **Venduto** e scegli **Per Marca**.
2. Imposta **Da data** e **A data**, oppure usa **Oggi**, **Ieri**, **Ultimi 7 gg** (oggi compreso) o **Questo mese**.
3. Controlla il **Magazzino**: è già compilato con quello dell'operatore, se previsto dall'account.
4. Scegli la **Marca** dall'elenco, filtrandolo per codice o descrizione, oppure digita direttamente il codice.
5. Premi **Cerca venduto**.

Il risultato contiene un riepilogo (quantità e valore, venduti e acquistati) e una scheda per ogni articolo. Alcuni dati possono mancare, se non sono disponibili. L'icona in alto a destra nei filtri ricarica l'elenco delle marche.

## Venduto per punto vendita

<img src="docs/screenshots/05-venduto-per-punto-vendita.png" alt="Filtro per data del venduto per punto vendita" width="280">

1. Nella scheda **Venduto** scegli **Per Punto Vendita**.
2. Seleziona una **Data**, oppure **Oggi** o **Ieri**.
3. Premi **Cerca venduto**.

Per ogni punto vendita vengono mostrati numero di scontrini, quantità e valore venduto, con il totale complessivo in alto. Questa vista riguarda un solo giorno alla volta.

## Tema, aggiornamenti e uscita

I comandi sono in alto a destra, in entrambe le schede.

### Tema

<img src="docs/screenshots/06-menu-tema.png" alt="Menu del tema con le opzioni Automatico, Chiaro e Scuro" width="280"> <img src="docs/screenshots/07-tema-chiaro.png" alt="Schermata del venduto con il tema chiaro" width="280">

*A sinistra, il menu del tema. A destra, l'app con il tema chiaro.*

Scegli tra **Automatico (sistema)**, **Chiaro** e **Scuro**. L'icona cambia in base alla scelta, che viene ricordata anche dopo l'uscita dall'account.

### Aggiornamenti

<img src="docs/screenshots/08-aggiornamento-disponibile.png" alt="Avviso di aggiornamento dalla versione 1.0 alla 1.0.7" width="280">

Quando esce una nuova versione compare un avviso con la versione installata, quella disponibile e le eventuali note.

- **Scarica ora** apre il download nel browser. Al termine apri il file per installare l'aggiornamento.
- **Più tardi** chiude l'avviso. Resta un'icona di download con un pallino, da cui riaprirlo.

### Uscita

<img src="docs/screenshots/09-conferma-logout.png" alt="Conferma del logout con il pulsante Esci in attesa" width="280">

Premi l'icona di uscita e conferma con **Esci**. Il pulsante si attiva dopo 10 secondi, per evitare uscite accidentali. Le credenziali salvate sul telefono vengono cancellate.

## Messaggi di errore

| Messaggio | Cosa fare |
|---|---|
| Credenziali o azienda non valide | Ricontrolla i tre campi, in particolare il codice azienda |
| Impossibile contattare il server | Verifica la connessione internet |
| Codice errato o non esistente | Ricontrolla il codice o digitalo a mano. Se è giusto, riprova più tardi: potrebbe essere un problema temporaneo del servizio |
| Sessione scaduta | Premi **Riaccedi**, conferma l'uscita ed effettua di nuovo l'accesso |
| Tempo scaduto nella risposta del server | Premi **Riprova**; per il venduto prova anche un periodo più breve |
| Nessun dato di vendita trovato | Verifica data, magazzino e marca |
