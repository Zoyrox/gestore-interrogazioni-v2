# 📚 Gestore Interrogazioni Scolastiche

Sistema professionale per la gestione delle interrogazioni scolastiche con estrazione casuale degli studenti.

## ✨ Novità v2.0 - Backend Unificato

**Il backend e il frontend sono ora uniti in un'unica applicazione!** 

Non serve più un servizio Flask separato per l'autenticazione. Tutto è gestito dal backend Node.js.

## 🚀 Deploy Rapido su Render.com

### 1. Crea il Database PostgreSQL

1. Vai su [Render Dashboard](https://dashboard.render.com/)
2. **New** → **PostgreSQL**
3. Nome: `gestore-interrogazioni-db`
4. Piano: Free
5. Copia la **Internal Connection URL**

### 2. Crea il Web Service (UNICO)

1. **New** → **Web Service**
2. Connetti il tuo repository GitHub
3. Configura:
   - **Name**: `gestore-interrogazioni`
   - **Runtime**: Node
   - **Build Command**: `cd backend && npm install`
   - **Start Command**: `cd backend && npm start`

4. **Environment Variables**:

```bash
# OBBLIGATORIE
DATABASE_URL=postgres://user:pass@host:5432/dbname  # URL del database
JWT_SECRET=una-chiave-super-segreta-lunga-e-casuale  # Per i token

# LOGIN TESTER (per accesso immediato)
TESTER_ENABLED=true
TESTER_USERNAME=tester
TESTER_PASSWORD=tester123

# Opzionali
NODE_ENV=production
```

5. Clicca **Create Web Service**

### 3. Inizializza il Database

Nel **Shell** del tuo servizio Render:

```bash
cd backend && npm run db:init
```

Oppure esegui manualmente lo schema SQL su PostgreSQL.

### 4. Accedi!

Apri l'URL del tuo servizio Render e usa:

- **Admin**: `tester` / `tester123`
- **Studente**: Inserisci il codice classe

---

## 🔐 Come Rimuovere il Login Tester

Quando vuoi rendere il sito definitivo e usare solo utenti reali:

### Metodo 1: Disabilitare (Consigliato)

Vai in **Environment Variables** su Render e aggiungi:

```bash
TESTER_ENABLED=false
```

Poi **Manual Deploy** → **Deploy latest commit**

### Metodo 2: Cambiare Password

```bash
TESTER_PASSWORD=nuova-password-sicura
```

### Metodo 3: Creare Admin Reale

1. Crea un utente admin nel database:

```sql
INSERT INTO users (username, password_hash, role) 
VALUES ('admin', '$2b$10$...hash...', 'admin');
```

Per generare l'hash:
```bash
node -e "console.log(require('bcrypt').hashSync('tua-password', 10))"
```

2. Poi rimuovi il tester:
```bash
TESTER_ENABLED=false
```

---

## 📁 Struttura Progetto

```
gestore-interrogazioni/
├── backend/
│   ├── server.js          # Backend + Frontend statico
│   └── package.json
├── frontend/              # File statici HTML/CSS/JS
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── database/
│   ├── schema.sql         # Schema PostgreSQL
│   └── init.js            # Script inizializzazione
└── README.md
```

---

## 👥 Sistema Ruoli

### Admin
- Gestisce classi, studenti, materie
- Programma interrogazioni
- Assegna capoclasse
- **Login**: Username/Password

### Capoclasse
- Estrae studenti casualmente
- Vede calendario classe
- Vede storico estrazioni
- **Login**: Username/Password

### Studente
- Vede solo calendario
- **Login**: Codice classe (6 caratteri)

---

## 🎨 Design Professionale

Il design è pensato per l'ambiente scolastico:
- **Colori**: Blu scuro elegante (#1E3A5F) con accenti oro (#C9A227)
- **Font**: Inter per leggibilità, Playfair Display per titoli
- **Interfaccia**: Pulita, moderna, professionale
- **Responsive**: Funziona su desktop, tablet e mobile

---

## 🛠️ Sviluppo Locale

```bash
# 1. Clona
git clone <repo>
cd gestore-interrogazioni

# 2. Database
createdb gestore_interrogazioni
psql gestore_interrogazioni < database/schema.sql

# 3. Backend
cd backend
cp .env.example .env
# Modifica .env con DATABASE_URL
npm install
npm run dev

# 4. Apri
# http://localhost:3000
```

---

## 📋 Variabili d'Ambiente

| Variabile | Descrizione | Default |
|-----------|-------------|---------|
| `DATABASE_URL` | URL PostgreSQL | **Richiesto** |
| `JWT_SECRET` | Chiave per token | **Richiesto** |
| `TESTER_ENABLED` | Abilita login tester | `true` |
| `TESTER_USERNAME` | Username tester | `tester` |
| `TESTER_PASSWORD` | Password tester | `tester123` |
| `NODE_ENV` | Ambiente | `development` |
| `PORT` | Porta server | `3000` |

---

## 🔒 Sicurezza

- ✅ Password hashate con bcrypt
- ✅ JWT con scadenza 8 ore
- ✅ Rate limiting (100 req/15min)
- ✅ Helmet headers
- ✅ CORS configurato
- ✅ SQL injection protetto

---

## 🐛 Troubleshooting

### "Database non connesso"
Verifica che `DATABASE_URL` sia corretto e che il database esista.

### "Token non valido"
Verifica che `JWT_SECRET` sia impostato e sia lungo almeno 32 caratteri.

### "Non riesco ad accedere come admin"
Usa il login tester: `tester` / `tester123`

### "Errore CORS"
Il backend serve il frontend, quindi CORS non dovrebbe essere un problema. Se persiste, verifica l'URL.

---

## 📄 Licenza

MIT License - Usa liberamente per la tua scuola!

---

**Creato con ❤️ per le scuole italiane**
