# Funktiokirjasto

Kirjaston funktioilla luodaan ja puretaan sanomia.

## Pura_sanoma-funktio

Funktion syntaksi
`luo_sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja):` 

* arvot: lista sanomaan kuuluvista mittaustuloksista
* alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki,jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jolla varmistetaan toimiva jakojäännös 

Esimerkkejä funktion käytöstä

'''python
    sanoma = luo_sanoma([3000, 4000, 5000, 0], '<', '>','|', 127)
    print(sanoma)

<3000|4000|5000|0|116|>
''' 
## Luo_sanoma

Funktion syntaksi
`luo_sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja):` 

* arvot: lista sanomaan kuuluvista mittaustuloksista
* alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki,jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jolla varmistetaan toimiva jakojäännös lasketaan

Funktio palauttaa arvolistan, virhekoodin ja virheilmoituksen

|- Koodi | Virheilmoitus | Syy 
|--|--|--|
0 | Data OK | Sanoma purettu onnistuneesti
1 | Alkumerkki puuttuu | Viestiä ei ole luettu alusta asti
2 | Loppumerkki puuttu | Viestiä ei ole luettu loppuun asti
3 | Sanoma ei sisällä tarvittavaa dataa, viestissa ainoastaan varmiste | Data, varmistussumma tai erotin puuttuu.
4 | Sanoma vahingoittunut, varmistussumma ei täsmää | Sanoma sisältö muuttunut siirron aikana

Funktion toiminta

![Vuokaavio funktion toimininnasta]
 

Funktion toiminta
Funktion käytöstä
''' python
  purettu_sanoma = pura_sanoma(sanoma, '<', '>', '|', 127)
    print(sanoma)
[['3000' , '4000', '50000' , '0', 