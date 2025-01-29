# Projektin alkutoimet
Projektin aluksi luodaan repositorioon **virtuaaliympäristö komennolla** `python -m venv venv`. Ympäristö aktivoidaan `venv\scripts`-hakemistosta komennolla `.\Activate.ps`. Aktivoinnin jälkeen varmistetaan, että kätytetään venv:n python tulkkia. Sen varmistamiseksi voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivillä.

> :bulb: Jos et saa skriptiä suoritettua, muuta koneen asetuksia niin, että skriptien suorittaminen on sallittua. Se tehdään pääkäyttäjänä Powershell-ikkunassa komennolla `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`. Komento tarvitsee antaa vain kerran. Komento muokkaa Windows-ryhmäkäytäntöä (Group Policy) joka oletuksena estää Powershell-skriptien suorittamisen työasemassa. Windows-palvelimissa saa oletuksena suorittaa PS-skriptejä.

Virtuaaliympäristön luonnin jälkeen päivitetään pakettienhallintasovellus **pip** komennolla `python -m pip install upgrade pip`

Kun pakettien hallinta on päivitetty asennetaan **PySide6**:n kirjastot komennolla `pip install PySide6`. Uusien kirjastojen latausten jälkeen päivitetään `requirements.txt`-tiedosto komennolla `pip freeze > requirements.txt`. Muut sovelluskehittäjät voivat tämän jälkeen päivittää oman repositorionsa riippuvuudet komennolla `pip install -r requirements.txt`.

# Käyttöliittymätiedoston kääntäminen Python-koodiksi
Visual Studio Code -laajennus **Qt for Python** mahdollistaa `.ui`-tiedostojen automaattisen konvertoinnin. Jos laajennus ei käynnisty:

1. Sulje Visual Studio Code
2. Avaa se uudelleen
3. Tallenna ui-tiedosto QtDesignerissa uudelleen. Varmista, että tallennuskansio on VSCodessa projektin juurikansio
4. Kuittaa laajennuksen ilmoitusikkuna OK-painikkeella

Jos `_ui.py`-tiedostoa ei muodostu, sen voi myös tehdä komentoriviltä `pyside6-uic tiedosto.ui -o_ui.py`, jossa `tiedosto` on QtDesignerin käyttöliittymätiedoston nimi.

| Tiedosto | Käyttötarkoitus |
|---|---|

´barcode.py´ | Moduuli, joka muodostaa viivakoodin ja siihen liittyvät tarkisteet. Avaimenperien tulostamiseen.
´cipher.py´ | Moduuli, jonka funktioiden avulla salataan ja puretaan asetustiedostoissa olevat salasanat
´dbOperations.py´ | Moduuli, joka mahdollistaa tietojen lukemisen, tallentamisen ja muuttamisen tietokantapalvelimella.
´identityCheck2.py´ | Moduuli henkilötunnusten oikeellisuuden tarkistamiseen.
´sound.py´ | Moduuli äänipalautteen antamiseen
´settings.json´ | Tietokantapalvelimen asetukset on tallennettu JSON-objektiin.

Moduulit on tallennettu kirjastoksi kansioon ´lendingModules´. Jotta kansiota voi käyttää