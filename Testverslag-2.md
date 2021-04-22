# Testverslag #2

### Table of Contents

- [Proces](#proces)
- [Voorbereiding](#voorbereiding)
- [Testresultaten](#testresultaten)
- [Plan volgende week](#plan-volgende-week-1904)

## Proces

### Proces - Deskresearch

Ik heb mailcontact gehad met Darice en daarin heb ik haar gevraagd om te vertellen wat haar associatie is bij een aantal emoties. De uitslag hiervan heb ik hieronder weergegeven in een tabel:

| Emotie          | Associatie             |
| --------------- | ---------------------- |
| Verdrietig      | Corona pandemie        |
| Enthousiast     | Boek/fotografie/strand |
| Boos            | Validisme              |
| Verward         | Rubik's Cube           |
| Neutraal        | Grijs                  |
| Blij            | Natuur                 |
| Bang            | Ziekenhuis             |
| Verbaas/verrast | Verpakt cadeau         |
| Romantisch      | Bloemen                |
| Ongemak         | Massa mensen           |

Bovendien is Darice een persoon die kleuren niet in verband brengt met emoties, alleen bij neutraal. Darice is iemand die rationeel/logica gericht is. Tevens houdt Darice erg van de serie Friends.

Het idee voor test 2 is om een product te maken die Closed Captions geeft in combinatie met een illustratie die aangeeft hoe de sfeer/emotie in dat stukje is. Ik heb hieronder geschetst hoe dat er dan uitziet. De illustraties komen van de informatie van het mailcontact.

<img src="img/test2/concept/sketch-v1.JPG" width="400px">

### Proces - Product

:arrow_right: [Live demo](https://ralfz123.github.io/human-centered-design-2021/test-2/index.html)

Hetgeen wat ik wil testen is de emotie/het gevoel wat zij verwacht te zien bij een stukje tekst. Hierbij let ik op de voorwerpen/dingen die zij genoemd heeft in het interview. Op basis daarvan heb ik een aantal zinnen gemaakt. Je ziet steeds een stilstaand beeld van een film/serie en daaronder staat de Closed Caption. Naast de CC staat een illustratie van het gevoel dat er in de film speelt en wat Darice heeft als associatie met dat gevoel.

Ik ben benieuwd of deze illustratie ertoe doet om het gevoel te benadrukken van de film en of dit een toevoeging is voor Darice.

### Screenshots van het product

<img src="img/test2/app-1.png" width="600px">
<img src="img/test2/app-2.png" width="600px">
<img src="img/test2/app-3.png" width="600px">

## Voorbereiding

Bij deze test wil ik erachter komen of Darice de illustratie achter de CC snapt en of deze feature een toevoeging is voor haar. Ook zijn er een aantal vragen die ik Darice wil vragen tijdens de test; deze staan hieronder.

### Testvragen

1. Welk gevoel/emotie heb je bij elke zin?
2. Mis je wat?
3. Wat is er onduidelijk?
4. Vind je het fijn dat illustratie ernaast is moet het juist inline met de text?

### Aannames

- Ze herkent de illustratie en weet wat het gevoel/emotie/sfeer is van de scène
- Ze vindt de plek van de illustratie goed

## Testresultaten

De feedback die Darice gaf over elk stukje afbeelding + CC staat hieronder:

1. Icon valt uit de toon - IC kind - info mist van het liedje
2. Duidelijk! Jongens zij blij want holiday begint - (voor iemand die blind is)
3. Onduidelijk. misplaatst!
4. Snap ik wel! hoef niet uit te leggen. Ik zie z'n gezicht
5. Er is een sfeer, zie ik. Bijvoorbeeld: "Er is licht geroezemoes" of "Er wordt druk gesproken"
6. Wat wordt voor muziek wordt er gedraaid. ik zie dans!
7. Geluid is doof, ik zie nu wat er gebeurt.
8. Uitleg voor iemand die blind. Geluid WEL omschrijven
9. Toon wordt benadrukt, duidelijk!
10. Het is al duidelijk wat er hier wordt bedoeld. Dus CC + illustratie mogen weg

_Ik vind je concept te abstract, maar ik ben wel benieuwd wat het gaat worden!_ Aldus Darice.

<details>
<summary>Handige aantekeningen tijdens testmoment van groep Darice</summary>
1. Stan
- Ze vond het goed om emotie per zin or per paragraaf te hebben, als ook echt de hele zin of de hele paragraaf op die manier is uitgesproken.
- Ze wil niet dat er dingen bijgehaald worden die niet in het echt zijn gebeurd
- Per woord vond ze geen optie
- Darice weet wat verschil is van hoge en lage tonen. Denk hierbij aan een equalizer.

2. Sanne
   weergave naam kleur boven text balk

- houdt van meta info ernaast
- kleur gradient indicatie voor MUZIEK is nice!
- darkmode: donker nummer 3 - zwarte BG met witte border eromheen
- responsive: darkmode 3 - full view

3. Nathan B

- accesKeys gebruikt ze niet, wel handig om erbij te doen
- tab: focus outline aanstaan in CSS (focus state)

4. Rick

- betere interlinie doen
- Goed dat tekstballonnen links en rechts anders zijn uitgelijnd, want dan neem je het beter op"

5. Nathan N

- start/pauze knop moet werken
- Geen geduld om te wachten op ieder stukje (bij een podcast transcript)

6. Vincent

- font is goed; rood dik ("_FOll_")
- equalizer is onduidelijk
- kleur aangeven van gesproken woord
- uitgesproken: rood
- hardgesproken: cursive
  v2
- animatie wordt equalizer maar dan grotere basis
- "Dark suspense music playing :musicIcon: - titleMusic" (dolores, teddy)
  v3
- animatie van het inladen van tekst wilt Darice niet

7. Ben

- kleur voor emotie geven
- omslachtig --> dus kleine selectie kleuren voor paar emoties
- kleuren weg --> dan vetgedrukt met accent
- als er geen beeld is, dan emoji! (mag niet dubbelop zijn) `!important`
- emoji komt niet over als emotie -> moet duidelijke emoji zijn
- muziek erbij, dan mis ik het! Ik wil dat wel "horen"

8. Ik
1. icon valt uit de toon - IC kind - info mist van het liedje
1. duidelijk! Jongens zij blij want holiday begint - (voor iemand die blind is)
1. onduidelijk. misplaatst!
1. Snap ik wel! hoef niet uit te leggen. Ik zie z'n gezicht
1. Er is een sfeer, zie ik. Bijvoorbeeld: "Er is licht geroezemoes" of "Er wordt druk gesproken"
1. Wat wordt voor muziek wordt er gedraaid. ik zie dans!
1. geluid is doof, ik zie nu wat er gebeurt.
1. uitleg voor iemand die blind. Geluid WEL omschrijven
1. Toon wordt benaddrukt, duidelijk!
1. het is al duildelijk wat er hier wordt bedoeld. Dus CC + illustratie mogen weg

9. Merlijn

- teksten groter maken
- emoji moet gelijk staan aan emotie van hele tekstblok. Anders 2 emoties erbij
- cijfers maken het niet logisch, wordt denk ik irritant
- dan geen cijfers maar met naam van spreker vervangen
- alleen die tekstballon.

Closed Captions

- dikgedrukte is perfect: "_Come on!_"
- kleur van sprekernaam
- de ontwerper moet geen druk gaan voelen om elke zin te stylen. Veel zinnen worden normaal uitgesproken.
- Die OWH moet steeds kleiner worden.
- Denk aan het kleiner worden van de woorden.
- Geluid wil ik wel horen.
- als stil is, hoef je niks te laten zien.
</details>

### Conclusies

Na deze test ben ik er wel achterkomen dat Darice heel veel verstand heeft van Accesibility en UI Design. Bovendien heeft zij zelf bij bepaalde concepten helemaal voor ogen wat zij wil zien, zodat het voor mij als ontwerper moeilijk wordt om daar nog vanaf te wijken, omdat het wel haar verlangens zijn.

Hoewel Darice een paar illustraties herkende en handig vond in mijn concept (prioritise identity ), was dit volgens mij niet echt een succes. Overigens zag ik bij de anderen die een wat normalere vorm hadden, dat Darice wat comfortabeler mee was. Ook heb ik nog een aantal dingen wat handig is om mee te nemen in het concept:


- Darkmode zelf aan/uit kunnen zetten is een pre
- Illustratie achter de tekst is mooi
- Benadrukking van woorden/zinnen visueler maken (Visual Hierarcy)
- Bij CC van muziek --> visualiseren (Gradient kleurgebruik)
- concept 2 vincent
- Equalizer gebruiken voor toonhoogtes/benadrukken van woorden
- De ervaring menselijk houden, want dat vindt Darcice fijn

#### Ideeën

- Wanneer er geen tekst van een spreker is, maar andere geluiden, laat dan een gradient zien die de sfeer van het liedje visualiseert met de informatie van het liedje erbij.

- Als er een upcoming liedje is en dan gaat ineens de deur dicht... Dan dat visualiseren door middel van equalizer.

## Plan volgende week (19/04)
Dit ga ik doen:

Closed captions TEKST - nadruk op vette tekst
CC Sound - animeer/visualiseer

### Schetsen ideeën

<div>
<img src="img/test2/concept/boldText.JPG" width="400px" />    

Als er nadruk op een wordt ligt, dan wordt de tekst dikker. 
</div>

<div>
<img src="img/test2/concept/muziek.JPG" width="400px" />  
<img src="img/test2/concept/muziek-midfi.png" width="400px" />  

Bij muziek komt er een visualisatie over de video zodat je ziet dat het sound is. 
</div>

<div>
<img src="img/test2/concept/audio.JPG" width="400px" />  
<img src="img/test2/concept/audio-midfi.png" width="400px" />  

De equalizer geeft de toonhoogte van het geluid aan. Bijvoorbeeld als er iemand op deur klopt of een bal stuitert op de grond.  
</div>

_[Lees hier](https://github.com/ralfz123/human-centered-design-2021/wiki/Testverslag-3#proces) hoe ik dit heb aangepakt_