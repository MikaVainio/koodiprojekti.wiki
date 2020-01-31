# Koodikirjasto
Näillä sivuilla kerrotaan, miten kirjaston moduleita ja funktioita käytetään.

![Käyttöliittymän värit](https://github.com/MikaVainio/koodiprojekti/blob/Development/docs/Kayttoliittyma.png)

`SELECT *`-komennolla valitaan tietokannan taulun kaikki sarakkeet

```sql
SELECT *
FROM dbo.asiakkas
WHERE id = 123;
```
Edellisessä koodikatkelmassa haettiin yksittäisen asiakkaan tiedot.
