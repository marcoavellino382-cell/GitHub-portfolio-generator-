# GitHub Portfolio Generator

Una semplice applicazione web client-side che genera istantaneamente una scheda riassuntiva di qualsiasi profilo GitHub utilizzando le **GitHub REST API v3**.

## Funzionalità
- **Ricerca profili in tempo reale:** recupera nome, avatar, biografia, numero di repository pubbliche, follower e seguiti.
- **Elenco repository:** mostra le ultime 6 repository pubbliche aggiornate, complete di descrizione, linguaggio principale e numero di stelle.
- **Zero configurazione:** sviluppata interamente in HTML, CSS e JavaScript vanilla, senza necessità di backend o token di autenticazione per le chiamate pubbliche.

## API Utilizzate
L'applicazione interroga direttamente gli endpoint ufficiali della [GitHub REST API](https://github.com):
- `GET /users/{username}` per i dettagli dell'account.
- `GET /users/{username}/repos` per l'elenco delle repository ordinate per ultimo aggiornamento.

## Come utilizzarlo
1. Clona la repository o scarica il file `index.html`.
2. Apri `index.html` direttamente in qualsiasi browser moderno (oppure visita la demo live su GitHub Pages).
3. Inserisci uno username GitHub nella barra di ricerca e clicca su **Genera**.

## Supporto
Per segnalazioni, domande o supporto sull'integrazione, apri una *Issue* in questa repository oppure scrivi all'indirizzo email indicato nel profilo.
