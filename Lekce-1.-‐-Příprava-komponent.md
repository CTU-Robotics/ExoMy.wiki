# Videonávod
Videonávod pro [1. Lekci - Příprava komponent](url)
# 3D Tisk

https://drive.google.com/drive/folders/1bGhguKLeA-hDELdGsJa-H2Xi3bmYBgII?usp=drive_link

Celkem budeme tisknout ze tří barev filamentu - černá, bílá a další libovolná, my použili tyrkysovou.
Komponenty, u kterých není poznámka tiskneme s výplní 20 %, podpěrami všude a s dvěma perimetry (defaultně v Prusa Slicer).

## Tyrkysový filament - nebo dle volby
**P01_Chassis** - výplň 30 %, perimetry 4, blokace podpěr v oblasti chlazení (hexagony) a na spodní části (logo) - podpěry zde díky orientaci hexagonů nejsou třeba, protože tiskárna je schopna úhel 45° hravě zvládnout. Při ponechání podpěr může být jejich odstranění složitější, ale pořád to jde zvládnout. U části s logem nám to usnadní proces odstraňování podpěr - tiskárna v tomto případě převis také v pohodě zvládá. Užití blokace můžete vidět na snímku níže.

<img width="1913" height="auto" alt="image" src="https://github.com/user-attachments/assets/c02fbfdc-6138-48fa-8dc5-e8db5467e2cd" />

* _**P02_Drill**_ - default
* _**P13_Port_Cover**_ - default 
* _**P20_Head**_ - default
* _**P33_Cam_Holder_Flat**_ - default


## Bílý filament

* _**P22_Eye_White**_ - default

## Černý filament

* _**P03_Bogie_Bearing**_ - výplň 30 %, perimetry 5, počet 3
* _**P04_Battery_Holddown**_ - default
* _**P11_Top**_ - default
* _**P12_Solar_Panel**_ - default, počet 2 (levý a pravý)
* _**P14_Raspi_Holder**_ - default, ale bez podpěr! (z důvodu malého průměru děr by bylo téměř nemožné podpěry odstranit, bylo by nutné je vyvrtat - jednodušším způsobem je podpěry vypnout), počet 2
* _**P15_DCDC_Holddown**_ - default
* _**P16_Bogie_Cable_Cover**_ - default, počet 2
* _**P17_Bogie_Cable_Cover**_ - default
* _**P18_Bogie**_- default, počet 2
* _**P19_Bogie**_ - default
* _**P21_Mast**_ - default
* _**P23_Eye_Pupil**_ - default, počet 2
* _**P26_Hat**_ - default
* _**P28_Wheel_Bracket_Split**_ - výplň 30 %, perimetry 5, počet 6
* **_P29_Wheel_Bracket_Fixing_Plate_** - výplň 30 %, perimetry 4, počet 6
* _**P30_Wheel**_ - výplň 30 %, perimetry 4, počet 6
* _**P32_Wheel_Fixing_Plate_U_Shape**_ - výplň 30 %, perimetry 4, počet 6
* _**P37_Wheel_Sleeve_Left**_ - default, bez podpěr (nejsou třeba), počet 3
* _**P38_Wheel_Sleeve_Right**_ - default, bez podpěr (nejsou třeba), počet 3

## Vybavení:
1) Páječka
2) Plochý šroubovák 
3) Drátěnka pro očištění páječky
4) Podložka
5) Závitové vložky:
    * 3x M5  
    * 19x M4
6) Pinzeta

## Komponenty:
* P01_Chassis
* P03_Bogie_Bearing
* P20_Head

## Požadavky na tiskárnu

**Minimální objem tisku:** 202 × 202 × 110 mm (x, y, z)

**Vícebarevná extruze:** Není povinná, lze tisknout i bez MMU a obdobných doplňků. Model je navržen, tak aby šel vytisknout jednobarevně.

Každá moderní tiskárna, která splňuje výše uvedené požadavky, by měla být schopná vytisknout ExoMy bez větších komplikací.

ExoMy byl úspěšně vytištěn na následujících tiskárnách:

- Prusa MK4
- Ender 3 Pro  
- Ender 5 Pro  
- Snapmaker 2.0  
- Ultimaker 2+  
- Ultimaker 3  

**Filament:** PETG (pro vyšší dodlnost a lepší mechanické vlastnosti) nebo PLA (pro lepší dostupnost). :contentReference[oaicite:4]{index=4}  

> **Doporučení:** pro konstrukční části jako bogie, chassis a nosné části je lepší použít PETG pro vyšší pevnost a odolnost.

> Pokud plánujete používat ExoMy na přímém slunci nebo ve styku s vodou, doporučujeme použít jiný materiál, protože PLA se může změkčit při přímém slunečním záření. **PETG, ABS nebo Nylon** jsou vhodné alternativy při vyšších provozních teplotách nebo kontaktu s vodou.

**Spotřeba filamentů:** Teoreticky stačí 1,5 kg filamentu na celý ExoMy. V praxi se však vždy najdou některé neúspěšné tisky, takže filamentu může být potřeba více. Při 100 % úspěšnosti je spotřeba kolem 1,3 kg.

**Doporučení:** Proveďte testovací tisk kol, Wheel Bracket Splits (držení kol) a Wheel Fixing Plates (montážní desky), než vytisknete všech šest. Stejně tak pro Bogie a Bogie  Bearing - u Bogie Bearing také doporučuje i vytisknutí jednoho zkušebního (klidně s méně perimetry a menší výplní) pro trénink zavádění závitových vložek.

---

# Orientace tisku

.STL soubory by měly být orientovány tak, aby „nejrovnější“ plocha směřovala k podložce tisku. Tím se sníží potřeba podpůrného materiálu. 
Všechny díly byly navrženy s ohledem na optimální orientaci při tisku, přesto doporučujeme tomu věnovat pozornost.

---

# Post‑processing

- Odstraňte **brim (límec) a podpory** po každém tisku.  
- Doporučeno je nejprve odstranit většinu brim kleštěmi nebo ručně a poté vyčistit hrany odjehlovačem či páječkou.  
- Pokud se díly zdeformovaly, zkontrolujte, že stále pasují s ostatními částmi.

---

# Závity

**Šrouby** se používají pro montáž většiny dílů, protože zajišťují pevné a spolehlivé spojení.

**Závitové vložky (Threaded Inserts):**  
Používají se u dílů s vysokým zatížením, nebo u dílů kde předpokládáme častější demontáž.  
V ExoMy jde o horní kryt nesoucí solární panely a hlavu. Vložené závitové vložky se instalují pomocí pájecího železa — nejprve na špičku, poté pomalu vsunout do dílu. Doporučeno vyzkoušet na testovacím tisku. Také dbejte na správný směr zavádění - ozubením směrem nahoru
