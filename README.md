<div align="center">

![Backend Express — illustrazione editoriale](assets/portfolio-cover.svg)

# Backend Express · Biblioteca

**API REST Node.js ed Express per catalogo libri, account e prestiti, con PostgreSQL e JWT.**

![Node.js](https://img.shields.io/badge/Node.js-Backend-587A61?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-494C47?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-55798A?logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Stato-Progetto_dimostrativo-B18C62)

[**Case study nel portfolio**](https://ilmuratore.github.io/portfolio/projects/backend-express/) · [**Route**](routes) · [**Collezione Postman**](test_postman/collection.json)

</div>

## Panoramica

Backend Express è un progetto di **API REST per una biblioteca**. Gestisce account, libri, prestiti e importazione CSV, con la logica distribuita fra route, controller, servizi e modelli PostgreSQL.

L'obiettivo didattico è separare le responsabilità del backend e trattare autenticazione, validazione e accesso ai dati in componenti distinti.

> [!NOTE]
> La copertina è una rappresentazione concettuale, non uno screenshot. Questo repository è un progetto dimostrativo, non un servizio di biblioteca pronto per la produzione.

## Funzionalità

| Area | Funzioni presenti nel codice |
| --- | --- |
| **Account** | Registrazione/login e operazioni sugli utenti |
| **Autenticazione** | Token JWT, middleware `autenticato` e controllo `soloAdmin` |
| **Libri** | Creazione, elenco, ricerca, aggiornamento e cancellazione |
| **Prestiti** | Registrazione, consultazione e restituzione; associazione all'identità del token |
| **Importazione** | Upload CSV dei libri, con controlli sul formato e sui duplicati |
| **Middleware** | Validazione con express-validator, Helmet, rate limiting e gestione centralizzata degli errori |
| **Database** | Tabelle inizializzate all'avvio, tramite i modelli PostgreSQL |

Le autorizzazioni dipendono dall'endpoint: per esempio, la creazione e la cancellazione dei libri e l'importazione massiva richiedono privilegi amministrativi.

## Stack tecnico

**Node.js** · **Express 5** · **PostgreSQL** (`pg`) · **JWT** · **bcrypt** · **express-validator** · **Multer** · **Helmet**

## Architettura

```text
backend-express/
├── config/          # Connessione PostgreSQL
├── routes/          # Definizione degli endpoint
├── controller/      # Gestione richieste e risposte
├── services/        # Logica applicativa
├── models/          # Persistenza e inizializzazione tabelle
├── middleware/      # Auth, errori, upload, validazione, seeding
├── test_postman/    # Collection per chiamate HTTP manuali
├── .env.example     # Configurazione di esempio
└── index.js         # Bootstrap Express
```

**Flusso tipico:** request HTTP → route → middleware → controller → service → model → PostgreSQL.

## Avvio rapido

### Prerequisiti

- Node.js compatibile con le dipendenze del `package.json`
- PostgreSQL avviato localmente
- Un database PostgreSQL creato e accessibile all'utente configurato

### Installazione

```bash
git clone https://github.com/ilmuratore/backend-express.git
cd backend-express
npm install
```

Crea un file `.env` prendendo come riferimento `.env.example` e aggiorna i valori:

```dotenv
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=biblioteca
DB_USER=postgres
DB_PASSWORD=<password-locale>
ADMIN_EMAIL=<email-admin>
ADMIN_PASSWORD=<password-admin>
ADMIN_NOME=<nome>
ADMIN_COGNOME=<cognome>
JWT_SECRET=<segreto-casuale-robusto>
JWT_EXPIRES_IN=1h
NODE_ENV=development
```

> [!WARNING]
> I valori presenti nel file di esempio sono **solo segnaposto**. Genera un nuovo `JWT_SECRET` per ogni ambiente e non pubblicare `.env` con credenziali reali. Un server esposto pubblicamente richiede ulteriori misure di sicurezza.

### Esecuzione

```bash
npm start
```

Il bootstrap in `index.js` inizializza i modelli nell'ordine utenti → libri → prestiti, richiama il seeding dell'amministratore e avvia il server dopo il completamento di queste operazioni.

Verifica la raggiungibilità:

```http
GET http://localhost:3000/
```

## Endpoint principali

| Prefisso | Risorsa |
| --- | --- |
| `/api/utente` | Account e autenticazione |
| `/api/libri` | Catalogo libri |
| `/api/prestiti` | Prestiti e restituzione |
| `/api/import/importLibri` | Importazione CSV amministrativa (campo multipart `file`) |

Le route concrete e i metodi supportati sono definiti in `routes/`. La collezione in `test_postman/collection.json` offre esempi per le verifiche HTTP manuali.

## Stato e verifiche

- `package.json` dichiara uno script `test` segnaposto: **non è presente una suite automatizzata eseguibile tramite `npm test`**.
- Il repository include una collection Postman ma non riporta risultati end-to-end ripetibili contro un'istanza PostgreSQL.
- La connessione CORS è configurata per un frontend locale su `http://localhost:5173`: va rivista prima di un deployment.
- La documentazione non costituisce una garanzia di sicurezza o prestazioni in produzione.

## Autore e licenza

[Simone Iengo](https://github.com/ilmuratore) · [Portfolio](https://ilmuratore.github.io/portfolio/)

Il `package.json` dichiara la licenza **ISC**.
