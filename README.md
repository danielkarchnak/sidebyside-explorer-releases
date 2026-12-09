# SideBySide Explorer – vydání

Hotové verze aplikace **SideBySide Explorer**, dvoupanelového správce souborů pro Windows 11
po vzoru Total Commanderu. Tento repozitář obsahuje jen instalační balíčky, ne zdrojový kód.

## Instalace

1. Nainstalujte [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (x64).
2. Stáhněte `SideBySide-<verze>-win-x64.zip` z nejnovějšího [vydání](../../releases/latest).
3. Ověřte kontrolní součet (soubor `.sha256` u vydání):
   ```powershell
   Get-FileHash .\SideBySide-<verze>-win-x64.zip -Algorithm SHA256
   ```
4. Rozbalte do `%LOCALAPPDATA%\Programs\SideBySide` a spusťte `SideBySide.exe`.

## Aktualizace

Aplikace jednou denně zkontroluje nejnovější vydání v tomto repozitáři a nabídne novou verzi.
Nic se nestahuje ani neinstaluje bez kliknutí uživatele. Stažený balíček se ověří kontrolním součtem SHA-256
a předchozí verze zůstane uložená vedle pro případný návrat.
