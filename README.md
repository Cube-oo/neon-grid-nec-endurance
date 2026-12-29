<p align="center">
  <img src="assets/neon-grid-logo.png" alt="NEON GRID SERIES" width="600" />
</p>

<h1 align="center">NEON GRID NEC ENDURANCE — Velocidrone Mod (v0.6.6)</h1>

<p align="center">
  <strong>Lingua / Language:</strong> <a href="#italiano">🇮🇹 Italiano</a> &nbsp;|&nbsp; <a href="#english">🇬🇧 English</a>
</p>

<p align="center">
  <a href="https://github.com/Cube-oo/neon-grid-nec-endurance/releases/latest">
    <img src="https://img.shields.io/badge/Download-v0.6.6%20ZIP-a6ff00?style=for-the-badge&logo=github&logoColor=000000" alt="Download v0.6.6 ZIP" />
  </a>
</p>

> **Download diretto / Direct Download:** [`NEON_GRID_NEC_ENDURANCE_066.zip`](https://github.com/Cube-oo/neon-grid-nec-endurance/releases/download/v0.6.6/NEON_GRID_NEC_ENDURANCE_066.zip) — vedi tutte le versioni nella pagina [**Releases**](https://github.com/Cube-oo/neon-grid-nec-endurance/releases).

---

<a id="italiano"></a>
## 🇮🇹 Italiano

### 1. Installazione di JSGME e della Mod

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

### 2. Sistema DRS Boost
La mod integra un sistema **Boost stile DRS** gestito dal comando **`Fire`** (assegnabile a uno switch o pulsante della radio/tastiera nelle impostazioni di Velocidrone):

- **Attivazione on-demand**: il DRS è attivo finché il comando **`Fire`** resta su **ON** (a drone armato e con tempo disponibile). Appena lo rilasci, si disattiva immediatamente conservando i secondi residui.
- **Partenza a `0.0 s`**: a ogni inizio gara / `Race Restart` il serbatoio DRS parte da zero.
- **Accumulo per giro (`+2.0 s` / giro)**: ogni giro reale completato aggiunge **2 secondi** di DRS, fino a un massimo accumulabile di **`60.0 s`**.
- **Hole Shot escluso**: il primo passaggio sullo Start Gate (`lap 0 → 1`) avvia il Giro 1 ma **non** viene conteggiato come giro completato e **non** assegna secondi DRS.
- **Compatibilità Pitstop**: entrare ai box ricarica la batteria ma **mantiene intatti** i secondi DRS già accumulati.
- **Feedback periferico** *(disattivabile dal menu `F6`)*:
  - **Audio**: segnale acustico all'attivazione del DRS, *chime* al completamento del giro (`+2s`) e **3 beep rapidi** quando resta meno di `1.0 s` durante l'utilizzo.
  - **Edge Glow**: alone luminoso neon lime discreto lungo i bordi dello schermo mentre il DRS è attivo.

---

### 3. Pitstop (10 secondi) & Strategia Endurance
- **Ingresso ai box**: attraversando un **Battery Recharge Gate** in gara, si attiva un pitstop guidato di **10 secondi** con schermata countdown dedicata, ricarica completa della batteria e rientro in pista.
- **Contatore Pitstop (`PITS`)**: registra il numero di soste effettuate nella gara/sessione.
- **Stima giri residui (`EST X.XL`)**: calcolata automaticamente sulla media mobile del consumo batteria `%` degli ultimi 5 giri.
- **Avviso `BOX THIS LAP`**: compare lampeggiante al centro schermo quando l'autonomia residua scende sotto **`1.25` giri**, indicando la finestra ottimale per rientrare ai box.

---

### 4. OSD stile Betaflight
La mod sostituisce l'OSD nativo di Velocidrone con un **OSD in stile Betaflight** (carattere monospace bianco con bordo nero), lasciando sempre accessibili i pulsanti `START`, `MENU` e il countdown di partenza. È possibile tornare in qualsiasi momento all'OSD standard premendo **`F7`**.

| Zona schermo | Informazioni mostrate |
|---|---|
| **In alto al centro** | Timer gara/volo (`MM:SS.d`), `LAP`, posizione MP (`P1/6`), `BEST` lap e **Live Gate Delta** (`DELTA -0.32s` verde / `+0.18s` rosso aggiornato a ogni singolo gate rispetto al Best Lap) |
| **Centro schermo** | Avvisi contestuali: `DISARMED`, `BOX THIS LAP`, `LOW BATTERY`, `LAND NOW` (filtrati per evitare falsi allarmi istantanei), `>> DRS BOOST <<` |
| **In basso a sinistra** | Icona batteria + voltaggio pacco e per cella (`16.5V (4.13V)`), percentuale d'uso **`USE 0–100%`**, corrente (`A`), consumo (`mAh`), autonomia stimata (`EST X.XL`), **`THR %`**, **`CRASHES`** e **`PITS`** |
| **In basso a destra** | Velocità in **`KM/H`**, modalità di volo (`AIR` / `HORZ` / `ANGL` / `3D`), craft e nome pilota (`NEON GRID // PILOTA`) |

---

### 5. Colonna HUD NEC a Sinistra
Tutti i pannelli informativi NEC sono ordinati in colonna a sinistra con grafica coordinata all'OSD Betaflight e sono ridimensionabili tutti insieme (`50%–220%`):

1. **`LAST 5 LAPS`**: elenco degli ultimi 5 giri reali completati con tempo e percentuale di batteria consumata in quel giro (`-X.X%`), affiancati da un'icona di stato:
   - 🟣 **Cerchietto viola**: miglior giro registrato (*Best Lap*)
   - 🟢 **Freccia verde verso l'alto**: giro migliorato rispetto al giro precedente
   - 🔴 **Freccia rossa verso il basso**: giro peggiorato rispetto al giro precedente
2. **`DRS BOOST`**: barra orizzontale progressiva `0..60s` con tacche ogni `10s`, stato (`DRS ACTIVE` / `DRS READY` / `DRS 0.0s`), tempo residuo, flash `+2s DRS ACCUMULATED`, contatore `PITS` e pulsanti rapidi **`-`**, **`+`** e **`F6`**.
3. **`BATT TELEMETRY [V]`**: grafico in tempo reale della tensione batteria nel tempo (curva live bianca con segmenti lime durante il DRS e tracce storiche dei pacchi precedenti). Comprimibile/espandibile con **`F8`**.
4. **`MP GAPS & BATTLE`** *(visibile solo in Multiplayer con almeno 2 piloti)*:
   - Mostra posizione (`P2/6`) e distacco in secondi dal pilota immediatamente davanti (`▲`) e dietro (`▼`), calcolati live sugli intertempi ai checkpoint.
   - **Indicatore di duello (`< 1.0 s`)**: il riquadro si evidenzia automaticamente con **`DRS RANGE // ATTACK (<1.0s)`** (lime) se sei in scia al pilota davanti, oppure **`PRESSURE // DEFEND (<1.0s)`** (ambra/rosso) se il pilota dietro è sotto il secondo.

---

### 6. Pannello Rapido In-Game (`F6`) e Scorciatoie Tastiera
Premendo **`F6`** (o cliccando **`F6`** sulla barra DRS) si apre il **Quick OSD Menu**, dove puoi attivare/disattivare singolarmente ogni elemento con salvataggio automatico tra le sessioni:
- `OSD STYLE` (`BETAFLIGHT` / `STANDARD`)
- `HUD SCALE` (`-` / `+` / `100%`)
- `LAST 5 LAPS`
- `DRS BOOST BAR`
- `BATTERY CHART`
- `LIVE GATE DELTA`
- `MP GAPS & BATTLE`
- `DRS AUDIO BEEPS`
- `DRS EDGE GLOW`
- `BOX THIS LAP WARN`

| Tasto | Funzione |
|---|---|
| **`F6`** | Apri / chiudi Pannello Rapido OSD |
| **`F7`** | Alterna OSD Betaflight ↔ OSD Standard Velocidrone |
| **`F8`** | Mostra / nascondi grafico `BATT TELEMETRY` |
| **`F9`** | Riduci dimensione HUD (`-10%`) |
| **`F10`** | Ingrandisci dimensione HUD (`+10%`) |
| **`F11`** | Ripristina dimensione HUD al `100%` |

---

### 7. Oggetti NEC Dedicati nel Track Editor
Nel **Track Editor → categoria `Gates`** (in fondo alla lista) sono disponibili **11 oggetti dedicati NEC** che lasciano intatti tutti i gate originali:

- **Gate & Bandiere NEON GRID SERIES** *(grafica dedicata fronte/retro + LED neon lime e viola)*:
  - `NEC_SLGate` — Gate standard
  - `NEC_SLWindow` — Window gate
  - `NEC_SLTall1`, `NEC_SLTall2`, `NEC_SLTall3` — Gate alti 1/2/3 livelli
  - `NEC_SLDive` — Dive gate orizzontale
  - `NEC_SLHurdle` — Hurdle NEON GRID SERIES
  - `NEC_SLFlag` / `NEC_SLFlagStatic` — Bandiera animata e statica
- **`NEC_SLHurdleSPD`**: Hurdle speciale con logo **Speedy Pizza Drones** + NEON GRID SERIES.
- **`NEC_PitEntry`**: varco luminoso **viola** puramente visivo per segnalare l'ingresso in Pit Lane (**non** ricarica la batteria e **non** attiva il pitstop).

> [!IMPORTANT]
> Le piste salvate con i gate dedicati `NEC_*` richiedono che tutti i piloti della sessione abbiano installata questa mod per visualizzarli correttamente.

---
---

<a id="english"></a>
## 🇬🇧 English

### 1. Installing JSGME & Enabling the Mod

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

### 2. DRS Boost System
The mod features a **DRS-style Boost** controlled via the **`Fire`** input (assignable to any radio switch/button or keyboard key in Velocidrone's controller settings):

- **On-demand activation**: DRS remains active while **`Fire`** is held **ON** (when armed and boost time is available). Releasing it immediately stops DRS and preserves your remaining seconds.
- **Starts at `0.0 s`**: at every race start / `Race Restart`, the DRS bank starts empty (`0.0 s`).
- **Lap accumulation (`+2.0 s` / lap)**: every completed real lap adds **2 seconds** to your DRS bank, up to a maximum cap of **`60.0 s`**.
- **Hole Shot excluded**: crossing the Start Gate on the opening run (`lap 0 → 1`) starts Lap 1 and does **not** count as a completed lap or award DRS seconds.
- **Pitstop friendly**: pitting recharges your battery while **preserving** your accumulated DRS seconds.
- **Peripheral feedback** *(toggleable in the `F6` menu)*:
  - **Audio cues**: crisp chirp when engaging DRS, chime on `+2s` lap gain, and **3 rapid low-reserve beeps** below `1.0 s` remaining while active.
  - **Edge Glow**: subtle pulsing neon lime glow along the screen edges while DRS is active.

---

### 3. Pitstop (10 Seconds) & Endurance Strategy
- **Pitstop sequence**: flying through a **Battery Recharge Gate** in a race triggers a 10-second pitstop with a dedicated countdown screen, full battery recharge, and automatic return to track.
- **Pitstop counter (`PITS`)**: tracks total pitstops taken during the race/session.
- **Estimated remaining laps (`EST X.XL`)**: calculated live from your rolling 5-lap average battery usage (`%`/lap).
- **`BOX THIS LAP` alert**: blinks amber at screen center when estimated remaining range drops below **`1.25` laps**, signaling the ideal pit window.

---

### 4. Betaflight-Style OSD
The mod non-destructively replaces Velocidrone's native OSD with a crisp **Betaflight-style OSD** (outlined monospace typography) while keeping `START`, `MENU`, and race countdown controls fully usable. Press **`F7`** anytime to switch between Betaflight OSD and standard Velocidrone OSD.

| Screen Area | Displayed Data |
|---|---|
| **Top Center** | Race/flight timer (`MM:SS.d`), `LAP`, MP position (`P1/6`), `BEST` lap, and **Live Gate Delta** (`DELTA -0.32s` green / `+0.18s` red updated at every gate vs. your Best Lap) |
| **Center** | Contextual warnings: `DISARMED`, `BOX THIS LAP`, `LOW BATTERY`, `LAND NOW` (filtered to avoid brief false triggers), `>> DRS BOOST <<` |
| **Bottom Left** | Battery icon + pack & per-cell voltage (`16.5V (4.13V)`), battery usage **`USE 0–100%`**, live Amps (`A`), capacity used (`mAh`), estimated laps (`EST X.XL`), live **`THR %`**, **`CRASHES`**, and **`PITS`** |
| **Bottom Right** | Speed in **`KM/H`**, flight mode (`AIR` / `HORZ` / `ANGL` / `3D`), craft & pilot name (`NEON GRID // PILOT`) |

---

### 5. Left-Column NEC Telemetry HUDs
All NEC HUD cards are stacked cleanly in a left column styled to match the Betaflight OSD, and scale together (`50%–220%`):

1. **`LAST 5 LAPS`**: last 5 completed laps with lap time, battery `%` used per lap (`-X.X%`), and status icons:
   - 🟣 **Purple circle**: overall Best Lap recorded
   - 🟢 **Green up-arrow**: faster than the previous lap
   - 🔴 **Red down-arrow**: slower than the previous lap
2. **`DRS BOOST`**: horizontal `0..60s` bar with `10s` tick marks, live status (`DRS ACTIVE` / `DRS READY` / `DRS 0.0s`), remaining seconds, `+2s DRS ACCUMULATED` flash, `PITS` count, and quick **`-`**, **`+`**, and **`F6`** buttons.
3. **`BATT TELEMETRY [V]`**: live voltage-over-time graph (white live trace with neon lime segments during DRS usage and historical traces from previous packs). Toggleable with **`F8`**.
4. **`MP GAPS & BATTLE`** *(shown in Multiplayer with 2+ pilots)*:
   - Live position (`P2/6`) and real-time checkpoint split gaps in seconds to the pilot ahead (`▲`) and behind (`▼`).
   - **Duel indicator (`< 1.0 s`)**: automatically highlights the card with **`DRS RANGE // ATTACK (<1.0s)`** (lime) when chasing within 1 second, or **`PRESSURE // DEFEND (<1.0s)`** (amber/red) when a rival is within 1 second behind you.

---

### 6. In-Game Quick Menu (`F6`) & Hotkeys
Press **`F6`** (or click **`F6`** on the DRS bar) to open the **Quick OSD Menu** and toggle individual modules on the fly (all settings persist automatically):
- `OSD STYLE` (`BETAFLIGHT` / `STANDARD`)
- `HUD SCALE` (`-` / `+` / `100%`)
- `LAST 5 LAPS`
- `DRS BOOST BAR`
- `BATTERY CHART`
- `LIVE GATE DELTA`
- `MP GAPS & BATTLE`
- `DRS AUDIO BEEPS`
- `DRS EDGE GLOW`
- `BOX THIS LAP WARN`

| Key | Action |
|---|---|
| **`F6`** | Open / close Quick OSD Menu |
| **`F7`** | Toggle Betaflight OSD ↔ Standard Velocidrone OSD |
| **`F8`** | Show / hide `BATT TELEMETRY` chart |
| **`F9`** | Decrease HUD scale (`-10%`) |
| **`F10`** | Increase HUD scale (`+10%`) |
| **`F11`** | Reset HUD scale to `100%` |

---

### 7. Dedicated NEC Track Editor Assets
In **Track Editor → `Gates` category** (at the bottom of the list), **11 dedicated NEC objects** are available without overwriting any stock gates:

- **NEON GRID SERIES Gates & Flags** *(custom UV-aligned front/back graphics + lime & purple neon LED emission)*:
  - `NEC_SLGate` — Standard gate
  - `NEC_SLWindow` — Window gate
  - `NEC_SLTall1`, `NEC_SLTall2`, `NEC_SLTall3` — 1/2/3-level tall gates
  - `NEC_SLDive` — Horizontal dive gate
  - `NEC_SLHurdle` — NEON GRID SERIES hurdle
  - `NEC_SLFlag` / `NEC_SLFlagStatic` — Animated and static flags
- **`NEC_SLHurdleSPD`**: Special hurdle featuring the **Speedy Pizza Drones** + NEON GRID SERIES branding.
- **`NEC_PitEntry`**: Glowing **purple** visual-only Pit Lane entry portal (**does not** recharge the battery and **does not** trigger a pitstop).

> [!IMPORTANT]
> Tracks built using `NEC_*` objects require all pilots in the session to have this mod installed to display the custom gates.
