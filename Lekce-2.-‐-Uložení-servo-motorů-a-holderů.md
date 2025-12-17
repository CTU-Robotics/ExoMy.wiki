---link---

## Vybavení:
1) Šroubováky (křížové)
2) Šrouby:
     * M4x10 - počet 30
     * M5x30 - počet 3
     * M3x6 - počet 8
3) Elektrikářská páska nebo jiná pro popisky kabeláže serv
4) Nůžky
5) Fixa na popisky
6) Pásky pro organizaci

## Komponenty:
* P01_Chassis
* P03_Bogie_Bearing
* P04_Battery_Holddown
* P14_Raspi_Holder
* P18_Bogie 
* P19_Bogie

## Elektro:
* Servo motory 180° - počet 6
* Servo motory kontinuální - počet 6
* Prodlužovací kabely serv (Extension Cable) - počet 6

# Instalace ložisek bogie

Ujistěte se, že jsou v Chassis a Bogie Bearing správně nainstalovány závitové vložky - kontrolu proveďte zašroubováním šroubu a sledujte jeho kolmost a pevnost uchycení.

Začněte instalací Bogie Bearing pomocí šroubů M4×10 do vnitřní části Chassis. Dbejte na to, aby byla orientována tak, že otvor směřuje směrem dolů, pozdější změna orientace by byla časově náročná.

Vrtačka může proces montáže urychlit. Dávejte si však pozor, abyste šroub nepřetáhli, protože závit se může snadno strhnout – šroub by se pak mohl volně protáčet, aniž by držel díly pohromadě, doporučujeme radši klasické šroubováky.

Prostrčíme čep všemi Bogie a utáhneme s důrazem na hybnost - neutahujeme plně.

Po upevnění všech tří Bogie se přesuneme k upevnění držení elektroniky - pro baterii a Raspberry. Může to být trošku náročnější, klidně požádejte někoho o pomoc s držením pro uchycení šroubků. Ve videu je zmíněna orientace držení Raspberry.

Dále instalujeme serva pro steering (zatáčení, 180°) do konstrukce Bogie, dbáme na správnou orientaci vůči chassis. Serva však zprvu pojistíme pouze třemi šrouby viz shéma, kde jsou prázdná místa označena středem červených křížků - na tato místa přijde v budoucnu Bogie Cable Cover. Tentokrát se ujistěte, že je držák správně orientován - horní otvory pro šrouby by měly být blíže k výřezu pro porty v Chassis.


<img width="406" height="351" alt="image" src="https://github.com/user-attachments/assets/fea8d22c-d2a6-47a6-b555-ef2517bb6ea9" />



Po upevnění serv pro zatáčení se přesuneme k dalším - kontinuálním pro drive (jízdu). Prostrčíme kabel zespodu Bogie a po vztažení otvorem jej prodloužíme kabelem, který správně zapojíme (černá barva => černá, bílá => bílá) a tento kabel prostrčíme skrz Bogie Bearing dovnitř Chassis. Ihned po protažení kteréhokoliv serva dovnitř Chassis skrz Bogie Bearing je nutno kabel označit viz schéma. Značíme vždy číslem a písmenem - písmeno S a D jako zkratka pro Steer a Drive. Kdybychom značili zpětně je zde vysoká pravděpodobnost chyby značení, kvůli relativně malému prostoru v konstrukci.

Obecně je dobrým zvykem nejprve všechny šrouby jen lehce zašroubovat a teprve poté je jeden po druhém dotáhnout.


