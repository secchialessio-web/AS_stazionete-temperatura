# Classroom Climate

Termometro d'aula con **ESP32** e sensore **DS18B20**. L'ESP32 ospita una pagina web che mostra la temperatura in tempo reale, il grafico dell'ultima ora e un'indicazione di comfort. In modalità Access Point non serve Internet.

## Funzioni

- Temperatura in tempo reale
- Grafico interattivo (5 min, 15 min, 1 ora)
- Minima, massima, media e tendenza
- Indicatore di comfort
- Ora italiana con ora legale automatica
- Avviso se il sensore o il dispositivo non rispondono

## Materiale

- Scheda ESP32
- Sensore DS18B20
- Resistenza da 4,7 kΩ
- LED con resistenza da 220–330 Ω (facoltativo)
- Cavi e alimentazione USB

## Collegamenti

| Componente | ESP32 |
|---|---|
| DS18B20 VDD | 3V3 |
| DS18B20 GND | GND |
| DS18B20 DATA | GPIO4 |
| Resistenza 4,7 kΩ | tra DATA e 3V3 |
| LED (facoltativo), con resistenza | GPIO5 |

Non serve un modulo RTC.

## Installazione

1. Installa l'Arduino IDE e il pacchetto schede **esp32** di Espressif.
2. Dal Gestore librerie installa **OneWire** e **DallasTemperature**.
3. Apri `termometro_aula_v3.ino` e seleziona la tua scheda e la porta.
4. Carica il programma.
5. Apri il Monitor seriale a **115200 baud**.

## Uso

### Access Point (predefinita)

1. Collegati alla rete `CLASSROOM_CLIMATE`, password `12345678`.
2. Apri `http://192.168.4.1`.

Se il telefono segnala che la rete non ha Internet, resta connesso. Se la pagina non si apre, disattiva i dati mobili. Il programma accetta fino a 10 dispositivi collegati.

### Client (rete Wi-Fi esistente)

1. Nel codice attiva `#define MODALITA_CLIENT` e commenta `#define MODALITA_ACCESS_POINT`.
2. Inserisci nome e password della rete in `WIFI_SSID` e `WIFI_PASS`.
3. Carica il programma e apri l'indirizzo IP mostrato nel Monitor seriale.

## Configurazione

| Costante | Significato | Valore |
|---|---|---|
| `AP_SSID`, `AP_PASS` | Rete creata dall'ESP32 (password di almeno 8 caratteri) | `CLASSROOM_CLIMATE`, `12345678` |
| `PIN_DS18B20` | Pin dati del sensore | 4 |
| `PIN_LED` | Pin del LED | 5 |
| `INTERVALLO_STORICO` | Intervallo minimo tra i campioni (ms) | 5000 |
| `MAX_STORICO` | Numero di campioni conservati | 720 |

Si consiglia di cambiare la password predefinita.

## Ora e storico

L'ora arriva da Internet (NTP) quando disponibile; altrimenti viene presa dal telefono o PC che apre la pagina. Ora e storico si perdono quando l'ESP32 viene spento.

## Indirizzi del server

| Percorso | Funzione |
|---|---|
| `/` | Pagina web |
| `/data` | Temperatura, ora e tempo di accensione (JSON) |
| `/history` | Storico delle temperature (JSON) |
| `/settime?t=<secondi Unix>` | Imposta l'ora, se non è già impostata |

## Fasce di comfort

| Temperatura | Indicazione |
|---|---|
| sotto 18 °C | Freddo |
| da 18 a meno di 20 °C | Fresco |
| da 20 a 24 °C | Ideale |
| oltre 24 e fino a 27 °C | Caldo |
| oltre 27 °C | Molto caldo |

## Risoluzione dei problemi

| Problema | Cosa controllare |
|---|---|
| Compare `--.-` | Collegamenti del sensore e resistenza da 4,7 kΩ |
| La pagina non si apre | Rete Wi-Fi corretta, indirizzo con `http://`, dati mobili |
| Ora non impostata | Ricarica la pagina e controlla l'ora del telefono o PC |
| LED spento in Access Point | È il comportamento previsto dopo l'avvio |
