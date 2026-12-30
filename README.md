<p align="center">
  <img src="assets/neon-grid-logo.png" alt="NEON GRID SERIES" width="620" />
</p>

<h1 align="center">NEON GRID NEC ENDURANCE — Velocidrone Mod (v0.6.6)</h1>

<p align="center">
  <strong>Lingua / Language:</strong> <a href="#italiano">🇮🇹 Italiano</a> &nbsp;|&nbsp; <a href="#english">🇬🇧 English</a>
</p>

<p align="center">
  <a href="https://github.com/Cube-oo/neon-grid-nec-endurance/releases/latest">
    <img src="https://img.shields.io/badge/Download-v0.6.6%20ZIP-a6ff00?style=for-the-badge&logo=github&logoColor=000000" alt="Download v0.6.6 ZIP" />
  </a>
  <a href="#osd-map">
    <img src="https://img.shields.io/badge/OSD-Betaflight%20Style-00e0ff?style=for-the-badge" alt="Betaflight-Style OSD" />
  </a>
  <a href="#track-editor">
    <img src="https://img.shields.io/badge/Track%20Editor-11%20NEC%20Gates-c444ff?style=for-the-badge" alt="11 Dedicated NEC Gates" />
  </a>
  <a href="#spectator-mode">
    <img src="https://img.shields.io/badge/Spectator%20Regia-v0.6.7%20Preview-ff4458?style=for-the-badge" alt="Spectator Broadcast Mode v0.6.7" />
  </a>
</p>

