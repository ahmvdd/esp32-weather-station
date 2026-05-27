# ESP32 Weather Station

![Platform](https://img.shields.io/badge/platform-ESP32-blue)
![Framework](https://img.shields.io/badge/framework-Arduino-teal)
![IDE](https://img.shields.io/badge/IDE-PlatformIO-orange)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-In%20Development-yellow)

Station météo connectée basée sur ESP32, affichant température/humidité intérieure, météo extérieure en temps réel, et consommation API Claude — le tout sur écran OLED et dashboard web local.

---

## Fonctionnalités

- **Capteur DHT22** — température et humidité intérieure en temps réel
- **Météo extérieure** — données en direct via [OpenWeatherMap API](https://openweathermap.org/api)
- **Suivi API Claude** — affichage de la consommation de tokens Anthropic
- **Écran OLED 0.96"** — affichage compact toutes les données
- **Dashboard Web** — interface accessible en WiFi local depuis n'importe quel navigateur
- **Serveur HTTP embarqué** — hébergé directement sur l'ESP32

---

## Architecture

![Architecture ESP32 Weather Station](docs/images/architecture.png)

> DHT22 (GPIO4) → données intérieure · OLED I2C (GPIO21/22) → affichage · WiFi → OpenWeatherMap + Anthropic API · USB-C → alimentation 5V

---

## Matériel Requis

| Composant | Référence | Prix estimé |
|-----------|-----------|-------------|
| Microcontrôleur | ESP32 DevKit V1 (38 pins) | ~5 € |
| Capteur temp/humidité | DHT22 (AM2302) | ~3 € |
| Écran | OLED 0.96" I2C SSD1306 128x64 | ~4 € |
| Câbles | Jumper wires M-M/M-F | ~2 € |
| Breadboard | 830 points | ~3 € |
| **Total** | | **~17 €** |

> Résistance pull-up 10kΩ recommandée sur la broche DATA du DHT22 (entre VCC et DATA).

---

## Schéma de Câblage

```
ESP32 DevKit V1              DHT22
┌─────────────────┐         ┌──────────┐
│                 │         │  1  2  3 │
│    3.3V ────────┼─────────┤+ D  -    │
│    GND  ────────┼────┬────┤-         │
│    GPIO4 ───────┼────┼────┤D         │
│                 │    │    └──────────┘
│                 │   GND
│                 │
│                 │         OLED SSD1306
│                 │         ┌──────────────┐
│    3.3V ────────┼─────────┤ VCC          │
│    GND  ────────┼─────────┤ GND          │
│    GPIO21 (SDA) ┼─────────┤ SDA          │
│    GPIO22 (SCL) ┼─────────┤ SCL          │
└─────────────────┘         └──────────────┘

Résistance pull-up (optionnelle mais recommandée) :
  10kΩ entre 3.3V et GPIO4 (DATA du DHT22)
```

### Tableau des connexions

| ESP32 Pin | Composant | Pin Composant |
|-----------|-----------|---------------|
| 3.3V | DHT22 | VCC (pin 1) |
| GND | DHT22 | GND (pin 3) |
| GPIO4 | DHT22 | DATA (pin 2) |
| 3.3V | OLED | VCC |
| GND | OLED | GND |
| GPIO21 | OLED | SDA |
| GPIO22 | OLED | SCL |

---

## Prérequis Logiciels

- [VS Code](https://code.visualstudio.com/) + extension [PlatformIO](https://platformio.org/install/ide?install=vscode)
- Compte [OpenWeatherMap](https://openweathermap.org/api) (gratuit, clé API)
- Compte [Anthropic](https://console.anthropic.com/) (clé API)
- Driver USB-UART : [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) ou CH340 selon votre ESP32

---

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/TON_USERNAME/esp32-weather-station.git
cd esp32-weather-station
```

### 2. Configurer les variables d'environnement

```bash
cp .env.example include/config.h
```

Édite `include/config.h` et remplis toutes les valeurs :

```cpp
// WiFi
#define WIFI_SSID     "ton_réseau_wifi"
#define WIFI_PASSWORD "ton_mot_de_passe"

// OpenWeatherMap
#define OWM_API_KEY   "ta_clé_api_openweathermap"
#define OWM_CITY      "Paris"
#define OWM_COUNTRY   "FR"

// Anthropic
#define ANTHROPIC_API_KEY "ta_clé_api_anthropic"
```

### 3. Ouvrir dans PlatformIO

```bash
code .
```

PlatformIO détecte automatiquement `platformio.ini` et installe les dépendances.

### 4. Compiler et flasher

```bash
# Depuis VS Code : bouton ➡ Upload
# Ou en ligne de commande :
pio run --target upload
```

### 5. Moniteur série

```bash
pio device monitor --baud 115200
```

---

## Configuration

Toutes les options sont dans `include/config.h` (généré depuis `.env.example`) :

| Variable | Description | Défaut |
|----------|-------------|--------|
| `WIFI_SSID` | Nom de votre réseau WiFi | — |
| `WIFI_PASSWORD` | Mot de passe WiFi | — |
| `OWM_API_KEY` | Clé API OpenWeatherMap | — |
| `OWM_CITY` | Ville pour la météo | `Paris` |
| `OWM_COUNTRY` | Code pays ISO 3166 | `FR` |
| `ANTHROPIC_API_KEY` | Clé API Anthropic | — |
| `UPDATE_INTERVAL_MS` | Intervalle de mise à jour (ms) | `60000` |
| `OLED_ROTATION` | Rotation écran (0 ou 2) | `0` |
| `WEB_SERVER_PORT` | Port du serveur web | `80` |

---

## Dashboard Web

Une fois connecté au WiFi, l'ESP32 affiche son adresse IP dans le moniteur série :

```
WiFi connecté. IP : 192.168.1.42
Serveur web démarré sur http://192.168.1.42
```

Ouvre cette URL depuis n'importe quel appareil sur le même réseau local.

Le dashboard affiche :
- Température & humidité intérieure (DHT22)
- Météo extérieure (ville configurée)
- Statistiques API Claude (tokens utilisés / coût estimé)
- Uptime de l'ESP32

---

## Structure du Projet

```
esp32-weather-station/
├── src/
│   └── main.cpp              # Point d'entrée principal
├── include/
│   ├── config.h.example      # Template de configuration (à copier → config.h)
│   ├── sensors.h             # Interface capteur DHT22
│   ├── display.h             # Interface écran OLED
│   ├── weather_api.h         # Client OpenWeatherMap
│   ├── anthropic_api.h       # Client Anthropic API
│   └── web_server.h          # Serveur HTTP embarqué
├── lib/                      # Bibliothèques locales (optionnel)
├── data/
│   └── web/
│       ├── index.html        # Dashboard web (servi depuis LittleFS)
│       └── style.css         # Styles du dashboard
├── docs/
│   └── images/               # Screenshots, photos du montage
├── test/                     # Tests unitaires PlatformIO
├── .env.example              # Variables d'environnement (template)
├── .gitignore
├── platformio.ini            # Configuration PlatformIO
├── ROADMAP.md
└── README.md
```

---

## Bibliothèques Utilisées

| Bibliothèque | Usage |
|-------------|-------|
| `adafruit/DHT sensor library` | Capteur DHT22 |
| `adafruit/Adafruit Unified Sensor` | Abstraction capteur |
| `adafruit/Adafruit SSD1306` | Écran OLED |
| `adafruit/Adafruit GFX Library` | Graphiques OLED |
| `bblanchon/ArduinoJson` | Parsing JSON (APIs) |
| `ESP32 Arduino Core` | WiFi, HTTP, WebServer |

---

## Contribuer

Les contributions sont les bienvenues !

1. Fork le projet
2. Crée une branche (`git checkout -b feature/ma-fonctionnalite`)
3. Commit tes changements (`git commit -m 'feat: ajouter X'`)
4. Push (`git push origin feature/ma-fonctionnalite`)
5. Ouvre une Pull Request

---

## Licence

Distribué sous licence MIT. 

## Auteur

[SAYEH Ahmed](https://sayehahmed.com)

---

*Construit avec ESP32, Arduino, et une bonne dose de curiosité.*
