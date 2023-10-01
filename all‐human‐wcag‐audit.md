# 1. Lighthouse Audit
<img width="644" alt="Screenshot 2022-10-24 at 11 16 05" src="https://user-images.githubusercontent.com/106346778/197492311-2cd1c31c-5bcf-4a1a-a404-f55b310c8afd.png">

## Probleem

P1. Buttons do not have an accesible name:
 Toegankelijke namen zijn belangrijk omdat veel mensen web inhoud niet leesbaar kunnen waarnemen. Als mensen de leesbaar tekst niet kunnen waarnemen gebruiken ze een schermlezer, de lezer zet de tekst om in audio. Daarom is het belangrijk om een toegankelijk naam te schrijven voor de context.   

<img width="500" alt="Screenshot 2022-10-24 at 12 46 37" src="https://user-images.githubusercontent.com/106346778/197521644-6ec18c4c-9ebc-4ed3-920c-57a5f1527a7d.png">

<img width="300" alt="a btn-default" src="https://user-images.githubusercontent.com/106346778/197522227-d9d3b8f5-d2dd-421c-a91b-8faec96a3f80.png">


   P2: Links do not have a discernible name:
 De link tekst en alt text voor afbeeldingen moet waarneembaar zijn. Dit zorgt ervoor dat de navigatie ervaring voor screen readers beter worden. Het is belangrijk om alles semantisch te schrijven zodat de technologie voor screen readers beter wordt. 

￼
    P3: P3: Background and foreground Colors do not have a sufficiënt contrast ratio: Het lage contrast van de text zorgt ervoor dat het onmogelijk is voor veel gebruikers de text te lezen.


## Oplossing

O1: Ik heb de onderstaande code aangepast door gebruik te maken van de toegankelijke naam “menu”. Deze toegankelijk naam zorgt er dus voor dat de gebruikers die gebruik maken van schermlezer duidelijk kunnen achterhalen dat deze button dient voor het menu. 

`  <button type="button" class="k2Menu__toggleMenu" data-for="k2Menu__mobileMenuDropdown">Menu</button>`

O2: De link tekst wordt niet weergegeven. In de onderstaande codes heb ik gebruik gemaakt van het attribuut aria-label. Dit zorg ervoor de link een label krijgt.   

`<a href="https://www.knab.nl/contact" aria-label=“Contact”>  `

`<a href="https://www.knab.nl/zakelijk/betalen/mobiel-bankieren" aria-label=“mobiel-bankieren”>  <a href="https://bieb.knab.nl/" aria-label=“bieb”>  `

In de onderstaande link tags wordt door de developers van “Knab” zelf een alt attribuut met een waarde van niks weergegeven. Alt-tags worden toegepast op afbeeldingen.Wanneer een schermlezer naar een afbeelding navigeert, wordt de alt-tag voorgelezen aan de gebruiker, die de afbeelding op het scherm beschrijft. Maar de aria-label atribuut wordt niet op afbeeldingen toegepast, maar wordt meer gebruikt voor video's, grafieken, knoppen, hotspots, navigatie, etc.

  `<a href="https://www.facebook.com/knab.nl" target="_blank" aria-label=“Facebook”>  `

`<a href="https://twitter.com/@knab_nl?knbprm=MTEyMzE5NTQ5NS4xNjY2NjAyMjgwLShkaXJlY3…" target="_blank" aria-label=“Twitter”>  `

`<a href="https://www.linkedin.com/company/knab?knbprm=MTEyMzE5NTQ5NS4xNjY2NjAyMjgwL…" target="_blank" aria-label=“LinkedIn>  `

<img width="596" alt="Screenshot 2022-10-24 at 13 13 17" src="https://user-images.githubusercontent.com/106346778/197521869-b53a9c78-8b67-4ca3-8f20-a309bae9d938.png">

