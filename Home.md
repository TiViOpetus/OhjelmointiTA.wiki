# Python-kehitystyöaseman asennus

Kehitysympäristö on luotu VMWare-virtuaalikoneeseen. VMWare-versio on `16.2.4 build-20089737`

Virtuaalikoneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
RAM | 8 GB
HDD | 60 GB
CPU | 4 ydintä
NIC | VMWate NAT

## Käyttöjärjestelmä

Virtuaalikoneen käyttöjärjestelmänä on Windows 10 Enterprise 21H2 64 bit suomalisin maa-asetuksin.

Käyttäjätunnus: `MikaV`

Salasana: `Q2werty`

Käyttöjärjestelmän asennuksen lisäksi virtuaalikoneeseen on asennettu VMWare Tools

## Sovellukset

Sovelluskehitystyötä varten koneeseen on asennettu seuraavat sovellukset:

| Ohjelmisto | Versio | Käyttötarkoitus |
|---|---|---|
Google Chrome | 104.0.5112.81 (64-bit) | Selain
Mozilla FireFox | 103.0.2 (64-bit) | Selain
Draw.io Desktop | 20.2.3 | Piirto-ohjelma [https://github.com/jgraph/drawio-desktop/releases/tag/v20.2.3](https://github.com/jgraph/drawio-desktop/releases/tag/v20.2.3)
ShareX | 14.1.0 | Kuvaruutukaappaus ja kuvaeditointi [https://github.com/ShareX/ShareX/releases/tag/v14.1.0](https://github.com/ShareX/ShareX/releases/tag/v14.1.0)
Git | 2.37.2.2 | Versiohallinta [https://git-scm.com/downloads](https://git-scm.com/downloads)
Github Desktop | 3.0.5 | Versiohallinta [https://desktop.github.com/](https://desktop.github.com/)
Visual Studio Code | 1.70.1 | Koodieditori [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
Python | 3.9.13 | Ohjelmointikieli [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)


### Visual Studio Code:n asetukset

```
Destination location:
      C:\Users\MikaV\AppData\Local\Programs\Microsoft VS Code

Start Menu folder:
      Visual Studio Code

Additional tasks:
      Additional icons:
         Create a desktop icon
      Other:
         Add "Open with Code" action to Windows Explorer file context menu
         Add "Open with Code" action to Windows Explorer directory context menu
         Register Code as an editor for supported file types
         Add to PATH (requires shell restart)
```
Visual Studio Code vaatii lisäksi Git-ohjelmiston asennuksen, jotta versionhallinta toimii oikealla tavalla. Lisäksi on sallittava paikallisten PowerShell-skriptinen suorittaminen ilman sähköistä allekirjoitusta. Tämä tehdään käynnistämällä Windows PowerShell pääkäyttäjän oikeuksin ja antamalla seuraava komento:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned
```

### ShareX:n asetukset

```
Destination location:
      C:\Program Files\ShareX

Additional tasks:
      Additional shortcuts:
         Create a desktop shortcut
         Show "Upload with ShareX" button in Windows Explorer context menu
         Create a send to shortcut
      Other tasks:
         Run ShareX when Windows starts
```
### Python Visual Studio Codessa

Python vaatii joitakin laajennuksia toimiakseen kunnolla. Jotta käyttöjärjestelmän Python-asennus pysyisi puhtaana luodaan virtuaaliympäristö, johon lisäkirjastot asennetaan:

```powershell
python -m venv venv
.\Activate
```
`Activate.ps1`-komento löytyy hakemistosta `venv\scripts`. Sen voi hakea Explorer-näkymässä ja avata terminaalin hiiren 2-painikeella.