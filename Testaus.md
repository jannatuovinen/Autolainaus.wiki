# Sovelluksen testaaminen
Testit on sijoitettu omaan kansioon `tests`. Silloin, kun testit sijaitsevat muualla, kuin juurikansiossa, testikansioon luodaan `__init__.py -tiedosto, jotta Python-tulkki löytää tiedostot. Projektissa käytetään testaamiseen **pytest**-kirjaston työkaluja. Testausympäristö on määriteltävä ennen testien kirjoittamista. Jos määritystä ei kysytä automaattisesti, annetaan komento `ctrl + shift + P` ja syötetään hakuikkunaan `Python: ConFigure Tests`. Testauskirjastoksi valitaan `Pytest` ja testaushakemistoksi `tests`-kansio. Joskus saatetaan joutua asentamaan testauskirjasto uudelleen. Se tapahtuu komennolla `pip install pytest`.

## Testien kirjoittaminen
Testiä varten luodaan Python-tiedosto. Esim. kun testataan moduulin `cipher.py` toimintoja luodaan tiedosto `test_cipher.py`. Testitiedostojen nimen pitää alkaa `test_`-alkuliitteellä (prefix). Yksikkötestit 