> **Download diretto / Direct Download:** [`NEON_GRID_NEC_ENDURANCE_066.zip`](https://github.com/Cube-oo/neon-grid-nec-endurance/releases/download/v0.6.6/NEON_GRID_NEC_ENDURANCE_066.zip) — pagina delle versioni: [**Releases**](https://github.com/Cube-oo/neon-grid-nec-endurance/releases).

---

<a id="italiano"></a>
## 🇮🇹 Italiano

### 1. Installazione di JSGME e della Mod

![Flusso installazione JSGME](assets/jsgme-workflow.png)

#### A. Installare e configurare JSGME (solo la prima volta)
**JSGME** (*JoneSoft Generic Mod Enabler*) permette di attivare e disattivare la mod con un clic, facendo automaticamente il backup dei file originali di Velocidrone.

1. **Scarica JSGME** (se non lo hai già) e copia il file **`JSGME.exe`** nella cartella **`app`** di Velocidrone — la stessa cartella che contiene `velocidrone.exe` e `velocidrone_Data` (es. `...\Velocidrone\app\`).
2. **Avvia `JSGME.exe`** una prima volta.
3. Alla richiesta *"Enter the name of the folder where your mods will be stored"*, lascia il nome predefinito **`MODS`** e clicca **OK**: JSGME creerà automaticamente la cartella `Velocidrone\app\MODS\`.

#### B. Installare e attivare la Mod `066`
1. Scarica [`NEON_GRID_NEC_ENDURANCE_066.zip`](https://github.com/Cube-oo/neon-grid-nec-endurance/releases/download/v0.6.6/NEON_GRID_NEC_ENDURANCE_066.zip) dalla sezione [**Releases**](https://github.com/Cube-oo/neon-grid-nec-endurance/releases) ed estrailo dentro `Velocidrone\app\MODS\`.
   - Verifica che il percorso risultante sia `Velocidrone\app\MODS\NEON_GRID_NEC_ENDURANCE_066\velocidrone_Data\...` (evita doppie sottocartelle nidificate come `NEON_GRID_NEC_ENDURANCE_066\NEON_GRID_NEC_ENDURANCE_066\`).
2. Apri **`JSGME.exe`** (da `Velocidrone\app\`).
3. Nella colonna di sinistra (**Available Mods**), seleziona **`NEON_GRID_NEC_ENDURANCE_066`** e clicca il pulsante **`>`** per spostarla nella colonna di destra (**Activated Mods**).
4. Chiudi JSGME e avvia **Velocidrone** normalmente.

> [!TIP]
> **Come disattivare la mod o aggiornare Velocidrone in sicurezza:**
> - Per tornare al simulatore originale (o **prima** di installare un aggiornamento del launcher di Velocidrone), apri JSGME, seleziona `NEON_GRID_NEC_ENDURANCE_066` nella colonna di destra e clicca **`<`**.
> - Non attivare mai due versioni diverse della mod NEC contemporaneamente: disattiva sempre la versione precedente prima di attivare quella nuova.

#### C. Cosa cambia al primo avvio
- **Profilo isolato automatico**: al primo avvio la mod crea automaticamente la cartella dedicata `velocidrone_Data\NEC_UserData_U61`, lasciando intatti il profilo e il database originali di Velocidrone.
- **Modello dedicato**: nel selettore modelli trovi **`NEON GRID NEC`** (il modello originale di base rimane intatto).
- **Modalità Endurance & Multiplayer**: nel selettore tipo gara è disponibile l'opzione dedicata **Endurance**; in multiplayer la livrea/modello NEC è sincronizzata tra i piloti che usano la mod.

> [!NOTE]
> Al primissimo avvio con la mod attiva, essendo il profilo `NEC_UserData_U61` isolato, potrebbe essere necessario ripetere il login e la selezione della radio una sola volta.

---

### 2. Sistema DRS Boost & Strategia Endurance

![Grafico accumulo DRS e strategia Pitstop](assets/drs-endurance-chart.png)

```mermaid
flowchart LR
    START["🏁 Partenza Gara<br/>DRS = 0.0 s"] --> HS["Start Gate<br/>(Hole Shot 0 → 1)<br/>+0.0 s"]
    HS --> LAP["Giro Reale Completato<br/>+2.0 s DRS (max 60 s)"]
    LAP --> FIRE{"Tasto/Switch<br/>Fire = ON?"}
    FIRE -- "Sì (se > 0 s)" --> BOOST["⚡ DRS ATTIVO<br/>Audio + Edge Glow<br/>(3 beep sotto 1.0 s)"]
    BOOST --> FIRE
    FIRE -- "Rilasciato" --> SAVE["Secondi residui<br/>conservati"]
    SAVE --> LAP
    LAP --> EST{"Autonomia<br/>EST < 1.25 L?"}
    EST -- "Sì" --> BOX["⚠️ BOX THIS LAP<br/>Avviso lampeggiante"]
    BOX --> PIT["🔧 Pitstop 10 s<br/>Batteria 100% | PITS +1<br/>DRS intatto"]
    PIT --> LAP
```

#### Sistema DRS Boost
La mod integra un sistema **Boost stile DRS** gestito dal comando **`Fire`** (assegnabile a uno switch o pulsante della radio/tastiera nelle impostazioni di Velocidrone):

- **Attivazione on-demand**: il DRS è attivo finché il comando **`Fire`** resta su **ON** (a drone armato e con tempo disponibile). Appena lo rilasci, si disattiva immediatamente conservando i secondi residui.
- **Partenza a `0.0 s`**: a ogni inizio gara / `Race Restart` il serbatoio DRS parte da zero.
- **Accumulo per giro (`+2.0 s` / giro)**: ogni giro reale completato aggiunge **2 secondi** di DRS, fino a un massimo accumulabile di **`60.0 s`**.
- **Hole Shot escluso**: il primo passaggio sullo Start Gate (`lap 0 → 1`) avvia il Giro 1 ma **non** viene conteggiato come giro completato e **non** assegna secondi DRS.
- **Compatibilità Pitstop**: entrare ai box ricarica la batteria ma **mantiene intatti** i secondi DRS già accumulati.
- **Feedback periferico** *(disattivabile dal menu `F6`)*:
  - **Audio**: segnale acustico all'attivazione del DRS, *chime* al completamento del giro (`+2s`) e **3 beep rapidi** quando resta meno di `1.0 s` durante l'utilizzo.
  - **Edge Glow**: alone luminoso neon lime discreto lungo i bordi dello schermo mentre il DRS è attivo.

#### Pitstop (10 secondi) & Strategia Endurance
- **Ingresso ai box**: attraversando un **Battery Recharge Gate** in gara, si attiva un pitstop guidato di **10 secondi** con schermata countdown dedicata, ricarica completa della batteria e rientro in pista.
- **Contatore Pitstop (`PITS`)**: registra il numero di soste effettuate nella gara/sessione.
- **Stima giri residui (`EST X.XL`)**: calcolata automaticamente sulla media mobile del consumo batteria `%` degli ultimi 5 giri.
- **Avviso `BOX THIS LAP`**: compare lampeggiante al centro schermo quando l'autonomia residua scende sotto **`1.25` giri**, indicando la finestra ottimale per rientrare ai box.

---

<a id="osd-map"></a>
### 3. Mappa OSD stile Betaflight & Colonna HUD NEC

![Mappa interfaccia OSD Betaflight e HUD NEC](assets/osd-hud-layout.png)

#### OSD stile Betaflight (`[5]` `[6]` `[7]` `[8]` `[9]`)
La mod sostituisce l'OSD nativo di Velocidrone con un **OSD in stile Betaflight** (carattere monospace bianco con bordo nero), lasciando sempre accessibili i pulsanti `START`, `MENU` e il countdown di partenza. È possibile tornare in qualsiasi momento all'OSD standard premendo **`F7`**.

| Rif. | Zona schermo | Informazioni mostrate |
|---|---|---|
| **`5`** | **In alto al centro** | Timer gara/volo (`MM:SS.d`), `LAP`, posizione MP (`P1/6`), `BEST` lap e **Live Gate Delta** (`DELTA -0.32s` verde / `+0.18s` rosso aggiornato a ogni singolo gate rispetto al Best Lap) |
| **`6`** | **Centro schermo** | Avvisi contestuali: `DISARMED`, `BOX THIS LAP`, `LOW BATTERY`, `LAND NOW` (filtrati per evitare falsi allarmi istantanei), `>> DRS BOOST <<` (nessun mirino centrale) |
| **`7`** | **In basso a sinistra** | Icona batteria + voltaggio pacco e per cella (`15.4V (3.85V)`), percentuale d'uso **`USE 0–100%`**, corrente (`A`), consumo (`mAh`), autonomia stimata (`EST X.XL`), **`THR %`**, **`CRASHES`** e **`PITS`** |
| **`8`** | **In basso a destra** | Velocità in **`KM/H`**, modalità di volo (`AIR` / `HORZ` / `ANGL` / `3D`), craft e nome pilota (`NEON GRID // PILOTA`) |
| **`9`** | **Bordi schermo** | Alone periferico neon lime (**DRS Edge Glow**) attivo durante il DRS (disattivabile da `F6`) |

#### Colonna HUD NEC a Sinistra (`[1]` `[2]` `[3]` `[4]`)
Tutti i pannelli informativi NEC sono ordinati in colonna a sinistra con grafica coordinata all'OSD Betaflight e sono ridimensionabili tutti insieme (`50%–220%`):

1. **`[1]` `LAST 5 LAPS`**: elenco degli ultimi 5 giri reali completati con tempo e percentuale di batteria consumata in quel giro (`-X.X%`), affiancati da un'icona di stato:
   - 🟣 **Cerchietto viola**: miglior giro registrato (*Best Lap*)
   - 🟢 **Freccia verde verso l'alto**: giro migliorato rispetto al giro precedente
   - 🔴 **Freccia rossa verso il basso**: giro peggiorato rispetto al giro precedente
2. **`[2]` `DRS BOOST`**: barra orizzontale progressiva `0..60s` con tacche ogni `10s`, stato (`DRS ACTIVE` / `DRS READY` / `DRS 0.0s`), tempo residuo, flash `+2s DRS ACCUMULATED`, contatore `PITS` e pulsanti rapidi **`-`**, **`+`** e **`F6`**.
3. **`[3]` `BATT TELEMETRY [V]`**: grafico in tempo reale della tensione batteria nel tempo (curva live bianca con segmenti lime durante il DRS e tracce storiche dei pacchi precedenti). Comprimibile/espandibile con **`F8`**.
4. **`[4]` `MP GAPS & BATTLE`** *(visibile solo in Multiplayer con almeno 2 piloti)*:
   - Mostra posizione (`P2/6`) e distacco in secondi dal pilota immediatamente davanti (`▲`) e dietro (`▼`), calcolati live sugli intertempi ai checkpoint.
   - **Indicatore di duello (`< 1.0 s`)**: il riquadro si evidenzia automaticamente con **`DRS RANGE // ATTACK (<1.0s)`** (lime) se sei in scia al pilota davanti, oppure **`PRESSURE // DEFEND (<1.0s)`** (ambra/rosso) se il pilota dietro è sotto il secondo.

---

### 4. Pannello Rapido In-Game (`F6`) e Scorciatoie Tastiera
Premendo **`F6`** (o cliccando **`F6`** sulla barra DRS) si apre il **Quick OSD Menu**, dove puoi attivare/disattivare singolarmente ogni elemento con salvataggio automatico tra le sessioni:
- `OSD STYLE` (`BETAFLIGHT` / `STANDARD`) · `HUD SCALE` (`-` / `+` / `100%`)
- `LAST 5 LAPS` · `DRS BOOST BAR` · `BATTERY CHART` · `LIVE GATE DELTA` · `MP GAPS & BATTLE`
- `DRS AUDIO BEEPS` · `DRS EDGE GLOW` · `BOX THIS LAP WARN`

| Tasto | Funzione |
|---|---|
| **`F5`** | Attiva / disattiva **Modalità Regia Spettatore F1/DRL** *(v0.6.7 — utilizzabile anche in Solo come anteprima)* |
| **`F6`** | Apri / chiudi Pannello Rapido OSD *(o **Menu Regia** in modalità Spettatore)* |
| **`F7`** | Alterna OSD Betaflight ↔ OSD Standard Velocidrone |
| **`F8`** | Mostra / nascondi grafico `BATT TELEMETRY` |
| **`F9`** | Riduci dimensione HUD (`-10%`) |
| **`F10`** | Ingrandisci dimensione HUD (`+10%`) |
| **`F11`** | Ripristina dimensione HUD al `100%` |

---

<a id="track-editor"></a>
### 5. Oggetti NEC Dedicati nel Track Editor (11 Asset)

![Catalogo 11 oggetti dedicati NEC nel Track Editor](assets/nec-track-editor-catalog.png)

Nel **Track Editor → categoria `Gates`** (in fondo alla lista) sono disponibili **11 oggetti dedicati NEC** che lasciano intatti tutti i gate originali:

- **Gate & Bandiere NEON GRID SERIES** *(grafica dedicata fronte/retro + LED neon lime e viola)*:
  - `NEC_SLGate`, `NEC_SLWindow`, `NEC_SLTall1`, `NEC_SLTall2`, `NEC_SLTall3`, `NEC_SLDive`, `NEC_SLHurdle`, `NEC_SLFlag`, `NEC_SLFlagStatic`
- **`NEC_SLHurdleSPD`**: Hurdle speciale con logo **Speedy Pizza Drones** + NEON GRID SERIES.
- **`NEC_PitEntry`**: varco luminoso **viola** puramente visivo per segnalare l'ingresso in Pit Lane (**non** ricarica la batteria e **non** attiva il pitstop).

> [!IMPORTANT]
> Le piste salvate con i gate dedicati `NEC_*` richiedono che tutti i piloti della sessione abbiano installata questa mod per visualizzarli correttamente.

---

<a id="spectator-mode"></a>
### 6. Modalità Spettatore — Regia F1 / DRL *(Novità v0.6.7 — In fase di test)*

![Modalità Spettatore Regia F1/DRL NEON GRID NEC](assets/spectator-broadcast-mode.png)

La versione **`0.6.7`** introduce una vera interfaccia **Regia Broadcast in stile F1 / DRL** direttamente dentro Velocidrone, alimentata da sincronizzazione telemetria peer-to-peer sulla stanza **Photon** (senza server esterni né configurazioni aggiuntive):

- **Attivazione automatica + anteprima `F5`**: si attiva automaticamente quando entri in una stanza multiplayer come **Spettatore**, oppure può essere attivata/disattivata manualmente in qualsiasi momento con **`F5`** (anche in Solo per test e calibrazione layout).
- **Sincronizzazione telemetria di stanza (`CustomProperties`)**:
  - Ogni pilota con la `067` trasmette live voltaggio, cella, `USE %`, Ampere, `mAh`, `THR %`, `KM/H`, banca DRS + stato **`DRS ON`**, countdown Pitstop live (**`PIT 9s..1s`**), `PITS`, `EST X.XL`, `BOX`, `CRASHES`, `BEST LAP`, `LIVE DELTA` e `LAST 5 LAPS`.
  - **Throttling adattivo Photon**: frequenza automatica in base ai partecipanti (`1.0 Hz` fino a 8 piloti, `0.66 Hz` fino a 12, `0.5 Hz` oltre 12) + invio immediato su eventi chiave (`DRS ON/OFF`, `Pitstop`, `Giro completato`, `BOX`), evitando saturazione di rete.
  - **Fallback pulito per piloti vanilla**: chi vola senza mod compare comunque in classifica con i dati nativi (`Pos`, `Gap`, `Lap`, `KM/H`) e badge `NATIVE`.
- **Moduli dell'interfaccia Regia**:
  1. **Barra superiore `LIVE`**: nome stanza, cronometro gara, giro del leader, selettore camera rapido **`<` / `P# PILOTA` / `>`** e pulsante **`F6 REGIA MENU`**.
  2. **Timing Tower a sinistra**: classifica completa live della stanza con barre batteria/DRS, badge stato (`TRACK`, `DRS ON`, `BOX`, `PIT Xs`, `FIN`) e **Click-to-Focus** (clicca sulla riga di un pilota per agganciare subito la camera spettatore su di lui).
  3. **Battle Tracker & Eventi Race Control (in alto a destra)**: rilevamento automatico dei duelli ravvicinati (`< 1.2s`) con barra di prossimità e notifiche live (`PIT LANE`, `LOW RANGE`, `FASTEST LAP`).
  4. **Dock Telemetria in basso**: scheda dettagliata del pilota attualmente seguito con `KM/H`, barra `THR %`, `A`, batteria + **sparkline tensione live** (con segmenti lime durante il DRS), barra `DRS BOOST` e striscia **`LAST 5 LAPS`**.
  5. **Menu Regia (`F6`)**: attivazione/disattivazione singola di ogni blocco, modalità **`COMPACT TOWER`** (ideale per stanze 10–16 piloti), **`HUD SCALE`** e **`CLEAN FEED`** (1 clic per nascondere tutta la grafica in diretta/OBS).

---

### 7. Funzionalità in Lavorazione (Roadmap)
Le seguenti evoluzioni sono in sviluppo per le prossime release:

- ✅ **Modalità Spettatore con telemetria di stanza (Regia F1/DRL)** — *implementata in `v0.6.7`, attualmente in fase di test prima della pubblicazione della release.*
- 🔧 **Aggiornamento del modello 3D del drone NEC**: nuova geometria/estetica dedicata per il modello 3D NEON GRID NEC.
- 🔧 **Nuovi componenti per il Track Editor**: integrazione di ulteriori ostacoli, strutture e varchi dedicati NEC per la creazione dei tracciati.
- 🔧 **Pit-stop con cambio eliche (Tripala / Bipala)**: possibilità di effettuare il cambio eliche ai box durante la gara, con predisposizione dedicata per configurazioni **tripala** e **bipala**.

---
---

<a id="english"></a>
## 🇬🇧 English

### 1. Installing JSGME & Enabling the Mod

![JSGME Setup & Mod Activation Workflow](assets/jsgme-workflow.png)

#### A. Install and Set Up JSGME (First Time Only)
**JSGME** (*JoneSoft Generic Mod Enabler*) lets you enable and disable the mod with a single click while automatically backing up Velocidrone's stock files.

1. **Download JSGME** (if you don't already have it) and copy **`JSGME.exe`** into Velocidrone's **`app`** folder — the same directory containing `velocidrone.exe` and `velocidrone_Data` (e.g. `...\Velocidrone\app\`).
2. **Run `JSGME.exe`** once.
3. When prompted for the mods folder name, keep the default **`MODS`** and click **OK**: JSGME will automatically create `Velocidrone\app\MODS\`.

#### B. Install & Enable Mod `066`
1. Download [`NEON_GRID_NEC_ENDURANCE_066.zip`](https://github.com/Cube-oo/neon-grid-nec-endurance/releases/download/v0.6.6/NEON_GRID_NEC_ENDURANCE_066.zip) from [**Releases**](https://github.com/Cube-oo/neon-grid-nec-endurance/releases) and extract it into `Velocidrone\app\MODS\`.
   - Make sure the resulting path is `Velocidrone\app\MODS\NEON_GRID_NEC_ENDURANCE_066\velocidrone_Data\...` (avoid double-nested folders such as `NEON_GRID_NEC_ENDURANCE_066\NEON_GRID_NEC_ENDURANCE_066\`).
2. Open **`JSGME.exe`** (inside `Velocidrone\app\`).
3. In the left column (**Available Mods**), select **`NEON_GRID_NEC_ENDURANCE_066`** and click **`>`** to move it to the right column (**Activated Mods**).
4. Close JSGME and launch **Velocidrone** as usual.

> [!TIP]
> **Safely disabling the mod or updating Velocidrone:**
> - To revert to stock Velocidrone (or **before** running a Velocidrone launcher update), open JSGME, select `NEON_GRID_NEC_ENDURANCE_066` in the right column, and click **`<`**.
> - Never enable two versions of the NEC mod at the same time — always deactivate the older version first.

#### C. First Launch Notes
- **Automatic isolated profile**: on first launch, the mod automatically creates `velocidrone_Data\NEC_UserData_U61`, keeping your original Velocidrone profile and database completely untouched.
- **Dedicated model**: **`NEON GRID NEC`** is automatically registered in the model catalog (the stock base model remains untouched).
- **Endurance Mode & Multiplayer**: adds the **Endurance** option in the race type dropdown; in multiplayer, the NEC visual identity is synced across pilots running the mod.

> [!NOTE]
> Because `NEC_UserData_U61` is an isolated profile, you may need to log in and select your radio controller once on first launch.

---

### 2. DRS Boost System & Endurance Strategy

![DRS Accumulation & Endurance Pitstop Strategy Chart](assets/drs-endurance-chart.png)

```mermaid
flowchart LR
    START["🏁 Race Start<br/>DRS = 0.0 s"] --> HS["Start Gate<br/>(Hole Shot 0 → 1)<br/>+0.0 s"]
    HS --> LAP["Completed Real Lap<br/>+2.0 s DRS (max 60 s)"]
    LAP --> FIRE{"Fire Switch<br/>Held ON?"}
    FIRE -- "Yes (if > 0 s)" --> BOOST["⚡ DRS ACTIVE<br/>Audio + Edge Glow<br/>(3 beeps below 1.0 s)"]
    BOOST --> FIRE
    FIRE -- "Released" --> SAVE["Remaining seconds<br/>preserved"]
    SAVE --> LAP
    LAP --> EST{"Range<br/>EST < 1.25 L?"}
    EST -- "Yes" --> BOX["⚠️ BOX THIS LAP<br/>Blinking Alert"]
    BOX --> PIT["🔧 10s Pitstop<br/>Battery 100% | PITS +1<br/>DRS Preserved"]
    PIT --> LAP
```

#### DRS Boost System
The mod features a **DRS-style Boost** controlled via the **`Fire`** input (assignable to any radio switch/button or keyboard key in Velocidrone's controller settings):

- **On-demand activation**: DRS remains active while **`Fire`** is held **ON** (when armed and boost time is available). Releasing it immediately stops DRS and preserves your remaining seconds.
- **Starts at `0.0 s`**: at every race start / `Race Restart`, the DRS bank starts empty (`0.0 s`).
- **Lap accumulation (`+2.0 s` / lap)**: every completed real lap adds **2 seconds** to your DRS bank, up to a maximum cap of **`60.0 s`**.
- **Hole Shot excluded**: crossing the Start Gate on the opening run (`lap 0 → 1`) starts Lap 1 and does **not** count as a completed lap or award DRS seconds.
- **Pitstop friendly**: pitting recharges your battery while **preserving** your accumulated DRS seconds.
- **Peripheral feedback** *(toggleable in the `F6` menu)*:
  - **Audio cues**: crisp chirp when engaging DRS, chime on `+2s` lap gain, and **3 rapid low-reserve beeps** below `1.0 s` remaining while active.
  - **Edge Glow**: subtle pulsing neon lime glow along the screen edges while DRS is active.

#### Pitstop (10 Seconds) & Endurance Strategy
- **Pitstop sequence**: flying through a **Battery Recharge Gate** in a race triggers a 10-second pitstop with a dedicated countdown screen, full battery recharge, and automatic return to track.
- **Pitstop counter (`PITS`)**: tracks total pitstops taken during the race/session.
- **Estimated remaining laps (`EST X.XL`)**: calculated live from your rolling 5-lap average battery usage (`%`/lap).
- **`BOX THIS LAP` alert**: blinks amber at screen center when estimated remaining range drops below **`1.25` laps**, signaling the ideal pit window.

---

### 3. Betaflight-Style OSD & Left-Column HUD Map

![In-Flight Betaflight OSD & NEC Telemetry HUD Map](assets/osd-hud-layout.png)

#### Betaflight-Style OSD (`[5]` `[6]` `[7]` `[8]` `[9]`)
The mod non-destructively replaces Velocidrone's native OSD with a crisp **Betaflight-style OSD** (outlined monospace typography) while keeping `START`, `MENU`, and race countdown controls fully usable. Press **`F7`** anytime to switch between Betaflight OSD and standard Velocidrone OSD.

| Ref. | Screen Area | Displayed Data |
|---|---|---|
| **`5`** | **Top Center** | Race/flight timer (`MM:SS.d`), `LAP`, MP position (`P1/6`), `BEST` lap, and **Live Gate Delta** (`DELTA -0.32s` green / `+0.18s` red updated at every gate vs. your Best Lap) |
| **`6`** | **Center** | Contextual warnings: `DISARMED`, `BOX THIS LAP`, `LOW BATTERY`, `LAND NOW` (filtered to avoid brief false triggers), `>> DRS BOOST <<` (no center crosshair) |
| **`7`** | **Bottom Left** | Battery icon + pack & per-cell voltage (`15.4V (3.85V)`), battery usage **`USE 0–100%`**, live Amps (`A`), capacity used (`mAh`), estimated laps (`EST X.XL`), live **`THR %`**, **`CRASHES`**, and **`PITS`** |
| **`8`** | **Bottom Right** | Speed in **`KM/H`**, flight mode (`AIR` / `HORZ` / `ANGL` / `3D`), craft & pilot name (`NEON GRID // PILOT`) |
| **`9`** | **Screen Edges** | Peripheral neon lime **DRS Edge Glow** while DRS is active (toggleable via `F6`) |

#### Left-Column NEC Telemetry HUDs (`[1]` `[2]` `[3]` `[4]`)
All NEC HUD cards are stacked cleanly in a left column styled to match the Betaflight OSD, and scale together (`50%–220%`):

1. **`[1]` `LAST 5 LAPS`**: last 5 completed laps with lap time, battery `%` used per lap (`-X.X%`), and status icons:
   - 🟣 **Purple circle**: overall Best Lap recorded
   - 🟢 **Green up-arrow**: faster than the previous lap
   - 🔴 **Red down-arrow**: slower than the previous lap
2. **`[2]` `DRS BOOST`**: horizontal `0..60s` bar with `10s` tick marks, live status (`DRS ACTIVE` / `DRS READY` / `DRS 0.0s`), remaining seconds, `+2s DRS ACCUMULATED` flash, `PITS` count, and quick **`-`**, **`+`**, and **`F6`** buttons.
3. **`[3]` `BATT TELEMETRY [V]`**: live voltage-over-time graph (white live trace with neon lime segments during DRS usage and historical traces from previous packs). Toggleable with **`F8`**.
4. **`[4]` `MP GAPS & BATTLE`** *(shown in Multiplayer with 2+ pilots)*:
   - Live position (`P2/6`) and real-time checkpoint split gaps in seconds to the pilot ahead (`▲`) and behind (`▼`).
   - **Duel indicator (`< 1.0 s`)**: automatically highlights the card with **`DRS RANGE // ATTACK (<1.0s)`** (lime) when chasing within 1 second, or **`PRESSURE // DEFEND (<1.0s)`** (amber/red) when a rival is within 1 second behind you.

---

### 4. In-Game Quick Menu (`F6`) & Hotkeys
Press **`F6`** (or click **`F6`** on the DRS bar) to open the **Quick OSD Menu** and toggle individual modules on the fly (all settings persist automatically):
- `OSD STYLE` (`BETAFLIGHT` / `STANDARD`) · `HUD SCALE` (`-` / `+` / `100%`)
- `LAST 5 LAPS` · `DRS BOOST BAR` · `BATTERY CHART` · `LIVE GATE DELTA` · `MP GAPS & BATTLE`
- `DRS AUDIO BEEPS` · `DRS EDGE GLOW` · `BOX THIS LAP WARN`

| Key | Action |
|---|---|
| **`F5`** | Toggle **F1/DRL Spectator Broadcast Mode** *(v0.6.7 — also works in Solo as live preview)* |
| **`F6`** | Open / close Quick OSD Menu *(or **Regia Broadcast Menu** in Spectator Mode)* |
| **`F7`** | Toggle Betaflight OSD ↔ Standard Velocidrone OSD |
| **`F8`** | Show / hide `BATT TELEMETRY` chart |
| **`F9`** | Decrease HUD scale (`-10%`) |
| **`F10`** | Increase HUD scale (`+10%`) |
| **`F11`** | Reset HUD scale to `100%` |

---

### 5. Dedicated NEC Track Editor Assets (11 Objects)

![Dedicated NEC Track Editor Assets Catalog](assets/nec-track-editor-catalog.png)

In **Track Editor → `Gates` category** (at the bottom of the list), **11 dedicated NEC objects** are available without overwriting any stock gates:

- **NEON GRID SERIES Gates & Flags** *(custom UV-aligned front/back graphics + lime & purple neon LED emission)*:
  - `NEC_SLGate`, `NEC_SLWindow`, `NEC_SLTall1`, `NEC_SLTall2`, `NEC_SLTall3`, `NEC_SLDive`, `NEC_SLHurdle`, `NEC_SLFlag`, `NEC_SLFlagStatic`
- **`NEC_SLHurdleSPD`**: Special hurdle featuring the **Speedy Pizza Drones** + NEON GRID SERIES branding.
- **`NEC_PitEntry`**: Glowing **purple** visual-only Pit Lane entry portal (**does not** recharge the battery and **does not** trigger a pitstop).

> [!IMPORTANT]
> Tracks built using `NEC_*` objects require all pilots in the session to have this mod installed to display the custom gates.

---

### 6. Spectator Broadcast Mode — F1 / DRL Style *(New in v0.6.7 — In Testing)*

![NEON GRID NEC Spectator Broadcast UI](assets/spectator-broadcast-mode.png)

Version **`0.6.7`** adds a full **F1 / DRL-inspired Broadcast Spectator Overlay** directly inside Velocidrone, powered by zero-config peer-to-peer **Photon** room telemetry sync (no external servers required):

- **Auto-Activation + `F5` Live Toggle**: opens automatically when joining a multiplayer room as a **Spectator**, or can be toggled manually anytime with **`F5`** (even in Solo for testing and layout tuning).
- **Adaptive Photon Room Telemetry Sync (`CustomProperties`)**:
  - Every `067` pilot broadcasts live pack/cell voltage, `USE %`, Amps, `mAh`, `THR %`, `KM/H`, DRS bank + **`DRS ON`** state, live Pitstop countdown (**`PIT 9s..1s`**), `PITS`, `EST X.XL`, `BOX`, `CRASHES`, `BEST LAP`, `LIVE DELTA`, and `LAST 5 LAPS`.
  - **Adaptive Rate Throttling**: scales automatically with room size (`1.0 Hz` ≤ 8 players, `0.66 Hz` 9–12, `0.5 Hz` > 12) plus instant event-driven pushes (`DRS ON/OFF`, `Pitstop`, `Lap Complete`, `BOX`) to stay safely within Photon room limits.
  - **Graceful Fallback for Stock Clients**: vanilla pilots without the mod still appear in standings with native race stats (`Pos`, `Gap`, `Lap`, `KM/H`) and a `NATIVE` tag.
- **Broadcast Modules**:
  1. **Top `LIVE` Broadcast Bar**: room info, race clock, leader lap, quick camera switcher **`<` / `P# PILOT` / `>`**, and **`F6 REGIA MENU`** button.
  2. **Left Timing Tower**: full-room standings with live battery & DRS bars, status pills (`TRACK`, `DRS ON`, `BOX`, `PIT Xs`, `FIN`), and **Click-to-Focus** (click any pilot row to immediately lock the spectator camera onto that pilot).
  3. **Top-Right Battle Tracker & Race Control Toasts**: automatic detection of close on-track battles (`< 1.2s`) with proximity bar, plus live strategy/event notifications (`PIT LANE`, `LOW RANGE`, `FASTEST LAP`).
  4. **Bottom Focused-Pilot Telemetry Dock**: detailed live HUD for the currently viewed pilot — `KM/H`, `THR %` bar, `A`, battery + **live rolling voltage sparkline** (with neon lime DRS segments), `DRS BOOST` bar, and **`LAST 5 LAPS`** strip.
  5. **Broadcast Quick Menu (`F6`)**: toggle every module individually, switch to **`COMPACT TOWER`** (ideal for 10–16 pilot lobbies), adjust **`HUD SCALE`**, or trigger **`CLEAN FEED`** (1-click hide all overlays for OBS/streaming).

---

### 7. Planned Features (Roadmap)
The following features are in development for upcoming releases:

- ✅ **Spectator Mode with Full-Room Live Stats (F1/DRL Broadcast UI)** — *implemented in `v0.6.7`, currently in testing prior to public release.*
- 🔧 **Updated 3D NEC Drone Model**: refreshed dedicated 3D geometry and visuals for the NEON GRID NEC quad.
- 🔧 **New Track Editor Components**: additional dedicated NEC obstacles, structures, and gates for track builders.
- 🔧 **Pit-Stop Propeller Swap (Tri-Blade / Bi-Blade)**: ability to swap propellers during a pit-stop, with dedicated support for **tri-blade** and **bi-blade** configurations.
