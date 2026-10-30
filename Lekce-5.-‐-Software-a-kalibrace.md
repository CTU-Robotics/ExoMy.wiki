# Videonávod
Videonávod pro [5. Lekci - Software a kalibrace](https://youtu.be/aZSO3YZU1EU?si=e9yrrRH59WhTnXJt)

---

# Potřebné vybavení:
- Počítač/noteboook se čtečkou SD karet nebo externí čtečku SD karet
- Micro SD karta (min. 8 GB)  
- Raspberry Pi 5
- Monitor
- Micro HDMI na HDMI kabel 
- Klávesnice a myš 
---

# Skript
Veškerý software ExoMy běží na **Raspberry Pi 5** se standardním operačním systémem **Raspberry Pi OS**. K jeho provozu se používá systém **Ubuntu**.   
Skript je napsán v **Pythonu** a naleznete ho zde v repozitáři v záložce Code ve složce exomy jako soubor [exomy.py](https://github.com/CTU-Robotics/ExoMy/blob/master/exomy/exomy.py)

---

# Instalace operačního systému

Raspberry Pi obvykle nepřichází s OS. Proces vložení OS na SD kartu se nazývá **flashing** a soubor s OS se nazývá **image**.

## Instalace Pi Imager
1. Stáhněte a nainstalujte **[Raspberry Pi Imager](https://downloads.raspberrypi.com/imager/imager_latest.exe)**.  
2. Připojte SD kartu.  
3. Vyberte model Raspberry Pi 5, Raspberry Pi OS (64-bit).
4. Vyberte SD kartu a klikněte **NEXT**. 
5. Další nepovinnou část (**customisation**) můžete přeskočit tlačítkem _SKIP CUSTOMISATION_.
6. Potvrďte tlačítkem **WRITE** zápis OS na SD kartu. Zápisem OS na SD kartu se vymažou veškerá původní data na SD kartě.
7. Počkejte na dokončení zápisu na kartu (může trvat až hodinu) a pro dokončení stiskněte tlačítko **FINISH**. 
---

# Konfigurace Raspberry Pi
1. Vložte SD kartu, připojte HDMI, klávesnici, myš a napájení na příslušné porty Raspberry Pi.  
2. Raspberry Pi nabootuje (zapne se) a zobrazí se desktop s průvodcem nastavením.  
3. Postupujte podle průvodce:  
   - Nastavení země/jazyka/časového pásma  
   - Nastavení uživatele a hesla (doporučeno `exomy` do všech polí jak se bude používat dále v návodu)  
   - Nastavení obrazovky  
   - Připojení k Wi-Fi  
   - Aktualizace softwaru (může trvat i 30 minut)  

---
# Instalace softwaru
Otevřete terminál (Ctrl + Alt + T) a spusťte:

```bash
cd /home/exomy/Downloads
git clone https://github.com/CTU-Robotics/ExoMy.git
mv ExoMy/exomy/exomy.py ExoMy/exomy/requirements.txt .
rm -rf ExoMy
```
> Tahle sada příkazů stáhne z repozitáře [exomy.py](https://github.com/CTU-Robotics/ExoMy/blob/master/exomy/exomy.py) a [requirements.txt](https://github.com/CTU-Robotics/ExoMy/blob/master/exomy/requirements.txt) do složky /home/exomy/Downloads.

Následně nainstalujeme potřebné prerekvizity:

```bash
sudo apt-get update
sudo apt-get install -y python3-pip python3-smbus python3-dev p7zip-full
sudo apt updatehostname -I
sudo apt install python3-picamera2 python3-opencv python3-flask
sudo pip install -r requirements.txt --break-system.packages
hostname -I
```

> Terminál Vás následně vyzve pro zadání hesla. Jestli ste využili našeho doporučení v předešlém kroku, zadejte heslo `exomy`.

> Pro kopírování (Ctrl + C) a vkládání (Ctrl + V) v terminálu je nutné navíc stisknout klávesu Shift, takže kopírujete klávesovou zkratkou Ctrl + Shift + C a vkládáte pomocí Ctrl + Shift + V.

> Když v Linuxu vyplňujete v terminálu heslo a nevidíte jej, nebojte, terminál reaguje, jen se z bezpečnostních důvodů nezobrazují ani hvězdičky. Heslo prostě vyplňte a stiskněte Enter.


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

Přidejte oprávnění (gamepad + I2C)
```bash
sudo usermod -aG input,i2c exomy
```

Vytvořte systemd službu v editoru nano (auto start):
```bash
sudo nano /etc/systemd/system/exomy.service
```

Vložte do terminálu tuto přesnou jednotku služby:
```bash
[Unit]
Description=ExoMy Rover Control (Camera + Gamepad + I2C):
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
* Vevnitř nano: CTRL + O (save)-> ENTER -> CTRL + X (exit)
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