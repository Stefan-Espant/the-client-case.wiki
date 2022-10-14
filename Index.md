## Analyseren
Tijdens de briefing heb ik veel vragen proberen te stellen om zo goed de wens van de klant te achterhalen.
We kregen als opdrachtnemers nog een aantal docuemten opgestuurd, waaronder de content excel-sheet en de styleguide. Deze zouden een grote rol hebben aankomende weken.

## Ontwerpen
Tijdens het schetseb heb ik goed mijn inspiratie uit de styleguide gehaald. 
<br><br>
<img width="360" alt="Schermafbeelding 2022-09-30 om 12 25 55" src="https://user-images.githubusercontent.com/89298385/193250644-3a7f133a-8953-48af-aa0c-5061e50ba5a0.png">
<img width="360" alt="Schermafbeelding 2022-09-30 om 12 26 01" src="https://user-images.githubusercontent.com/89298385/193250647-340d8630-d6ac-4c38-8af3-2f6af0f264e6.png">
<img width="360" alt="Schermafbeelding 2022-09-30 om 12 26 07" src="https://user-images.githubusercontent.com/89298385/193250657-1ce0910c-0bb2-467f-9dc7-4c1b18a7e663.png">
<img width="360" alt="Schermafbeelding 2022-09-30 om 12 26 17" src="https://user-images.githubusercontent.com/89298385/193250662-1adc41b0-824d-46a3-9780-317a063a3d08.png">
<img width="360" alt="Schermafbeelding 2022-09-30 om 12 26 23" src="https://user-images.githubusercontent.com/89298385/193250670-91a454dd-bfd9-4180-8653-d18c4a4ff447.png">
<img width="360" alt="Schermafbeelding 2022-09-30 om 12 26 30" src="https://user-images.githubusercontent.com/89298385/193250677-3db768f5-0e79-4265-9713-8a36edde8d6d.png">
<img width="360" alt="Schermafbeelding 2022-09-30 om 12 25 48" src="https://user-images.githubusercontent.com/89298385/193250624-6683cca2-4597-4054-9ce2-2f76cc144c8f.png">
<img width="720" alt="Schermafbeelding 2022-09-30 om 12 26 37" src="https://user-images.githubusercontent.com/89298385/193250882-acf51411-3d20-4e1d-bec1-e812602a6cdb.png">

Hieronder bevindt zich een link naar het document.
[schetsen.pdf](https://github.com/Stefan-Espant/the-client-case/files/9683278/schetsen.pdf)

<img width="960" alt="Schermafbeelding 2022-09-30 om 09 54 14" src="https://user-images.githubusercontent.com/89298385/193220593-3b0f11f4-8e3e-4153-ae64-3575a4be7651.png">
<img width="540" alt="Schermafbeelding 2022-09-30 om 09 54 36" src="https://user-images.githubusercontent.com/89298385/193220610-46d293b1-39c3-485d-8ccd-da2d82df1a6f.png">

Achteraf was ik zelf nog niet tevreden en was het onduidelijk hoe het totale plaatje er responsive uit zou zien.
Ik besloot opnieuw een schets te maken geïnspireerd op de eerste keuze en bracht bij deze wat meer context wat welk element is.

<img width="437" alt="Schermafbeelding 2022-09-30 om 11 54 51" src="https://user-images.githubusercontent.com/89298385/193245141-d0700936-e68e-4a57-baf0-79ca9ff5a013.png">
<br><br>
Nadat het schetsen heb ik intussen een statisch ontwerp in figma opgezet om zo duidelijk een beeld te geven hoe mijn schetsen in kleur eruit zouden komen te zien.

## Bouwen
Nadat ik mijn schetsen definitief had opgemaakt begon ik met de bouw van de landingspagina. Vanuit daar worden ook alle pagina's gelinkt. Ik begon eerst met de mobiele versie om de layout van dit device in orde te krijgen. 
<br><br>
Alle content die we nodig hadden voor de tool zat in een excel-bestand en kregen deze via Github doorgestuurd. Tevens de styleguide kon vanaf Github worden gedownload als PDF bestand. Deze stond centraal bij het ontwerpen en de bouw van de sitemap.
<br><br>
<img width="500" alt="Schermafbeelding 2022-10-13 om 12 35 29" src="https://user-images.githubusercontent.com/89298385/195574814-2c0fd7b0-b439-4d31-ba59-18d4f8ba65f2.png"><br>
<img width="900" alt="Schermafbeelding 2022-10-13 om 12 36 28" src="https://user-images.githubusercontent.com/89298385/195575024-acb12d87-621b-44a5-a515-f2a6cf394994.png">


## Integreren
Bij het uploaden van mijn werk ben ik de tel kwijt geraakt hoeveel keer ik heb lopen aanpassen en opnieuw pushen.
In de Readme heb ik overzichtelijk genoteerd waar mijn sitemap uit bestaat.

## Testen
Voor het testen heb ik een dag vrijgehouden in mijn planning om oneffenheden op te sporen en deze aan te passen. Ik vroeg meerdere studenten om mijn website te openen en vrij hun gang te laten gaan en te zoeken of zij problemen konden vinden. Deze oproep had ik ook in Discord geplaatst in het kanaal code-vragen.
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-13 om 11 55 42" src="https://user-images.githubusercontent.com/89298385/195566901-19972841-3ee3-41cb-9247-d884157a43ec.png">
<br><br>
Wat mij opviel waren de volgende punten:
<br><br>
### 1. De halverwege afgebroken header
Het bleek dat de header niet de volledige breedte van het scherm innam. `width: 90vw` ipv `width: 100vw`<br>
Deze bug trad alleen op bij laptops die op Windows draaiden.
<br><br>
<img width="900" alt="Schermafbeelding 2022-10-13 om 12 25 55" src="https://user-images.githubusercontent.com/89298385/195572758-d3f0b803-7903-40e0-b91d-e2543aa5364a.png">
<br><br>
### 2. De vullende paragraaf 
Op de pagina Robuust had de laatste paragraaf een breedte die langer was dan 12 woorden. <br>
Technisch gezien heeft de leeslengte van een zin een maximale breedte van 10-12 woorden om de aandacht van de gebruiker erbij te houden.<br>
Het bleek dat die paragraaf geen `<p>` element had om de tekst heen. Deze tag staat met de volgende instelling aangegeven dat bij een grotere breedte de zin word onderbroken en op de volgende regel word hervat: `max-width: 30em;`. Nadat ik de tag had ingesteld was deze error gefixt.
<br><br>
<img width="900" alt="Schermafbeelding 2022-10-13 om 12 28 14" src="https://user-images.githubusercontent.com/89298385/195573969-ab44c781-ae31-4ffa-973d-6fcadbd39847.png">
<br><br>
### 


