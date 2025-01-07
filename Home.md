# markdown-kieli
>Markdown-kielen avulla voidaan luoda dokumentteja, jotka sisältävät tekstejä, kuvia ja hyperlinkkejä. Muotoilu perustuu yksinkertaisiin muotoilumerkkeihin eli tageihin.  Kielen avulla tehtyjä dokumentteja voi upottaa **web-sivuille**. Myös suosittu ilmainen muistiinpanosovellus **Obsidian** perustuu Markdown-kieleen. 

![image](https://github.com/user-attachments/assets/8a5039a7-e65e-4ae6-a5e9-db456ec17239)

_Obsidian perustuu myös Markdown-kieleen._

## Obsidianin lataaminen
obsidian on ilmainen kotikäyttäjille ja voittoa tavoittelemattomien organisaatioiden jäseneille.
Sen voi ladata https://obsidian.md/.

# Powershell-oikeudet
Jotta voit käyttää visualstudio codessa virtuaaliympäristöjä tarvitset oikeudet **Powershell**-skriptien suorittamiseen. se tehdään Powershell-ikkunassa komennolla: `set-executionPolicy -executionpolicy remotesigned`.

## Koodilohkot
Koodilohkolle ei ole valmista painiketta. Koodilohko alkaa kolmella backs_backtick_-merkillää ja päättyy kolmeen _backtick_-merkkiin. Alkumerkkien perään voi kirjoittaa ohjelmointikielen nimen:

Esimerkki python kielestä

```python 
print('hippopotamus')
```

## Sarakkeen käyttö

| sarakeotsikko 1 | Sarakeotsikko 2 |
|---|---|
Arvo 1 | Arvo 2
Arvo A | Arvo B

# HTML-tagit
Markdown-koodin joukkoon voi myös kirjoittaa **HTML-koodia (Hyper Text Markup Language)**
Githubissa normaalit Markdown-kielen ylä- ja alaindeksit eivät toimi, vaan ne pitää korvata HTML-tageilla, esim:

Huoneen pinta-alal on 25 m<sup>2</sup>

H<sup>2</sup>O on veden kemiallinen kaava 

> :bulb: kätevä tapa tuottaa koodia on varastaa se kaverilta tai pistää github copilot varastamaan se. Näin saa tehdä!