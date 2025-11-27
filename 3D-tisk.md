# Požadavky na tiskárnu

**Minimální objem tisku:** 202 × 202 × 110 mm (x, y, z)

**Vícebarevná extruze:** Není povinná, používá se pouze pro drobné kosmetické úpravy.

Každá moderní tiskárna, která splňuje výše uvedené požadavky, by měla být schopná vytisknout ExoMy, protože byl navržen s ohledem na tisknutelnost.

ExoMy byl úspěšně vytištěn na následujících tiskárnách:

- Prusa MK4
- Ender 3 Pro  
- Ender 5 Pro  
- Snapmaker 2.0  
- Ultimaker 2+  
- Ultimaker 3  

# 3D tisk ExoMy

## 🛠 Doporučené nastavení tisku (na základě referencí projektu)

- **Filament:** PLA (pro jednoduchost a dostupnost) nebo PETG (pro vyšší odolnost a lepší mechanické vlastnosti). :contentReference[oaicite:4]{index=4}  
- **Tryska:** 0.4 mm :contentReference[oaicite:5]{index=5}  
- **Výška vrstvy:** cca 0.15 – 0.20 mm :contentReference[oaicite:6]{index=6}  
- **Výplň (infill):** ~ 20 % — u většiny dílů to stačí. :contentReference[oaicite:7]{index=7}  
- **Podpěry:** Součásti byly navrženy tak, aby většinou nepotřebovaly podpěry. U některých dílů je doporučeno podpěry vypnout nebo minimalizovat — to snižuje následnou potřebu opracování. :contentReference[oaicite:8]{index=8}  

> **Doporučení:** pro konstrukční části jako rám, podvozek a nosné části je lepší použít PETG pro vyšší pevnost a odolnost.

> Pokud plánujete používat ExoMy na přímém slunci nebo ve styku s vodou, doporučujeme použít jiný materiál, protože PLA se může změkčit při přímém slunečním záření. **PETG, ABS nebo Nylon** jsou vhodné alternativy při vyšších provozních teplotách nebo kontaktu s vodou.

**Spotřeba filamentů:** Teoreticky stačí 1,5 kg filamentu na celý ExoMy. V praxi se však vždy najdou některé neúspěšné tisky, takže filamentu bude potřeba více.

Díly byly navrženy tak, aby vyžadovaly co nejméně podpůrného materiálu (viz otvory ve tvaru kapky na podvozku). U některých dílů je proto nejlepší podpory úplně vypnout, aby se snížila zbytečná práce po tisku. Zkontrolujte **Excel tabulku**, která obsahuje doporučená nastavení tisku pro každý díl.

- MI_Printed_Parts_BoM  
- [Stáhnout PDF](#)  
- [Stáhnout nastavení tisku](#)

Všechny *.STL soubory včetně doporučených nastavení tisku najdete v souborech.

**Doporučení:** Proveďte testovací tisk kol, držáků kol a jejich montážních desek, než vytisknete všech šest. Stejně tak pro bogie a ložiska bogie.

---

# Orientace tisku

*.STL soubory by měly být orientovány tak, aby „nejrovnější“ plocha směřovala k podložce tisku. Tím se sníží potřeba podpůrného materiálu. Všechny díly byly navrženy s ohledem na optimální orientaci při tisku, takže věnujte pozornost orientaci.

**Speciální orientace:**

- **P28_Wheel_Bracket_Split (levé a pravé vedení)**  
  Tisk držáku kola v této orientaci výrazně zvyšuje jeho pevnost.

**Speciální nastavení:**

- Umístění podpory: pouze dotýkající se podložky (Touching Buildplate)

---

# Post‑processing

- Odstraňte **brim a podpory** po každém tisku.  
- Doporučeno je nejprve odstranit většinu brim kleštěmi nebo ručně a poté vyčistit hrany odjehlovačem.  
- Pokud se díly zdeformovaly, zkontrolujte, že stále pasují s ostatními částmi.

---

# Závity

**Šrouby** se používají pro montáž většiny dílů, protože zajišťují pevné a spolehlivé spojení.

**Přímé řezání závitu:**  
Většina otvorů je vytištěna bez závitu, aby šroub vytvořil závit při prvním zasunutí. Je to dostatečně pevné a snižuje post-processing, složitost tisku a počet dílů.

Nevýhody:

- Rozměry a fit mohou záviset na tiskárně, nastavení a materiálu.  
- Doporučeno vyzkoušet tisk bogie, ložiska, kola a držáku kola, aby se ověřilo, že rozměry sedí.  
- Pokud je nutné šroub vyjmout a znovu vložit, je důležité, aby byl detekován původní závit, jinak se vytvoří druhý závit, což oslabuje spojení.  

**Zjištění původního závitu:** Otočte šroub proti směru hodinových ručiček, dokud neuslyšíte a necítíte kliknutí, poté šroub utáhněte.

**Závitové vložky (Threaded Inserts):**  
Používají se u dílů s vysokým zatížením, které se mají často demontovat.  
V ExoMy jde o horní kryt nesoucí solární panely a hlavu. Vložené závitové vložky se instalují pomocí pájecího železa — nejprve na špičku, poté pomalu vsunout do dílu. Doporučeno vyzkoušet na testovacím tisku.

---

# Jednobarevný a vícebarevný tisk

**Jednobarevný tisk:**  
Všechny vícebarevné díly lze vytisknout i jednobarevně. Stačí použít soubor PARTNUMBER_CONFIGNAME.STL bez číselného označení na konci.

**Vícebarevný tisk:**  
Některé díly byly tisknuty s dual extrudery Ultimaker 3.  
- Primární barva: *_1.STL  
- Sekundární barva: *_2.STL  

V sliceru můžete kombinovat barvy, např. pro solární panely. ([návod pro CURA](#))


