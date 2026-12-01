# Servier HCP Radar

Lokální aplikace pro Servier CZ (projekt IPW 2026, ČVUT): páruje lékaře z CRM s pracovišti (IČP) a z veřejných dat o receptech (NZIP, SÚKL, NRPZS) počítá potenciál, podíl Servieru, segment a doporučený kanál. Výstupy: dashboard (CZ/EN), Excel s akčním plánem, tabulky pro Power BI.

## Stažení a spuštění
1. Vpravo v sekci **Releases** otevřete nejnovější verzi a stáhněte `Servier-HCP-Radar-ke-sdileni.zip` (184 MB).
2. Zip rozbalte.
3. **macOS:** otevřete Terminal, napište `bash ` a přetáhněte do okna soubor `start.command`, pak Enter.
   **Windows:** dvojklik na `start.bat` (při hlášce „Windows ochránil váš počítač“: Další informace → Přesto spustit).
4. Dashboard se sám otevře v prohlížeči na http://localhost:8765. První start si stáhne vlastní Python, trvá pár minut. Podrobnosti jsou v `START-HERE.txt`.

Potřeba je jen internet při prvním startu, žádná instalace ani admin práva.

---

**EN:** Download the zip from **Releases**, unzip, run `start.command` (macOS, via Terminal: `bash start.command`) or `start.bat` (Windows). The dashboard opens at http://localhost:8765. See `START-HERE.txt`.

Obsahuje interní data Servieru – repozitář je soukromý. / Contains Servier-internal data – private repository.
