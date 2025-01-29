# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuntaminen `exe`-tiedostoksi
**PyInstaller**-ohjelmalla ja yksinkertaistuu. QtDesigner sisältää **Rescourse Browser**-työkalun, jonka avulla resurssitiedosto luodaan:

Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto.
Klikkaamalla kiintoavain kuvaketta saadaan näkyviin työkalu, jolla resurssitiedostot luodaan:

Luodaan uusi resurssitiedosto (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2).
Tämän jälkeen lisätään varsinaiset kuvatiedostot (3).

Resurssitiedosto kannattaa sijoittaa projektin juuri hakemistoon. Kuville voi määritellä oman kansion (`uiPictures`), jolloin juuren tiedostomäärä pysyy järkevänä. `Prefix / Path` on resurssitiedoston virtuaalinen kansio, joka mahdollistaa erilaisten resurssien ryhmittelyn. Kuvassa se on `pictures`. Työkalu luo juurihakemistoon tiedoston `userUiResources.qrc`. Käyttöliittymän kääntämisen jälkeen syntyy myös `userUiResources_rc.py`-tiedosto.

Tämän jälkeen resurssitiedostosta voi valita kuvia