# Videonávod
Videonávod pro [2. Lekci - Uložení servo motorů a holderů](url)

---

# Potřebné vybavení pro 2. lekci:
* Křížové šroubováky
* Šrouby:
     * M4x10 - 30 ks
     * M5x30 - 3 ks
     * M3x6 - 8 ks
* Elektrikářská páska nebo jiná pro popisky kabeláže serv
* Fixa na popisky pásek
* Nůžky
* Stahovací pásky (pro organizaci kabeláže)

---

# Komponenty 3D tisku pro 2. lekci:
* [P01_Chassis](https://drive.google.com/file/d/1h3v_OEZyvC309LBZJ75u5hAr1kK9IFlu/view?usp=drive_link)
* [P03_Bogie_Bearing](https://drive.google.com/file/d/1As4rf2jWYXtghcphRuXT7JY4IVBuCCxK/view?usp=drive_link)
* [P04_Battery_Holddown](https://drive.google.com/file/d/1UnD-lXVUL1ouuB1nVr9ZPWgq5zK3OBih/view?usp=drive_link)
* [P14_Raspi_Holder](https://drive.google.com/file/d/1Cgv6zzkDn3sSqkZ2cb387NIWJkG_FNPo/view?usp=drive_link)
* [P18_Bogie](https://drive.google.com/file/d/1LeacqmyLzvL7Yfwu6zfrgfia1Boh138F/view?usp=drive_link) 
* [P19_Bogie](https://drive.google.com/file/d/1V4o945y3shqjPgTyYDNQSPNzrUYRRIm2/view?usp=drive_link)

---

# Elektronika k zapojení pro 2. lekci:
* Servo motory 180° - 6 ks
* Servo motory kontinuální - 6 ks
* Prodlužovací kabely serv (Extension Cable) - 6 ks

---

# Instalace ložisek bogie
> Ujistěte se, že jsou v Chassis a Bogie Bearing správně nainstalovány závitové vložky - kontrolu proveďte zašroubováním šroubu a sledujte jeho kolmost a pevnost uchycení.

1. Začněte instalací Bogie Bearing pomocí šroubů M4×10 do vnitřní části Chassis.   
Dbejte na to, aby byla orientována tak, že otvor směřuje směrem dolů, pozdější změna orientace by byla časově náročná.

   Vrtačka může proces montáže urychlit. Dávejte si však pozor, abyste šroub nepřetáhli, protože závit se může snadno strhnout – šroub by se pak mohl volně protáčet, aniž by držel díly pohromadě, doporučujeme radši klasické šroubováky.

2. Prostrčíme čep všemi Bogie a utáhneme s důrazem na hybnost - neutahujeme plně.

3. Po upevnění všech tří Bogie se přesuneme k upevnění držení elektroniky - pro baterii a Raspberry.   
Může to být trošku náročnější, klidně požádejte někoho o pomoc s držením pro uchycení šroubků. Ve videu je zmíněna orientace držení Raspberry.

4. Dále instalujeme serva pro steering (zatáčení, 180°) do konstrukce Bogie, dbáme na správnou orientaci vůči chassis.   
Serva však zprvu pojistíme pouze třemi šrouby viz shéma, kde jsou prázdná místa označena středem červených křížků - na tato místa přijde v budoucnu Bogie Cable Cover.   
Tentokrát se ujistěte, že je držák správně orientován - horní otvory pro šrouby by měly být blíže k výřezu pro porty v Chassis.

   <img width="406" height="auto" alt="schéma" src="https://github.com/user-attachments/assets/fea8d22c-d2a6-47a6-b555-ef2517bb6ea9" />

5. Po upevnění serv pro zatáčení se přesuneme k dalším - kontinuálním pro drive (jízdu).   
Prostrčíme kabel zespodu Bogie a po vztažení otvorem jej prodloužíme kabelem, který správně zapojíme (černá barva => černá, bílá => bílá) a tento kabel prostrčíme skrz Bogie Bearing dovnitř Chassis.   
Ihned po protažení kteréhokoliv serva dovnitř Chassis skrz Bogie Bearing je nutno kabel označit viz schéma. Značíme vždy číslem a písmenem - písmeno S a D jako zkratka pro Steer a Drive.   
Kdybychom značili zpětně je zde vysoká pravděpodobnost chyby značení, kvůli relativně malému prostoru v konstrukci.

> Obecně je dobrým zvykem nejprve všechny šrouby jen lehce zašroubovat a teprve poté je jeden po druhém dotáhnout.


