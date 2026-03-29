# 📟 Borsa di Milano — Tabellone LED Vintage

> Tabellone a LED rossi stile anni '90 per il monitoraggio dei titoli azionari di Euronext Milano.

![Anteprima](https://img.shields.io/badge/status-live-brightgreen) ![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-attivo-blue) ![License](https://img.shields.io/badge/license-MIT-yellow)

---

## 🖥️ Demo

👉 **[Apri il tabellone live](https://<TUO-USERNAME>.github.io/borsa-led-milano/)**

---

## 📈 Titoli monitorati

| Ticker | Società |
|--------|---------|
| `LDO`  | Leonardo S.p.A. |
| `ENI`  | Eni S.p.A. |
| `FCT`  | Fincantieri S.p.A. |
| `TIT`  | Telecom Italia S.p.A. |
| `PRY`  | Prysmian S.p.A. |

---

## ✨ Funzionalità

- **Estetica LED vintage anni '90** — font monospaziati, sfondo nero, rosso fuoco, effetto scanlines CRT
- **Semaforo orario di borsa** — verde (aperto), giallo (pre-apertura/asta), rosso (chiuso)
- **Orologio in tempo reale** sincronizzato sul fuso orario `Europe/Rome`
- **Ticker scorrevole** in alto con prezzi e variazioni
- **Mini grafici LED** per ogni titolo (trend intraday)
- **Banner lampeggiante** quando il mercato è chiuso
- **Responsive** — funziona su desktop e mobile

---

## 🕐 Orari di Borsa (Euronext Milano)

| Fase | Orario |
|------|--------|
| Pre-apertura | 09:00 – 09:15 |
| Mercato aperto | 09:15 – 17:30 |
| Asta di chiusura | 17:30 – 17:45 |
| Mercato chiuso | fuori orario + weekend |

---

## 🚀 Deploy su GitHub Pages

### 1. Crea il repository

```bash
git init
git add .
git commit -m "feat: tabellone LED Borsa Milano"
git branch -M main
git remote add origin https://github.com/<TUO-USERNAME>/borsa-led-milano.git
git push -u origin main
```

### 2. Attiva GitHub Pages

1. Vai su **Settings** → **Pages**
2. Seleziona **Source**: `Deploy from a branch`
3. Branch: `main` — Cartella: `/ (root)`
4. Clicca **Save**

Il sito sarà disponibile all'indirizzo:
```
https://<TUO-USERNAME>.github.io/borsa-led-milano/
```

---

## 🔌 Integrare dati reali (opzionale)

Attualmente i prezzi sono **simulati** con volatilità calibrata sui titoli reali. Per dati live puoi usare:

### Opzione A — Yahoo Finance (via proxy / backend)
```javascript
// I ticker Yahoo Finance per i titoli italiani:
// LDO.MI  ENI.MI  FCT.MI  TIT.MI  PRY.MI
const url = `https://query1.finance.yahoo.com/v8/finance/chart/LDO.MI`;
```
> ⚠️ Yahoo Finance blocca le richieste CORS dirette dal browser.  
> Serve un backend (es. Cloudflare Workers, Vercel Function) come proxy.

### Opzione B — Finnhub (gratuito con registrazione)
```javascript
const API_KEY = 'TUA_CHIAVE_FINNHUB';
const res = await fetch(`https://finnhub.io/api/v1/quote?symbol=LDO.MI&token=${API_KEY}`);
const data = await res.json();
// data.c = prezzo corrente, data.pc = chiusura precedente
```

### Opzione C — Alpha Vantage (gratuito, 25 req/giorno)
```javascript
const API_KEY = 'TUA_CHIAVE_ALPHAVANTAGE';
const res = await fetch(`https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=LDO.MI&apikey=${API_KEY}`);
```

---

## 🛠️ Struttura del progetto

```
borsa-led-milano/
├── index.html        # App completa (HTML + CSS + JS in un unico file)
├── README.md         # Questo file
└── .gitignore        # File da ignorare
```

---

## 📄 Licenza

MIT License — libero uso, modifica e distribuzione.

---

*Progetto creato per passione per i mercati finanziari e l'estetica retro-computing degli anni '90.*
