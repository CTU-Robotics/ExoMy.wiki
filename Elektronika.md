# Pájení a nastavení elektroniky

V této kapitole se naučíte, jak pájet a upravit kabelový svazek, pájet PWM desku, přesměrovat kabely serv řízení a nakonec otestovat elektroniku.

Instrukce byly vytvořeny doma během karantény COVID‑19, proto některé nástroje a díly mohou vypadat mírně odlišně než v jiných částech návodu.

---

## Nástroje

### Povinné nástroje
- Páječka a cín
- Kleště
- Multimetr

### Volitelné nástroje
- Pomocné držáky („Helping hands“)
- Odizolovací nástroj

> Je vždy dobré pevně připevnit pomocný držák k pracovní ploše.

---

## Pájení kabelového svazku

Kabelový svazek lze pájet pomocí různých druhů vodičů. V tomto návodu byl použit **pevný vodič (solid core)**. V jiných částech návodu se používají vodiče **vícežilové (stranded)**.

### Potřebné díly
Ujistěte se, že máte všechny díly podle obrázku níže.

- Electronics_BoM  
- [Stáhnout PDF](#)  
- [Stáhnout seznam dílů](#)

> Během celého návodu je doporučeno průběžně kontrolovat zapojení podle schématu.

---

## Pájení přepínače 1

1. Změřte a ustřihněte všechny kabely připojené k přepínači 1. Buďte štědří, měřte raději delší kabely.  
2. Pokud používáte pevné vodiče, doporučuje se je zkroužit pro úhlednější vzhled a snížení elektromagnetických interferencí. Zkroucení zkrátí celkovou délku, proto nechte kabely delší.  

Kabely, které je potřeba ustřihnout:

- Switch 1 → Battery: GND & V+  
- Switch 1 → DC/DC 2 (Raspberry Pi): GND & V+  
- Switch 1 → Switch 2 (motor switch): V+  
- Switch 1 → DC/DC 1 (motory): GND  

3. Odstraňte izolaci ze všech kabelů.  
4. Zkrouťte kabely GND od Switch 1 k DC/DC 1 & 2 a kabely V+ od Switch 1 k DC/DC 1 a Switch 2.  
5. Pájejte je na střední pin přepínače 1. Kabel k baterii pájejte na krajní pin.  
6. Pomocí multimetru (v režimu „beeper“) ověřte správné zapojení GND a V+ vodičů.  
7. Nasaďte smršťovací bužírku na kontakty přepínače a smrštěte pomocí horkovzdušné pistole nebo zapalovače.

---

## Pájení kabelů k DC/DC 1

1. Změřte a ustřihněte kabely z DC/DC 1 k PWM desce (raději trochu delší).  
2. Černý kabel připojte k „OUT‑“ a červený k „OUT+“.

---

## Pájení USB kabelu k DC/DC 2

1. Položte kabel a ustřihněte na délku.  
2. Pokud používáte datový USB kabel, určete vodiče GND a V+. U USB napájecího kabelu je obvykle černý „GND“ a červený „V+“.  
3. Zkrouťte GND vodiče a odstraňte datové kabely (oranžový, zelený).  
4. Nasaďte smršťovací bužírku a pak pájejte: černý vodič k „OUT‑“, červený k „OUT+“.  
5. Smršťovací bužírku smrštěte.

---

## Pájení přepínače 2

1. Pokud má přepínač tři konektory (ON-ON), odstraňte jeden krajní konektor pro změnu na ON-OFF typ (sníží se riziko zkratu).  
2. Změřte kabel od Switch 2 k DC/DC 1 a pájejte na střední svorku.  
3. Nasaďte smršťovací bužírku na nejkratší červený kabel od Switch 1 a připojte jej.  
4. Přidejte druhou bužírku a smrštěte.  
5. Proveďte testovací montáž v těle ExoMy.

---

## Pájení konektoru baterie

1. Podle použité baterie použijte vhodný konektor.  
2. Před pájením nasaďte na kabel dvě smršťovací bužírky, poté pájejte.  
3. Smršte bužírky jako dříve.

---

## Spojení DC/DC 1 a 2 s přepínači

- DC/DC 2 (s USB kabelem) připojte přímo k Switch 1.  
- DC/DC 2 (bez konektoru) připojte k výstupu Switch 2 a GND od Switch 1.  
- Umístěte do držáku a připájejte podle obrázku.

> Pokud kabelový svazek vypadá podle obrázku, můžete přejít k nastavení napětí DC/DC konvertorů.

---

## Nastavení napětí DC/DC konvertorů

1. Výstupní napětí se nastavuje modrým potenciometrem.  
2. Potřebujete kabelový svazek, LiPo baterii, malý šroubovák a multimetr.  
3. Vypněte přepínače a připojte LiPo.  
4. DC/DC konvertor s USB kabelem napájí Raspberry Pi a měl by být nastaven na **5 V**.  
5. Aktivujte hlavní přepínač a změřte napětí mezi výstupními svorkami.  
6. Motorový DC/DC nastavte podle datasheetu motorů (např. **6 V**).

---

## Pájení PWM desky

- Někdy jsou PWM desky dodávány bez připájených konektorů.  
- Pokud je potřeba, připájejte konektory dle návodu. (Video návod používá dlouhé piny, my používáme krátké.)

---

## Testování elektroniky

Potřebujete:

- Raspberry Pi s nainstalovaným softwarem  
- Nabité LiPo  
- PWM desku  
- Serva  
- HDMI kabel, monitor, myš a klávesnici  

Postup testu:

1. Připojte vše podle schématu.  
2. Odpojte LiPo a nastavte přepínače na OFF.  
3. Připojte LiPo – nic by se nemělo dít.  
4. Zapněte Switch 1 – Raspberry Pi by mělo nabootovat (blikající LED).  
5. Změřte napětí na vstupních pinech PWM desky – mělo by být 0 V.  
6. Zapněte Switch 2 – napětí by mělo být nastavené (např. 6 V).  
7. Připojte motory (standardní i kontinuální servo).  
8. Na Raspberry Pi spusťte `motor_config_docker` a poté `python motor_test.py PIN_NUMBER`.  
9. Zvolte volbu 2 – inkrementální pozicování.  
10. Ověřte, že motor funguje.

---

## (Volitelně) Úprava vedení kabelů serv řízení

- Pro čistší vzhled doporučeno vést kabely uvnitř krytu.  
- Není povinné, ale esteticky doporučeno.  
- Odstraňte motor z pouzdra, odšroubujte kryt PCB.  
- Opatrně nastřihněte černé plastové těsnění a přesuňte ho na druhou stranu.  
- Kabel poté vede přes PCB – zkracujte piny komponent, aby nevytvářely zkrat.  
- Nasaďte těsnění zpět a upevněte kabel.

> Pozor, při střihu používejte ochranné brýle – odřezané piny mohou létat!

