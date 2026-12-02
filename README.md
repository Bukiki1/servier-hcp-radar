# Servier HCP Radar

Aplikace, kterou jsme připravili pro Servier v rámci projektu IPW 2026 na ČVUT. Spojí lékaře z CRM s pracovišti, kde předepisují, a z veřejných dat o receptech spočítá, jak velký je u každého lékaře trh, kolik z něj má Servier a jak ho oslovit. Výsledky ukáže v prohlížeči a připraví je i pro Excel a Power BI.

## Jak ji spustit
1. V části Releases (vpravo) stáhněte Servier-Radar.zip a rozbalte ho.
2. Do složky input dejte export z CRM a pojmenujte ho HCP_HCO_list.xlsx. Data z CRM v balíku nejsou.
3. Na Macu otevřete Terminal, napište `bash` a mezeru, přetáhněte do okna soubor start.command a stiskněte Enter. Na Windows stačí dvojklik na start.bat. Když Windows zobrazí varování, klikněte na Další informace a pak Přesto spustit.
4. Při prvním spuštění se doinstaluje vše potřebné, chvíli to potrvá. Aplikace se pak sama otevře v prohlížeči.

Postup pro Power BI je ve složce powerbi v souboru NAVOD_POWER_BI.txt.

---

**English:** Download Servier-Radar.zip from Releases, unzip it, put your CRM export into the input folder as HCP_HCO_list.xlsx and run start.command (Mac) or start.bat (Windows). The app opens in your browser.
