# Roadmap — ESP32 Weather Station

Suivi des étapes de développement du projet, de la base hardware jusqu'aux fonctionnalités avancées.

---

## Phase 1 — Base Hardware & Capteur DHT22
**Objectif :** Lire température et humidité depuis le DHT22 et afficher dans le moniteur série.

- [ ] Câblage ESP32 + DHT22 sur breadboard
- [ ] Configuration PlatformIO (platformio.ini, bibliothèques)
- [ ] Lecture capteur DHT22 (température, humidité)
- [ ] Affichage des données dans le moniteur série (115200 baud)
- [ ] Gestion des erreurs de lecture capteur (NaN, timeout)
- [ ] Test de stabilité sur 24h

---

## Phase 2 — Affichage OLED
**Objectif :** Afficher les données capteur sur l'écran OLED 0.96".

- [ ] Câblage OLED I2C (SDA/SCL)
- [ ] Initialisation bibliothèque Adafruit SSD1306
- [ ] Affichage température et humidité
- [ ] Layout multi-écrans (rotation entre les vues)
- [ ] Icônes météo simples en bitmap
- [ ] Gestion de la luminosité / économie d'énergie

---

## Phase 3 — Connexion WiFi & Serveur Web
**Objectif :** Connecter l'ESP32 au WiFi et héberger un dashboard web local.

- [ ] Connexion WiFi avec reconnexion automatique
- [ ] Affichage IP sur l'écran OLED
- [ ] Serveur HTTP embarqué (port 80)
- [ ] Upload des fichiers web sur LittleFS (`data/web/`)
- [ ] Dashboard HTML/CSS servant les données capteur en JSON
- [ ] Endpoint `/api/data` retournant JSON
- [ ] Rafraîchissement automatique du dashboard (polling)

---

## Phase 4 — Météo Extérieure (OpenWeatherMap)
**Objectif :** Récupérer et afficher la météo de la ville configurée.

- [ ] Intégration client HTTPS OpenWeatherMap
- [ ] Parsing JSON de la réponse (ArduinoJson)
- [ ] Affichage météo extérieure sur OLED (temp, humidité, condition)
- [ ] Affichage météo sur le dashboard web
- [ ] Cache local pour éviter trop de requêtes API
- [ ] Gestion des erreurs réseau et timeout
- [ ] Prévisions J+1 / J+2 (optionnel)

---

## Phase 5 — Suivi API Anthropic Claude
**Objectif :** Afficher la consommation de tokens et le coût estimé de l'API Claude.

- [ ] Intégration client HTTPS Anthropic API
- [ ] Récupération des statistiques d'utilisation (tokens input/output)
- [ ] Calcul du coût estimé en temps réel
- [ ] Affichage sur OLED (vue dédiée)
- [ ] Affichage sur le dashboard web
- [ ] Historique journalier / mensuel (stocké en mémoire SPIFFS)

---

## Phase 6 — Polish & Optimisations
**Objectif :** Préparer le projet pour une utilisation long terme.

- [ ] Gestion deep sleep entre les mises à jour
- [ ] OTA (Over-the-Air) updates via WiFi
- [ ] Watchdog timer pour redémarrage automatique si blocage
- [ ] Logs persistants sur LittleFS
- [ ] Dashboard web responsive (mobile-friendly)
- [ ] Mode hotspot (AP) si WiFi indisponible
- [ ] Configuration WiFi via portail captif (WiFiManager)

---

## Phase 7 — Boîtier & Finalisation
**Objectif :** Rendre le projet présentable et déployable.

- [ ] Conception boîtier 3D (Fusion 360 / FreeCAD)
- [ ] Alimentation via USB-C ou batterie LiPo
- [ ] PCB custom (optionnel — KiCad)
- [ ] Documentation photos et vidéo
- [ ] Article/writeup de présentation

---

## Statut Global

| Phase | Statut |
|-------|--------|
| 1 — Capteur DHT22 | Pas démarré |
| 2 — Écran OLED | Pas démarré |
| 3 — WiFi & Web Server | Pas démarré |
| 4 — OpenWeatherMap | Pas démarré |
| 5 — Anthropic API | Pas démarré |
| 6 — Optimisations | Pas démarré |
| 7 — Boîtier | Pas démarré |

---

*Dernière mise à jour : Mai 2026*