O3: Door gebruik te maken van het volgende contrast kleuren (L) is de tekst beter leesbaar. De WebAIM guidelines stelt voor om een AA(minimum contrast ratio of 4.5:1 for alle text ge gebruiken en voor grote tekst 120-150% voor de body text. De contrast ratio is momenteel 3.05 maar het moet een minimum contrast van 4.5 bevatten. Voor de AA heb ik 4.5 contrast gebruikt en voor de large AAA heb ik geen 7.0 gebruikt. 

<img width="308" alt="btn-secondary,  btn-white-" src="https://user-images.githubusercontent.com/106346778/197521490-6a9270f9-b0e0-4f6f-bf2b-ba2a5045c87b.png">

￼
Bronnen:
https://developer.chrome.com/blog/new-in-devtools-86/#accessible-color
 https://web.dev/color-and-contrast-accessibility/

# Handmatige test


## Keyboard testen
Als ik in de menubalk navigeer met de tab functie navigeert die door alle links als ik vervolgens op de “contact” pagina tab, dan kan ik niet door de pagina tab, terwijl in deze pagina wel interacties aanwezig zijn. In de “zoekfunctie” wordt ook geen interactie weergegeven.   Op de homepagina worden onder het kopje “zo helpen we je als zzp’er” geen tab functie weergegeven, terwijl hier wel in link a tag wordt gebruikt. Deze a tag zit wel in een <div> verwerkt.  Als hier readings voor gebruikt worden, zou de tab functie gebruikt kunnen worden. Er is JavaScript gebruikt om een <div> om te zetten in een mooie vervolgkeuzelijst, deze wordt niet automatisch in de tabvolgorde ingevoegd. Om een aangepast besturingselement focusbaar te maken kan er een tabindex="0". Worden ingezet. 
  De HTML is niet semantische ingedeeld, er worden veel divs gebruikt. Ook Voor de footer wordt er een div "class=footer" gebruikt, maar hier kan ook een footer HTML element toegepast wordt.  

Zoals je kan zien op de foto stop de tab functie bij “ik heb een vraag”  maar gaat de tab functie niet verder in de footer.  

<img width="500" alt="Screenshot 2022-10-25 at 14 07 13" src="https://user-images.githubusercontent.com/106346778/197792767-324824b5-9b42-449f-8016-4188455d6a3e.png">

Als ik het scherm verklein, dan werkt de tab functie niet als behoren. De tabfunctie werkt niet bij het "hamburger menu" en ook niet bij de "footer" terwijl hier juist de "contact" buttons worden weergegeven. 

<img width="500" alt="Screenshot 2022-10-25 at 16 03 52" src="https://user-images.githubusercontent.com/106346778/197795011-39a73f98-a15d-4a5c-a6cd-8ac4b334cc35.png">


## Screen readers 

Eerst heb ik onderzocht of elke afbeelding wel een “alt text” bevat en of dit wel de juiste beschrijving is. Hieronder heb ik een voorbeeld gekopieerd. Hieronder in de code was ontbrak eerst een alt tag, maar deze heb ik nu ingevoegd met de text”homestyle knab image”.  Interactieve elementen zoals links en knoppen geven hun doel aan. 

``<img loading="lazy" alt=“homestyle knap img src="/-/media/knab/public/homepage/persoonlijke-service.jpg?w=552&amp;la=nl&amp;hash=EE536677CFEAB137F5F454B951329B8413AB5144" style="width: 552px;">  ``

## interactive elements

Interactieve elementen zoals links en knoppen geven hun doel aan. 

## headings and landmarks

Ik heb gebruikt gemaakt van Control + option + u om door de headings en landmarks te navigeren. 
Knab heeft de webpage opgebouw met H1 H2 H3 structuur. Hierdoor wordt het overzichtelijk voor de screen readers. Ze mixen geen H-tag op basis van grote. Het mixen van H-tag kan ervoor zorgen dat de webpage geen geheel meer is. 

Tijdens het tijdens van de landmarks, bleek het main landmark te ontbreken. Tot nu toe is knab opgebouw uit de volgende landmark:
``Navigeer
Article
Article
Article``

De "main" mis en hierdoor kan de pagina minder goed navigeren met landmark door de 3 koppen, waar ook belangrijk links in worden weergegeven.

# 2. Handmatige test 

## Keyboard testen
Als ik in de menubalk navigeer met de tab functie navigeert die door alle links als ik vervolgens op de “contact” pagina tab, dan kan ik niet door de pagina tab, terwijl in deze pagina wel interacties aanwezig zijn. In de “zoekfunctie” wordt ook geen interactie weergegeven.   Op de homepagina worden onder het kopje “zo helpen we je als zzp’er” geen tab functie weergegeven, terwijl hier wel in link a tag wordt gebruikt. Deze a tag zit wel in een <div> verwerkt.  Als hier readings voor gebruikt worden, zou de tab functie gebruikt kunnen worden. Er is JavaScript gebruikt om een <div> om te zetten in een mooie vervolgkeuzelijst, deze wordt niet automatisch in de tabvolgorde ingevoegd. Om een aangepast besturingselement focusbaar te maken kan er een tabindex="0". Worden ingezet. 
  De HTML is niet semantische ingedeeld, er worden veel divs gebruikt. Ook Voor de footer wordt er een div "class=footer" gebruikt, maar hier kan ook een footer HTML element toegepast wordt.  

Zoals je kan zien op de foto stop de tab functie bij “ik heb een vraag”  maar gaat de tab functie niet verder in de footer.  

<img width="500" alt="Screenshot 2022-10-25 at 14 07 13" src="https://user-images.githubusercontent.com/106346778/197792767-324824b5-9b42-449f-8016-4188455d6a3e.png">

Als ik het scherm verklein, dan werkt de tab functie niet als behoren. De tabfunctie werkt niet bij het "hamburger menu" en ook niet bij de "footer" terwijl hier juist de "contact" buttons worden weergegeven. 

<img width="500" alt="Screenshot 2022-10-25 at 16 03 52" src="https://user-images.githubusercontent.com/106346778/197795011-39a73f98-a15d-4a5c-a6cd-8ac4b334cc35.png">


## Screen readers 

Eerst heb ik onderzocht of elke afbeelding wel een “alt text” bevat en of dit wel de juiste beschrijving is. Hieronder heb ik een voorbeeld gekopieerd. Hieronder in de code was ontbrak eerst een alt tag, maar deze heb ik nu ingevoegd met de text”homestyle knab image”.  Interactieve elementen zoals links en knoppen geven hun doel aan. 

``<img loading="lazy" alt=“homestyle knap img src="/-/media/knab/public/homepage/persoonlijke-service.jpg?w=552&amp;la=nl&amp;hash=EE536677CFEAB137F5F454B951329B8413AB5144" style="width: 552px;">  ``

## interactive elements

Interactieve elementen zoals links en knoppen geven hun doel aan. 

## headings and landmarks

Ik heb gebruikt gemaakt van Control + option + u om door de headings en landmarks te navigeren. 
Knab heeft de webpage opgebouw met H1 H2 H3 structuur. Hierdoor wordt het overzichtelijk voor de screen readers. Ze mixen geen H-tag op basis van grote. Het mixen van H-tag kan ervoor zorgen dat de webpage geen geheel meer is. 

Tijdens het tijdens van de landmarks, bleek het main landmark te ontbreken. Tot nu toe is knab opgebouw uit de volgende landmark:
``Navigeer
Article
Article
Article``

De "main" mis en hierdoor kan de pagina minder goed navigeren met landmark door de 3 koppen, waar ook belangrijk links in worden weergegeven.




