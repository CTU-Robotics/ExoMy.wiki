# Projekt ExoMy

Vítejte v oficiální Wiki projektu **ExoMy** – 3D-tisknutý rover, inspirovaný ESA ExoMy konstrukcí, navržený jako cenově dostupná robotická platforma pro nadšence, pedagogy a výzkumníky. Najdete zde kompletní dokumentaci, která vás provede celým procesem od 3D tisku dílů, přes sestavení podvozku a elektroniky až po instalaci software.
Veškerý hardware i software jsou open-source a byly navrženy s důrazem na jednoduchost použití a spolehlivost.

Design roveru je inspirován evropským marsovským roverem **Rosalind Franklin** z mise **ExoMars** a napodobuje jeho nejcharakterističtější vlastnosti.

<p align = "center">
<img width="auto" height="350" alt="Porovnání roverů" src="https://github.com/user-attachments/assets/2c2d1440-5df5-49d5-a938-ab123c3a97c3" />
</p>

ExoMy také umožňuje snadné vizuální přizpůsobení, díky čemuž je vhodný jako interaktivní robotická platforma pro děti i dospělé.

Cílem projektu je umožnit každému postavit si vlastní malé šesti-kolové vozítko se samostatným řízením kol, diferenciálním natáčením, a možností přidávání vlastních modulů (kamery, LiDAR, robotická ruka…).

<p align = "center">
<img width="auto" height="350" alt="Porovnání roverů" src="https://github.com/user-attachments/assets/4e07d71a-2b11-4ae4-b8e4-8f26890ddae0" />
</p>

### Parametry:
* váha: 2.5 kg
* rozměry: 392 mm x 300 mm x 420 mm
* výdrž baterie: 4 - 5 hodin

### Náklady:
* čas: 
  * 3D tisk: 2 týdny
  * sestavení: 2 dny
* cena: 6 000 - 12 000 Kč

---
## 📄 Co zde najdete

- 🚀 **Úvod** — co budete potřebovat a jak začít  
- 🧩 **Hardware - návod** — seznam dílů, 3D tisk a mechanická montáž  
- 🔌 **Elektronika - návod** — schéma zapojení, výběr komponent, propojení  
- 💻 **Software - návod** — instalace ROS / ovladačů / firmware  
- 🎮 **Ovládání roveru** — joystick, webové UI, autonomie  
- ❓ **FAQ a řešení problémů**

Pokud chcete hned začít stavět, pokračujte na Úvod.
---
## Hlavní vlastnosti systému

### 🟦 3D tisknutá konstrukce
- Všechny mechanické díly jsou navrženy pro snadný tisk na běžných FDM 3D tiskárnách.  
- Konstrukce je modulární a umožňuje výměnu nebo úpravu dílů.

### 🟩 Šestikolový podvozek
- Každé kolo má vlastní motor.  
- Přední a zadní kola jsou řiditelná pro vyšší mobilitu.  
- Rover se dokáže otáčet na místě.

### 🟧 Elektronika založená na Raspberry Pi
- Hlavní řídicí jednotkou je **Raspberry Pi 4** (nebo vyšší).  
- Motory jsou ovládány přes I2C rozhraní pomocí motor driverů.  
- Senzory a periferie lze volitelně rozšířit (kamery, lidar, IMU…).  

### 🟪 Software
- Software je založen na **ROS** (Robot Operating System).  
- Ovládání přes webové rozhraní, gamepad nebo API.  
- Simulace přes RViz a Gazebo.

---

## Architektura systému

ExoMy je navržen ve třech hlavních vrstvách:

### 1) **Mechanická struktura**
- rám
- podvozek a ramena
- řízení kol
- upevnění elektroniky

### 2) **Elektronika**
- Raspberry Pi (hlavní počítač)  
- motorové ovladače  
- napájecí systém  
- senzory a volitelné rozšíření  

### 3) **Software a řízení**
- ROS nody pro řízení motorů  
- kinematika pro 6×6 rover  
- webové uživatelské rozhraní  
- knihovny pro vlastní robotické úlohy


