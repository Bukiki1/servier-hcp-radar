# Servier HCP Radar

Lokální aplikace pro Servier CZ (projekt IPW 2026, ČVUT): páruje lékaře z CRM s pracovišti (IČP) a z veřejných dat o receptech (NZIP, SÚKL, NRPZS) počítá potenciál, podíl Servieru, segment a doporučený kanál. Výstupy: dashboard (CZ/EN), Excel s akčním plánem, tabulky pro Power BI.

## Stažení a spuštění
1. Vpravo v sekci **Releases** otevřete nejnovější verzi a stáhněte `Servier-Radar.zip` (141 MB) a rozbalte ho.
2. **Vložte svůj export z CRM** do složky `input` a pojmenujte ho `HCP_HCO_list.xlsx` (listy Professionals, GPs, HCO_list). Interní data Servieru v balíku nejsou.
3. **macOS:** otevřete Terminal, napište `bash ` a přetáhněte do okna soubor `start.command`, pak Enter.
   **Windows:** dvojklik na `start.bat` (při hlášce „Windows ochránil váš počítač“: Další informace → Přesto spustit).
4. Dashboard se sám otevře v prohlížeči na http://localhost:8765. První start si stáhne vlastní Python a vše spočítá, trvá pár minut. Podrobnosti jsou v `START-HERE.txt`.
5. **Power BI:** po prvním spuštění je ve složce `powerbi` návod `NAVOD_POWER_BI.txt`.

---

**EN:** Download the zip from **Releases**, unzip, put your CRM export as `input/HCP_HCO_list.xlsx`, then run `start.command` (macOS, via Terminal: `bash start.command`) or `start.bat` (Windows). The dashboard opens at http://localhost:8765. Power BI guide: `powerbi/NAVOD_POWER_BI.txt` after the first run.

Balík obsahuje jen kód a veřejná data. / The package contains only code and public data.
