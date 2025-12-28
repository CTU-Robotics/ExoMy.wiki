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

### Odhad nákladů:
* čas: 
  * 3D tisk: 2 týdny
  * sestavení: 2 dny
* cena: 6 000 - 12 000 Kč

---
# Obsah Wiki

- **[Úvod](https://github.com/CTU-Robotics/ExoMy/wiki/Úvod)** — jak začít a postupovat. 
- **[Potřebné nástroje](https://github.com/CTU-Robotics/ExoMy/wiki/Potřebné-nástroje)** - seznam potřebných nástrojů pro celý projekt ExoMy. U každé lekce je vypsaný konkrétní seznam potřebných nástrojů pro danou lekci.
- **[3D Tisk](https://github.com/CTU-Robotics/ExoMy/wiki/3D-tisk)** - soubory konstrukce ExoMy ve formátu .stl připravené k 3D tisku.
- **[Lekce](https://github.com/CTU-Robotics/ExoMy/wiki/Lekce)** — seznam jednotlivých lekcí s doplňujícími informacemi k videonávodům + odkazy na samotné videonávody a případné další potřebné materiály.
- **FAQ a řešení problémů**

---
# Hlavní vlastnosti systému
### 3D tisknutá konstrukce
- Všechny mechanické díly jsou navrženy pro snadný tisk na PRUSA 3D tiskárnách.  
- Konstrukce je modulární a umožňuje výměnu nebo úpravu dílů.

## Šestikolový podvozek
- Každé kolo má vlastní motor.  
- Přední a zadní kola jsou řiditelná pro vyšší mobilitu.  
- Rover se dokáže otáčet na místě.

## Elektronika založená na Raspberry Pi
- Hlavní řídicí jednotkou je **Raspberry Pi 4**.  
- Motory jsou ovládány přes I2C rozhraní pomocí motor driverů.  
- Senzory a periferie lze volitelně rozšířit (kamery, lidar, IMU…).  

## Software
- Software je založen na skriptu v jazyce Python.  
- Ovládání přes gamepad 

---
# Architektura systému

ExoMy je navržen ve třech hlavních vrstvách:

## 1) **Mechanická struktura**
- Tělo
- Podvozek
- Kola
- Upevnění elektroniky
- Vrchní část (krk a hlava)

## 2) **Elektronika**
- Raspberry Pi (hlavní počítač)  
- Motory 
- Napájecí systém  
- Kamera 

## 3) **Software a řízení**
- Skripty (pro zprovoznění roveru a pro zprovoznění kamery)
- Kinematika pro 6×6 rover   


