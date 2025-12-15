Veškerý software ExoMy běží na **Raspberry Pi 5** se standardním operačním systémem **Raspberry Pi OS**. K jeho provozu se používá systém **Ubuntu**. Kód je převážně napsán v **Pythonu**.
---

## Nastavení

### Požadované nástroje:

- Počítač/noteboook s čtečkou SD karet  
- Micro SD karta (min. 8 GB)  
- Raspberry Pi 5
- Monitor  
- micro HDMI na HDMI kabel 
- Klávesnice a myš  
---

## Instalace operačního systému

Raspberry Pi obvykle nepřichází s OS. Proces vložení OS na SD kartu se nazývá **flashing** a soubor s OS se nazývá **image**.

### Instalace Pi Imager

1. Stáhněte a nainstalujte **[Raspberry Pi Imager](https://downloads.raspberrypi.com/imager/imager_latest.exe)**.  
2. Připojte SD kartu.  
3. Vyberte model Raspberry Pi 5, Raspberry Pi OS (64-bit). 
 
<img width="720" height="auto" alt="image_720" src="https://github.com/user-attachments/assets/5a2ffde0-7093-4
<img width="720" height="auto" alt="image_720" src="https://github.com/user-attachments/assets/b458ade2-051e-4305-99ba-7862d4e0e6e0" />
e0c-85ca-ca632c8de026" />
4. Vyberte SD kartu a klikněte **NEXT**. 
<img width="720" height="auto" alt="image_720" src="https://github.com/user-attachments/assets/527f322d-228e-4880-8433-0c5bf1f2d129" />
5. Část **Customisation** můžete přeskočit tlačítkem _SKIP CUSTOMISATION_.
7. Potvrďte tlačítkem **WRITE** zápis OS na SD kartu. Zápisem OS na SD kartu se vymažou veškerá původní data na SD kartě.
<img width="774" height="auto" alt="image" src="https://github.com/user-attachments/assets/108c2b06-5efb-45f0-983d-6c2f9ac53ad4" />
---

## Konfigurace Raspberry Pi

1. Vložte SD kartu, připojte HDMI, klávesnici, myš a napájení.  
2. Raspberry Pi nabootuje a zobrazí se desktop s průvodcem nastavením.  
3. Postupujte podle průvodce:  
   - Nastavení země/jazyka/časového pásma  
   - Nastavení uživatele a hesla (doporučeno `exomy`)  
<img width="720" height="auto" alt="2025-12-09_18_48_02-clipboard_720" src="https://github.com/user-attachments/assets/b1f45f53-98a1-46ad-89d4-b6aab52ad348" />
   - Nastavení obrazovky  
   - Připojení k Wi-Fi  
   - Aktualizace softwaru (může trvat i 30 minut)  

---

## Instalace softwaru

V prohlížeči (na Raspberry Pi) otevřete tento repozitář a stáhněte si kód.

Otevřete terminál (Ctrl + Alt + T) a spusťte:
```bash
sudo apt-get update
sudo apt-get install -y python3-pip python3-smbus python3-dev p7zip-full
sudo apt updatehostname -I
sudo apt install python3-picamera2 python3-opencv python3-flask
hostname -I
```

Povolte I2C komunikaci:
```bash
sudo raspi-config nonint do_i2c 0
```

V možnostech rozhraní -> I2C -> Povolit
Ověřte vše:
```bash
whoami
ls -l /home/exomy/Downloads/exomy.py
file /usr/bin/python3
```

Očekávané výsledky: 
    * uživatel: exomy; file exists; python → python3.13hostname -I

Spusťte skript ručně:
```bash
cd /home/exomy/Downloads
/usr/bin/python3 exomy.py
```

Dále proveďte kalibraci motorů
Přidejte oprávnění (gamepad + I²C)
```bash
sudo usermod -aG input,i2c exomy
```

Vytvořte systemd službu (auto start):
```bash
sudo nano /etc/systemd/system/exomy.service
```

Vložte do terminálu tuto přesnou jednotku služby:
```bash
[Unit]
Description=ExoMy Rover Control (Camera + Gamepad + I2C)
After=network-online.target systemd-udevd.service multi-user.target
Wants=network-online.target

[Service]
Type=simple
User=exomy
WorkingDirectory=/home/exomy/Downloads
ExecStart=/usr/bin/python3 /home/exomy/Downloads/exomy.py
Restart=always
RestartSec=2
Environment=PYTHONUNBUFFERED=1
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Uložte a ukončete nano:
* Inside nano: CTRL + O (save)-> ENTER -> CTRL + X (exit)
* Načtěte znovu systemd:
```bash
sudo systemctl daemon-reload
```

Povolte spouštění při startu (boot):
```bash
sudo systemctl enable exomy.service
```

Spusťtě službu nyní:
```bash
sudo systemctl start exomy.service
```

Zkontrolujte stav:
```bash
sudo systemctl status exomy.service
```

Sledujte logy živě:
```bash
journalctl -u exomy.service -f
```

Otestujte restart (Reboot test):
```bash
sudo reboot
```

Po restartu zkontrolujte:
```bash
journalctl -u exomy.service --since "5 minutes ago"
```

Najděte IP adresu Raspberry Pi:
```bash
hostname -I
```

Zadejte ji do webového prohlížeče (musí být ve stejné síti): <raspberrypi_ip>:8080.

Nyní byste měli vidět živý video přenos a měli byste být schopni ovládat ExoMy pomocí gamepadu.