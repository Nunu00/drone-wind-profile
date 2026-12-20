# 🚁 Drone Wind Profile — 0–500 m AGL

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-38bdf8?style=flat-square&logo=github)
![PWA Ready](https://img.shields.io/badge/PWA-Ready-34d399?style=flat-square)
![Data](https://img.shields.io/badge/Data-Open--Meteo-0284c7?style=flat-square)
![Zero Dependencies](https://img.shields.io/badge/Zero%20Build-Single%20HTML-64748b?style=flat-square)

Web-app gratuita e senza pubblicità per consultare il **profilo verticale del vento tra 0 e 500 m AGL** (Above Ground Level) in tempo reale, pensata per piloti di droni.

### 🌐 Apri la Web-App
**👉 [https://nunu00.github.io/drone-wind-profile/](https://nunu00.github.io/drone-wind-profile/)**

---

## ✨ Funzionalità principali

- **Scelta libera del punto di volo**
  - Mappa interattiva **OpenStreetMap** (canvas puro, zero librerie esterne) con pan, zoom centrato sul cursore e selezione con un clic.
  - Ricerca per **città o località** (Open-Meteo Geocoding API).
  - Pulsante **La mia posizione** via GPS del browser.
  - Inserimento manuale di `Latitudine` / `Longitudine` e salvataggio automatico dell'ultimo punto in `localStorage`.
- **Profilo verticale 0–500 m AGL**
  - Quote calcolate su `10, 30, 50, 80, 120, 150, 200, 300, 400, 500 m AGL` combinando livelli near-surface (`10/80/120/180 m`) e livelli isobarici (`1000–800 hPa`) con interpolazione vettoriale `(u, v)`.
  - Profilo logaritmico sotto gli 80 m, interpolazione lineare sopra e stima delle raffiche in quota.
  - Calcolo del **wind shear** vettoriale tra `10 m` e la quota target scelta.
- **Valutazione volo e soglie drone**
  - Profili rapidi **Profilo Drone**: `Mini / <250g (28/38 km/h)`, `Air / Mavic (35/45 km/h)`, `Professionale (45/58 km/h)` o `Personalizzato`.
  - Semaforo istantaneo (`VOLO SICURO` / `ATTENZIONE` / `SCONSIGLIATO`) basato su vento alla quota target, raffiche e precipitazioni.
- **Previsioni su 3 giorni (24h per giorno)**
  - Selezione giorno (`Oggi`, `Domani`, `Dopodomani`) con fuso orario locale automatico (`timezone=auto`).
  - Slider orario `00:00–23:00` con modalità `Play`.
  - **Grafico profilo verticale**, **mappa Tempo × Quota (24h)** cliccabile e **tabella dettagliata** (`AGL`, `s.l.m.`, `km/h`, `m/s`, raffica stimata, direzione, shear e stato).
- **Tema chiaro / scuro** e layout responsive per smartphone e desktop.

---

## 🛰️ Modelli meteorologici supportati

| Modello | Risoluzione Open-Meteo | Note |
|---|---|---|
| **ICON-EU** *(default)* | `7 km` | Alta risoluzione su Europa; fallback automatico a `Best Match` fuori copertura |
| **Best Match (Auto)** | Variabile | Selezione automatica del miglior modello disponibile per la coordinata scelta |
| **ECMWF IFS** | `25 km` | Open Data ECMWF `0.25°`, copertura globale |
| **GFS** | `25 km` | Modello NOAA `0.25°`, copertura globale |

> Quando si seleziona un punto fuori dall'area coperta da un modello regionale (es. `ICON-EU` fuori dall'Europa), la web-app passa automaticamente a **Best Match (Auto)** mostrando un avviso.

---

## 📱 Installazione come app sul telefono (PWA)

- **Android (Chrome / Edge):** apri il link → menu `⋮` → **Aggiungi a schermata Home** (o **Installa app**).
- **iPhone (Safari):** apri il link → icona **Condividi** → **Aggiungi alla schermata Home**.

---

## 📁 Struttura della repository

```text
.
├── index.html       # Applicazione web completa (HTML + CSS + JS vanilla)
├── manifest.json    # Web App Manifest per l'installazione PWA
├── icon.svg         # Icona dell'app (512×512 SVG)
└── README.md        # Documentazione
```

---

## 🔗 Fonti dati e crediti

- Dati meteorologici e geocoding forniti da **[Open-Meteo](https://open-meteo.com/)**.
- Cartografia stradale © collaboratori **[OpenStreetMap](https://www.openstreetmap.org/copyright)**.

> [!NOTE]
> Questa applicazione è uno strumento di supporto informativo: prima di volare verifica sempre le condizioni reali sul posto, le normative ENAC/EASA vigenti e la presenza di zone proibite o temporanee (es. D-Flight in Italia).
