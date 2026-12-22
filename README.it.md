<p align="center">
  <img src="custom_components/comelit_man/brand/icon.png" alt="Icona di Comelit Man" width="128" height="128">
</p>

<h1 align="center">Comelit Man</h1>

<p align="center">
  <a href="README.md">English</a> · <strong>Italiano</strong>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=superkekko&repository=Comelit-intercom-HomeAssistant&category=integration"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Apri la tua istanza di Home Assistant e apri questo repository in HACS."></a>
</p>

Componente custom di Home Assistant per il videocitofono WiFi **Comelit 6701W / 6741W**. Comunica con il dispositivo tramite il protocollo TCP ICONA Bridge sulla tua rete locale: **nessun cloud necessario**.

> **Informazioni su questo fork.** Questo repository ([superkekko/Comelit-intercom-HomeAssistant](https://github.com/superkekko/Comelit-intercom-HomeAssistant)) è un fork di [mnestrud/comelit-man](https://github.com/mnestrud/comelit-man), a sua volta un fork di [antoiba86/hass-comelit-intercom-local](https://github.com/antoiba86/hass-comelit-intercom-local). La versione **1.5.2** corregge gli squilli persi e le istantanee nere dell'ultimo squillo, verificato su un 6741W reale (vedi [Cosa cambia in questo fork](#cosa-cambia-in-questo-fork)).

## Funzionalità

- **Apertura porta da remoto**: apri porte e cancelli da Home Assistant
- **Video live del citofono**: guarda lo stream della telecamera del posto esterno nelle dashboard di HA tramite RTSP locale + WebRTC
- **Audio bidirezionale**: ascolta l'ingresso e rispondi dalla card del campanello (il microfono richiede un'origine HTTPS, vedi [Audio bidirezionale](#audio-bidirezionale--microfono))
- **Eventi del campanello**: le automazioni partono su squillo, chiamata persa o porta aperta; il video in ingresso parte in modo passivo allo squillo senza rispondere (gli altri posti interni continuano a squillare finché non rispondi tu)
- **Card di risposta**: player WebRTC integrato che usa la segnalazione nativa di HA; funziona sull'URL locale e da remoto tramite Nabu Casa TURN
- **Istantanea dell'ultimo squillo**: entità immagine con il miglior JPEG dei primi secondi di video di ogni squillo (mai il primo fotogramma nero)
- **100% locale**: tutta la gestione delle chiamate resta sulla tua LAN; il cloud entra in gioco solo quando guardi da remoto

## Cosa cambia in questo fork

Modifiche della **1.5.2** rispetto alla 1.5.1 originale:

- **Lo squillo viene segnalato subito.** `event.*_doorbell` genera `ring` (e `binary_sensor.*_ringing` si attiva) nel momento in cui il citofono segnala la chiamata, invece che dopo l'avvio della sessione video passiva (~4 s). Gli squilli non si perdono più se il video non parte; i duplicati entro 5 s vengono soppressi.
- **Niente più "Last Ring Snapshot" nera.** Il primo fotogramma decodificato di una chiamata è completamente nero. Ora l'istantanea viene scelta tra i primi ~2,5 s di video in base a un punteggio di contrasto/luminosità, e i fotogrammi neri non vengono mai pubblicati durante il campionamento, quindi un'automazione che aspetta il cambio dell'immagine non scatta per un fotogramma nero.
- **Niente più perdita silenziosa della registrazione.** Dopo molte ore di inattività il citofono poteva smettere di inviare gli eventi di squillo anche se il collegamento TCP sembrava sano. Ora, quando è inattivo, la connessione e la registrazione CTPP vengono rinnovate ogni 15 minuti (saltato durante una chiamata o una sessione video), e le riconnessioni sono serializzate.

Dettagli completi in [CHANGELOG.md](CHANGELOG.md) (in inglese).

## Requisiti

- Comelit 6701W / 6741W (o dispositivo compatibile ICONA Bridge)
- Dispositivo raggiungibile sulla rete locale
- Home Assistant 2026.2.3 o successivo

## Dispositivi supportati

**Testati e funzionanti:**

| Dispositivo | Firmware | Note |
|-------------|----------|------|
| Comelit 6701W | 2.x | Tutte le funzioni: apertura porta, video, eventi del campanello |
| Comelit 6741W | n/d | Eventi di squillo, istantanea dell'ultimo squillo, video live, Rispondi (verificato con la 1.5.2 di questo fork) |

**Probabilmente compatibili (stesso protocollo ICONA Bridge):**

- Altri posti esterni video WiFi Comelit che usano il protocollo ICONA Bridge sulla porta 64100
- La compatibilità non è garantita per dispositivi con linee di firmware diverse

L'integrazione comunica tramite il **protocollo TCP ICONA Bridge** sulla porta 64100. Se il tuo dispositivo accetta connessioni TCP su quella porta e risponde ai messaggi UAUT/UCFG/CTPP, è probabilmente compatibile.

## Installazione

### HACS (consigliato)

1. Aggiungi questo repository come repository personalizzato in HACS (categoria: *Integrazione*), oppure usa il pulsante in cima a questa pagina
2. Installa **Comelit Man**
3. Riavvia Home Assistant

### Manuale

1. Copia la cartella `custom_components/comelit_man/` nella cartella `config/custom_components/` di HA
2. Riavvia Home Assistant

## Configurazione

1. Vai su **Impostazioni → Dispositivi e servizi → Aggiungi integrazione**
2. Cerca **Comelit Man**
3. Inserisci l'IP del dispositivo e inoltre:
   - la password del dispositivo (il token viene estratto automaticamente), oppure
   - un token esadecimale di 32 caratteri già estratto

**Crea un utente dedicato (consigliato).** Spunta *Create a dedicated user on the device* e Home Assistant creerà un proprio account sul citofono e genererà un proprio token, invece di riusare quello di un telefono. È importante: il citofono ammette un solo ascoltatore per identità, quindi condividere il token con l'app Comelit fa sì che i due si disconnettano a vicenda. Serve uno slot utente libero sul dispositivo (lo slot del monitor interno non viene mai toccato).

### Impostazioni delle notifiche

Dopo la configurazione, apri **Impostazioni → Dispositivi e servizi → Comelit Man → Configura**:

| Opzione | Predefinito | Descrizione |
|---------|-------------|-------------|
| Enable notifications | Attiva | Riceve gli eventi di squillo e di porta. Disattivala se ti servono solo video e controllo della porta, o per fare troubleshooting della connessione delle notifiche. |

La modifica di questa impostazione ricarica automaticamente l'integrazione.

## Limitazioni note

- **Una sola sessione video alla volta**: può essere attivo un solo stream video. Avviare una seconda sessione ferma la prima.
- **Sospensione del WiFi**: se non è attivo il DIP switch del WiFi sempre acceso del citofono, questo può disconnettersi dal WiFi quando è inattivo. Svegliarlo fisicamente (suona il campanello o premi un pulsante) prima di testare la connettività di rete. L'integrazione si riconnette automaticamente quando il dispositivo si risveglia. Per notifiche di squillo affidabili si consiglia di abilitare il WiFi sempre acceso.
- **Nessun cloud**: serve l'accesso diretto in LAN al dispositivo. L'accesso da remoto tramite VPN o reverse proxy è a tuo carico.
- **Porta RTSP fissa**: l'integrazione usa una porta RTSP fissa (8557). Se un altro processo usa quella porta all'avvio di HA, il feed video non funzionerà. Libera la porta 8557 o riassegna l'altro servizio.
- **Tempistica di apertura porta**: quando il video è attivo, premere il pulsante della porta apre la porta e poi ferma il video dopo 10 secondi. Corrisponde al comportamento dell'app Android.

## Entità

| Entità | Descrizione |
|--------|-------------|
| `button.comelit_intercom_<door_name>` | Premi per aprire una porta o un cancello (es. `button.comelit_intercom_actuator`) |
| `button.comelit_intercom_start_video_feed` | Avvia manualmente la chiamata video del citofono |
| `button.comelit_intercom_stop_video_feed` | Ferma la chiamata video attiva |
| `button.comelit_intercom_answer_doorbell` | Avvia l'audio bidirezionale su una chiamata in ingresso attiva |
| `camera.comelit_intercom_live_feed` | Stream video live dal posto esterno tramite RTSP locale |
| `camera.comelit_intercom_<name>` | Stream RTSP di ogni telecamera aggiuntiva configurata |
| `event.comelit_intercom_doorbell` | Genera gli eventi `ring`, `missed_call` e `door_opened` per le automazioni |
| `image.comelit_intercom_last_ring_snapshot` | Miglior JPEG dei primi secondi di video dell'ultimo squillo; il suo stato cambia quando viene acquisito un fotogramma utilizzabile |
| `lock.comelit_intercom_<door_name>` | Stesso relè del pulsante porta, con semantica di serratura per HomeKit/assistenti vocali |
| `binary_sensor.comelit_intercom_ringing` | Attivo per 30 s dopo uno squillo (usalo come trigger di automazione con `to: "on"`) |
| `binary_sensor.comelit_intercom_connectivity` | Diagnostica: stato della connessione |
| `sensor.comelit_intercom_last_ring` | Data e ora dell'ultimo squillo (sopravvive ai riavvii) |
| `sensor.comelit_intercom_ring_count` | Conteggio cumulativo degli squilli (sopravvive ai riavvii) |

I sistemi con più di un'origine di chiamata ottengono anche un'entità evento del campanello per ogni origine, creata la prima volta che quell'origine suona (una porta di piano compare come "Floor call"). Le porte sono esposte **sia** come pulsanti sia come serrature: i pulsanti mantengono il comportamento di stop del video dopo l'apertura e le automazioni esistenti; le serrature servono per HomeKit, assistenti vocali e la card lock.

`missed_call` viene generato quando la sessione video passiva di uno squillo termina senza che sia stato premuto il pulsante Rispondi (~2 minuti dopo lo squillo), oppure subito se il video in ingresso non riesce a partire.

## Card Lovelace

Due card personalizzate vengono registrate automaticamente all'avvio. Entrambe sono facoltative.

**Card telecamera del citofono**: istantanea con pulsante play in sovrimpressione; clicca per avviare il video, si ferma quando esci dalla pagina.

```yaml
type: custom:comelit-intercom-card
camera_entity: camera.comelit_intercom_live_feed
start_entity: button.comelit_intercom_start_video_feed  # opzionale
stop_entity: button.comelit_intercom_stop_video_feed
```

**Card di risposta del campanello**: una superficie di risposta completa con player WebRTC integrato. Video e audio dell'ingresso passano dalla segnalazione WebRTC nativa di HA (`camera/webrtc/*` sul websocket autenticato), quindi funziona allo stesso modo sull'URL locale e da remoto. La configurazione ICE, incluso Nabu Casa TURN se sei abbonato, arriva da HA.

```yaml
type: custom:comelit-doorbell-card
doorbell_entity: event.comelit_intercom_doorbell
camera_entity: camera.comelit_intercom_live_feed
answer_entity: button.comelit_intercom_answer_doorbell
stop_entity: button.comelit_intercom_stop_video_feed
door_entity: button.comelit_intercom_entrance_lock  # opzionale, un'entità button o lock
dismiss_after: 30  # opzionale, predefinito 30 s
```

Stati: **Inattiva** (miniatura + badge campanello) → **Squillo** (video live senza audio + Rispondi / Apri porta / Chiudi) → **Risposta** (video + audio dell'ingresso, indicatore microfono, riaggancia).

### Audio bidirezionale / microfono

I browser consentono l'acquisizione del microfono solo su un'origine sicura (HTTPS). È una regola di Chromium senza alternative, e vale anche dentro l'app companion. In pratica:

| Connessione | Vedi + senti | Parli |
|---|---|---|
| URL locale `http://` | ✅ | ❌ (la card mostra "mic needs HTTPS") |
| HTTPS (Nabu Casa da remoto, o TLS locale) | ✅ | ✅ (tocca l'indicatore del microfono dopo Rispondi) |

Premendo **Rispondi** si riattiva l'audio dell'ingresso, si dice al dispositivo di aprire il canale audio e, su HTTPS, si inizia a trasmettere il microfono. La latenza della risposta vocale è ben sotto il secondo.

## Esempi di automazione

Quando qualcuno suona il campanello, `event.comelit_intercom_doorbell` genera un evento `ring`. Il video parte automaticamente come spettatore **passivo**: la chiamata non viene risposta e gli altri posti interni continuano a squillare finché non premi Rispondi. Le sessioni video terminano da sole quando nessuno sta guardando. Usa le automazioni per inviare notifiche, aprire la porta o scattare istantanee.

**Notifica semplice:**

```yaml
alias: "Notifica allo squillo del campanello"
mode: single
triggers:
  - platform: state
    entity_id: event.comelit_intercom_doorbell
    to: "ring"
conditions: []
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Campanello"
      message: "Qualcuno è alla porta!"
```

**Notifica con un pulsante che apre la vista della telecamera:**

```yaml
alias: "Squillo con scorciatoia alla telecamera"
mode: single
triggers:
  - platform: state
    entity_id: event.comelit_intercom_doorbell
    to: "ring"
conditions: []
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Campanello"
      message: "Qualcuno è alla porta!"
      data:
        actions:
          - action: URI
            title: "Apri telecamera"
            uri: /lovelace/intercom
```

**Foto del visitatore in un messaggio Telegram (aspetta un fotogramma reale):**

L'entità immagine dell'istantanea si aggiorna un attimo dopo lo squillo, appena è stato acquisito un fotogramma non nero, quindi aspettala prima di inviare. Se non arriva nessun nuovo fotogramma, l'automazione ripiega su un avviso solo testuale.

```yaml
alias: "Campanello — Telegram con foto"
mode: single
triggers:
  - trigger: state
    entity_id: binary_sensor.comelit_intercom_ringing
    to: "on"
actions:
  - wait_for_trigger:
      - trigger: state
        entity_id: image.comelit_intercom_last_ring_snapshot
    timeout: "00:00:08"
    continue_on_timeout: true
  - choose:
      - conditions: "{{ wait.trigger is not none }}"
        sequence:
          - delay: "00:00:01.5"
          - action: image.snapshot
            target:
              entity_id: image.comelit_intercom_last_ring_snapshot
            data:
              filename: /media/tmp/doorbell_last.jpg
          - action: telegram_bot.send_photo
            data:
              file: /media/tmp/doorbell_last.jpg
              caption: "🔔 Qualcuno è alla porta"
    default:
      - action: telegram_bot.send_message
        data:
          message: "🔔 Qualcuno è alla porta (foto non disponibile)"
```

La cartella di destinazione deve essere autorizzata in `allowlist_external_dirs` / cartelle media di HA.

**Avvia il feed video allo squillo (facoltativo):**

```yaml
alias: "Squillo — notifica e avvio video"
mode: single
triggers:
  - platform: state
    entity_id: event.comelit_intercom_doorbell
    to: "ring"
conditions: []
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Campanello"
      message: "Qualcuno è alla porta!"
  - action: button.press
    target:
      entity_id: button.comelit_intercom_start_video_feed
```

## Come funziona

### Meccanismo di aggiornamento dei dati

L'integrazione usa un modello **push-first, poll-for-health** (gli eventi arrivano in push, il polling serve solo a controllare lo stato di salute):

| Meccanismo | Cosa fa | Frequenza |
|------------|---------|-----------|
| VIP event listener | Riceve gli eventi di squillo, chiamata persa e porta aperta come messaggi binari sul canale CTPP | Istantanea (il dispositivo invia) |
| FCM keepalive probe | Reinvia la registrazione push-info; il dispositivo risponde con un ACK, mantenendo viva la connessione TCP inattiva | Ogni 90 s |
| VIP registration refresh | Chiude e ristabilisce la connessione e la registrazione CTPP mentre è inattivo, così la consegna degli squilli sopravvive a lunghi periodi di inattività | Ogni 15 min (saltato durante le chiamate) |
| Health-check poll | Verifica che la connessione TCP sia ancora viva; se no, avvia una riconnessione | Ogni 30 s |
| TCP disconnect callback | Pianifica subito un controllo di salute quando il client rileva una caduta TCP | Istantanea (alla caduta) |

La disponibilità delle entità rispecchia la connettività del coordinator: tutte le entità diventano **non disponibili** se il dispositivo è irraggiungibile e si ripristinano da sole alla riconnessione.

### Protocollo

Il protocollo ICONA Bridge funziona su TCP puro sulla porta 64100. Ogni messaggio ha un header di 8 byte:

```
[0x00 0x06] [body_length LE16] [request_id LE16] [0x00 0x00]
```

Operazioni principali:

- **Autenticazione**: apri il canale UAUT → invia una richiesta di accesso JSON con il token → atteso codice 200
- **Configurazione**: apri il canale UCFG → richiedi la configurazione → analizza porte, telecamere, indirizzi
- **Eventi VIP**: canale CTPP persistente con messaggi binari per squillo, porta aperta e ACK di rinnovo; sostituisce il PUSH basato su FCM per una consegna locale affidabile degli eventi
- **Apertura porta (video attivo)**: singolo messaggio `0x1840/0x000D` sul canale CTPP del video già aperto, verificato con PCAP da una cattura del traffico locale dell'app Android
- **Apertura porta (VIP listener attivo, senza video)**: riusa il canale CTPP aperto e invia direttamente apri + conferma, senza overhead di inizializzazione (~30 ms)
- **Apertura porta (notifiche disattivate)**: apri un canale CTPP temporaneo → inizializzazione completa → sequenza binaria in 6 passaggi → chiudi
- **Canale push**: registra il token FCM; usato anche come sonda keepalive ogni 90 s, in cui il dispositivo risponde con un ACK JSON, evitando falsi cicli di riconnessione

Il riferimento completo del formato (framing, canali, eventi CTPP, sequenze di chiamata, trasporto media, audio e percorso WebRTC di Home Assistant) è in **[docs/PROTOCOL.md](docs/PROTOCOL.md)** (in inglese).

## Risoluzione dei problemi

### Abilita il log di debug

Aggiungi a `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.comelit_man: debug
```

Poi riavvia HA. I log di debug includono eventi di connessione TCP, apertura dei canali, sonde keepalive, eventi VIP e il ciclo di vita della sessione video.

### Problemi comuni

**"Cannot connect" durante la configurazione**

- Verifica che il dispositivo sia sveglio (fai un ping, o interagisci fisicamente con esso)
- Controlla l'indirizzo IP e che la porta 64100 sia raggiungibile (`telnet <ip> 64100`)
- Controlla che il firewall del router non blocchi il traffico LAN locale

**Autenticazione fallita**

- Se usi una password, verifica che coincida con quella dell'interfaccia web del dispositivo (predefinita: `comelit`)
- Estrai di nuovo il token dall'interfaccia web: `http://<device-ip>:8080`
- Dopo un aggiornamento del firmware il token può cambiare: elimina e riaggiungi l'integrazione

**Il video non parte**

- Assicurati che nessun'altra app stia usando l'ICONA Bridge (il dispositivo accetta un solo client TCP alla volta)
- Controlla nei log di HA gli errori di negoziazione CTPP
- Conflitto sulla porta 8557: verifica se un altro processo la sta usando (`netstat -an | grep 8557`)

**Gli eventi del campanello non vengono generati**

- Abilita le notifiche in **Impostazioni → Dispositivi e servizi → Comelit Man → Configura**
- Il VIP listener richiede un canale CTPP attivo; cerca nei log "Failed to start VIP event listener"

**Le entità risultano non disponibili**

- L'integrazione si sta riconnettendo al dispositivo; attendi 30–60 s
- Se resta non disponibile, controlla che il dispositivo sia in rete e guarda i log di debug per errori di riconnessione

## Rimozione dell'integrazione

1. Vai su **Impostazioni → Dispositivi e servizi**
2. Trova **Comelit Man** e aprilo
3. Clicca il menu a tre puntini → **Elimina**
4. Conferma l'eliminazione
5. Riavvia Home Assistant

L'integrazione non salva alcuno stato fuori dalla config entry, quindi non serve nessuna pulizia manuale. La registrazione del canale push sul dispositivo decade da sola quando smettono le sonde keepalive.

## Changelog

Storico completo: [CHANGELOG.md](CHANGELOG.md) (in inglese). Novità recenti:

### 1.5.2

- **L'evento di squillo parte subito**: non è più legato all'avvio del video passivo; duplicati entro 5 s soppressi
- **Last Ring Snapshot non più nera**: il miglior fotogramma viene scelto tra i primi ~2,5 s di video
- **Squilli persi dopo lunga inattività risolti**: rinnovo della registrazione VIP ogni 15 min da inattivo; riconnessioni serializzate

### 1.5.0

- **Utente dedicato sul dispositivo**: opzionale durante la configurazione, l'integrazione crea un proprio account sul citofono e genera un proprio token, così Home Assistant e l'app Comelit non si disconnettono più a vicenda su un'identità condivisa
- **Entità lock, sensori di squillo, entità campanello per chiamante**: le porte sono anche serrature (HomeKit/voce), i sensori di ultimo squillo e conteggio vengono ripristinati dopo i riavvii, e ogni origine di chiamata ha la propria entità evento
- **Supporto dispositivi più ampio**: indirizzi numerici di condominio, prefissi omessi in kit-mode, tag di origine chiamata di piano
- **Estrazione automatica del token corretta**: la scansione del backup trovava `facerecognitionusers.cfg` invece di `users.cfg`, rompendo la configurazione con il campo token vuoto

### 1.4.0

- **Audio bidirezionale validato end to end**: risposta vocale dalla card del campanello all'altoparlante dell'ingresso, con TX del microfono allineato al trasporto, ri-suddivisione a 20 ms e conversione PCMU→PCMA
- **La card del campanello è una stazione di risposta completa**: player WebRTC integrato sulla segnalazione nativa di HA; funziona in locale e da remoto (Nabu Casa TURN); microfono su origini HTTPS
- **Gli squilli durante una chiamata attiva generano eventi; rilevamento reale delle chiamate perse; il video termina quando nessuno guarda**

### 1.2.0 e precedenti

- 1.2.0: il video in ingresso parte da solo allo squillo; il mittente audio è collegato al flusso di risposta
- 1.1.x: risposta alle chiamate in ingresso, tipo di evento standard `ring`, basi per il backchannel go2rtc
- 1.0.x: prima versione stabile; rafforzamento quality-scale, tipizzazione stretta, copertura test
- 0.1.4: **breaking**, gli ID delle entità derivano dal titolo dell'integrazione (vedi [CHANGELOG.md](CHANGELOG.md#014) se aggiorni da una versione precedente alla 1.0)

## Ringraziamenti

Questo progetto si basa sul lavoro di:

- [mnestrud/comelit-man](https://github.com/mnestrud/comelit-man): l'integrazione su cui è basato questo fork
- [antoiba86/hass-comelit-intercom-local](https://github.com/antoiba86/hass-comelit-intercom-local) di antoiba86: l'integrazione originale

Conoscenze sul protocollo derivate da lavori di reverse engineering della community:

- [ha-component-comelit-intercom](https://github.com/nicolas-fricke/ha-component-comelit-intercom) di Nicolas Fricke
- [comelit-client](https://github.com/madchicken/comelit-client) di Pierpaolo Follia
- [Analisi del protocollo](https://grdw.nl/2023/01/28/my-intercom-part-1.html) di grdw

## Licenza

Apache 2.0, vedi [LICENSE](LICENSE). Il copyright originale e le attribuzioni dei progetti upstream sono mantenuti.
