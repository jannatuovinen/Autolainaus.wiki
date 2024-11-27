# Salauskirjasto
Salasanoja ei pitäisi koskaan tallentaa sovelluksen asetuksiin **selväkielisessä (plain tex)**-muodossa. Pythom-kirjasto `cryptography`-mahdollistaa tiedostojen ja yksittäisten merkkijonojen salaamisen. Salatusta tekstistä käytetään termiä **salateksti (cryptotext)**. Salausta voidaan periaatteessa tehdä kahdella eri tekniikalla: **symmetrinen** tai **asymmetrinen** salauksella. Synkronista salausta eli ns. salaisen avaimen salausta tehdään siten, että salaamaton ns. selkoteksti muutetaan salakieliseksi kryptotekstiksi käyttämälälä salausfunktiota ja salausavainta. Salakielinen teksti muutetaan takaisin selkotekstiksi salausfunktion käänteisfunktiolla käyttäen samaa avainta.

> 🗝️ klassisin salaus lienee **Caesar** salaus, jota Rooman keisarin Julius Caesarin kerrotaan käyttäneen viesteissään roomalaisille sotapäälliköille. Esim. viestin sisältö on selkotekstinä "MOI" salausfunktiona on yhteenlasku (+) ja avaimena on luku 3. Salattaessa siirretään kirjaimia aakkosissa avaimen verran eteenpäin: "PRL" Viesti puretaan käänteisfunktiolla, joka on vähennyslasku (-) jolloin "PRL":stä saadaan alkuperäinen "MOI".

Asymmetrinen salaus taas perustuu funktioihin, joille ei ole olemassa käänteisfunktioita. Silloin salausta ei voi purkaa enää sillä avaimella, jolla salaus on tehty. Tarvitaan toinen funktio ja toinen avain, jolla salaus puretaan. Avainta, jolla salakirjoitetaan kutsutaan **julkiseksi avaimeksi (public key)** ja avainta, jolla purkaminen tapahtuu **yksityisavaimeksi (private key)** Teknologia perustuu matemaatikkojen Rivest, Shamir ja Adelman tekemiin aikaluku (prime number) tutkimuksiin.

## Cryptography-kirjasto
Kirjasto on ulkoinen kirjasto, joka asennetaan komennolla `pip install cryptography` ja se kannattaa saman tien pistää `requirements.txt`-tiedostoon. Kirjastossa on **Fernet**-salaus symmetriseen, esim. tallennettavien salasanojen, suojauksee. Asymmetriseen salaukseen voi käyttää **RSA**-salausta joka sisältää myös työkalut käyttäjän luotettavaan tunnistamiseen.

> :bulb: Tavanomaiseen sähköpostin ja tiedostojen salaukseen kannattaa käyttää **GPG-WIN**-sovellusta. Sen mukana tulee pdf-ohje, jossa on kerrottu hauskasti erilaisista salaustekniikoista ja niiden toiminnasta.
https://www.gpg4win.org/index/html

### Fernet-salaus
Kirjastosta löytyvästä `fernet`-moduulista löytyy `Fernet`-luokka, jonka avulla voidaan suorittaa salaaminen, salauksen purkaminen, sekä luoda oikean mittainen avain. Salaus käyttää tavukoodia (byte), jotta salausavaimen merkit ja salakirjoitettavan tekstin merkit ovat suoraan matemaattisesti yhdistettävissä loogisilla operaatioilla.

Seuraavassa esimerkissä on koodi, joka salakirjoittaa ja purkaa salasanan:

```python
# Fernet salauksen moduuli
from cryptography import fernet
Luodaan oikean mittainen salausavain
chipherKey = fernet.Fernet.generate_key()

# Määritellään salausalgoritmi käyttämään luotua avainta
chipher = fernet.Fernet(chipherKey)

# Määritellään teksti tavuiksi (8 bit)
plainPassword = b'Q2werty7'

# Suoritetaan salaus
encryptedPassword = chipher.encrypt(plainPassword)

print('Salatussa muodossa:', encryptedPassword)

# Puretaan salaus
decryptedPassword = chipher.decrypt(encryptedPassword)

print('Salaus purettuna salasana on', decryptedPassword)
```