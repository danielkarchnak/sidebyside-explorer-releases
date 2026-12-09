# SideBySide Explorer – vydání

Hotové verze aplikace **SideBySide Explorer**, dvoupanelového správce souborů pro Windows 11
po vzoru Total Commanderu. Tento repozitář obsahuje jen instalační balíčky, ne zdrojový kód.

## Instalace

1. Stáhněte **`SideBySide-Setup-<verze>.exe`** z nejnovějšího [vydání](../../releases/latest) a spusťte ho.
2. Průvodce nainstaluje aplikaci do `C:\Program Files\SideBySide Explorer`, přidá ji do nabídky Start
   a do Nastavení → Aplikace (odtud jde odinstalovat). Nastavení a oblíbené složky odinstalace nemaže.
3. Aplikace potřebuje [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (x64) –
   pokud chybí, instalátor nabídne stránku ke stažení.

Instalátor zatím není digitálně podepsaný, Windows SmartScreen proto může při prvním spuštění varovat
(„Další informace“ → „Přesto spustit“). Pravost ověříte kontrolním součtem ze souboru `.sha256`:

```powershell
Get-FileHash .\SideBySide-Setup-<verze>.exe -Algorithm SHA256
```

Přenosná verze bez instalace: `SideBySide-<verze>-win-x64.zip` (rozbalit kamkoli).

## Aktualizace

Aplikace jednou denně zkontroluje nejnovější vydání v tomto repozitáři a nabídne novou verzi.
Nic se nestahuje ani neinstaluje bez kliknutí uživatele. Stažený instalátor se ověří kontrolním součtem SHA-256.
