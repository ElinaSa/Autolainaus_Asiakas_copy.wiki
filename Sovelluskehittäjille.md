# Sovelluksen rakenne

Sovellus on **Python 3.12** -versiolla kirjoitettu **PySide6**-sovellus. Se on muutettu ajattavaksi tiedostoksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositorioon. Mukana ovat myös PyInstallerin NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma
`user_ui.py` | Sovelluksen käyttöliittymä Python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`userUiRecources_rc.py` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc`| Sovelluksen resurssit, kuten kuvakkeet, QrDesigner-muodossa
`currentCar.png`| Tiedosto, johon tallennetaan lainattaessa tietokannasta haettu auton kuva
`setting.json`| Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliittymään liittyvät kuvatiedostot
`sounds` | Sovelluksen äänitiedostot

## Moduulit
Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaoperaatiot: haku, lisäys, päivitys ja poisto
`cipher.py`| Tietokantayhteyden salasanan salaus ja purkaminen (json-tiedostosta)
`sound.py`| Sovelluksen äänipalautteen tuottamiseen tarvittavat metodit

## Tarvittavat kirjastot
Sovellus käyttää PySide6:n kirjastoja käyttöliittymän tuottamiseen. Tietokantaoperaatiossa käytetään **Psycopg2**-kirjastoa ja salauksessa **cryptography**-kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt`-tiedostosta.

## Toimenpiteet repositorion kloonaamisen jälkeen
Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Sovellus on kirjoitettu `Python 3.12.3`-versiolla. Sitä varten luodaan virtuaaliympäristö komennolla `python -m venv venv`. Jos koneessa on asennettuna oikea Python-versio, riittää, että virtuaaliympäristö aktivoidaan komennolla `./Activate.ps1` hakemistosta `venv\scripts`. Jos koneessa on useampia Python-versioita, virtuaaliympäristö luodaan komennolla `py -3.12 -m venv venv`. Virtuaaliympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että Visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä **Powershell**-komento `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen.

Kun virtuaaliympäristö on luotu ja otettu käyttöön, asennetaan tarvittavat kirjastot komennolla `pip install -r requirements.txt`. Sovelluksen toiminta testataan suorittamalla `user.py`.

# Sovelluksen muuntaminen ajettavaksi tiedostoksi
Sovellus muunnetaan ajettavaan muotoon **PyInstaller**-ohjelmalla. Ohjeet tehtävän suorittamiseen löytyvät hallintaohjelman repositoriosta (https://github.com/TiViOpetus/Autolainaus_hallinta/wiki/Sovelluskehitt%C3%A4jille#sovelluksen-muuttaminen-ajettavaksi-tiedostoksi).

# Asennusohjelman rakentaminen
Sovelluksen asentaminen tapahtuu **NSIS**-ohjelman avulla. Repositoriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennukskriptin rakentamiseen. Varsinainen asennusskripti on `user.nsi`. Asiakasohjelman repositoriossa (https://github.com/TiViOpetus/Autolainaus_Asiakas) on vastaavat asennusskriptit.

Asennusskripti käännetään asennusohjelmaksi joko NSIS-ohjelmassa valitsemalla **Compile NSI scripts**. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositorion `dist\administrative`-hakemiston sisällön ja tekemällä siitä zip-pakatun tiedoston ja käyttämällä NSIS-ohjelman toimintoa `Installer based on .ZIP file`.

Asennusskriptiin lisätään funktio, joka mahdollistaa ohjelman suorittamisen asennuksen päätyttyä. Ohjelma antaa koneen kaikille käyttäjille oikeuden päivittää `currentCar.png`-tiedostoa. Oikeus tarvitaan, mikäli sovellus asennetaan suojattuun hakemistoon, kuten `programfiles`.
