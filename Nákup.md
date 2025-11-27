# Nákupní instrukce (Purchasing Instructions)

Tato stránka obsahuje informace o tom, co je potřeba objednat či zakoupit, aby bylo možné sestavit rover ExoMy — mechanické díly, elektroniku a volitelné komponenty.

---

## 📦 Seznam základních komponent (Bill of Materials)

| Kategorie | Položka / Komponenta | Literatura / Poznámka |
|----------|----------------------|-----------------------|
| **3D-tisknuté díly** | STL / STEP / CAD soubory (tělo, ramena, držáky, kryty...) | Stáhnout z přiřazeného release balíčku |
| **Kola + podvozek** | 6× kolo dle doporučeného rozměru, ložiska, osičky, závity | viz „Mechanical Design / Parts List“ |
| **Serva / motory** | 6× servo motor (uložení pohonu každého kola), serva řízení kol, držáky serv | doporučené modely dle dokumentace |
| **Elektronika & napájení** | Řídicí jednotka (např. Raspberry Pi), PWM řadič (např. PCA9685), BEC / step-down / stabilizátor, kabely, konektory, baterie (LiPo / Li-Ion) | podle zvoleného napájení a konfigurace |
| **Volitelné komponenty** | Kamera (USB / PiCam), senzory (IMU, Lidar, ultrazvuk …), LED, rozšiřující moduly | volitelné, podle zamýšleného využití |

---

## 🔧 Doporučený postup nákupu

1. Stáhněte si poslední release z repozitáře — obsahuje 3D modely, CAD soubory, parts-list a schémata. :contentReference[oaicite:2]{index=2}  
2. Rozhodněte se, co chcete kompletně stavět — jen základní rover nebo s rozšířením (kamera, senzory, moduly).  
3. Nejprve objednejte nebo připravte mechanické díly (kol, ložiska, kovové šrouby) a serva/motory.  
4. Poté objednejte elektroniku podle parts-listu a napájení (baterie, regulátor, kabeláž).  
5. Pokud plánujete rozšíření, přidejte volitelné komponenty.  

---

## ⚠️ Tipy a doporučení

- Ověřte kompatibilitu serv a motorů s mechanikou — nezapomeňte, že každé kolo má samostatný pohon.  
- Při nákupu elektroniky volte kvalitní BEC nebo regulátor — nedostatečné napájení bývá častou příčinou poruch.  
- Pokud část dílů už máte (filament, serva, regulátory…), může cena sestavení výrazně klesnout. Podle projektu ExoMy se odhaduje, že kompletní cena sestavení je zhruba **250 – 500 €**, v závislosti na komponentách a dodavatelích. :contentReference[oaicite:3]{index=3}  
- Doporučuje se objednat vše naráz — minimalizuje to prodlevy mezi dodáním a montáží, a lépe se to sleduje podle parts-listu.  

---

## 📦 Volitelné / doporučené doplňky

- Kamera — pro ovládání s vizuální zpětnou vazbou nebo záznam (stream, nahrávání).  
- Senzory (IMU, ultrazvuk, lidar) — pokud plánujete autonomii, navigaci nebo překážkové vyhýbání.  
- Další moduly (LED osvětlení, napájecí monitorování, UPS, BMS pro baterii…).  

---

Pokud chcete — mohu přidat i **konkrétní odkazy (links)** na doporučené díly, součástky a eshopy s vhodnými komponentami — to může značně usnadnit nákup pro lidi v ČR / EU. Chceš je vytvořit?
::contentReference[oaicite:4]{index=4}
