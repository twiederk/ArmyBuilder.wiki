# Portable Version
Du kannst die portable Version von .NET herunterladen und verwenden:

- Lade die Binärdateien von [https://dotnet.microsoft.com/download/dotnet](https://eur02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdotnet.microsoft.com%2Fdownload%2Fdotnet&data=05%7C02%7CTorsten.Wiederkehr%40ing.de%7C08ac79bc462a4df73f2b08dcff3b8a8f%7C587b6ea13db94fe1a9d785d4c64ce5cc%7C0%7C0%7C638665878402219258%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=%2BmBNPXU3nqHI0Y8g59M3yHPYHnPJU72KMOwMp6l2nL8%3D&reserved=0) herunter
- Entpacke die Dateien in ein Verzeichnis deiner Wahl
- Setze die Umgebungsvariablen in der PowerShell:
```powershell
set DOTNET_ROOT=Pfad\zum\SDK\dotnet-sdk-version-win-x64
set PATH=Pfad\zum\SDK\dotnet-sdk-version-win-x64;%PATH%
set DOTNET_MULTILEVEL_LOOKUP=0
```