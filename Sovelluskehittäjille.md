# Sovelluksen rakenne

Sovellus on Python 3.12 -versiolla kirjoitettu PySide6-sovellus. Sovellus on muutettu ajattavaksi tiedostoksi PyInstaller-ohjelmalla ja siitä on tehty NSIS-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositorioon. Mukana on myös PyInstallerin NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma
`user_ui.py` | Sovelluksen käyttöliittymä Python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`userUiRecources_rc.py` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc`| Sovelluksen resurssit, kuten kuvakkeet, QrDesigner-muodossa
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliittymään liittyvät kuvatiedostot
`sounds` | Sovelluksen äänitiedostot