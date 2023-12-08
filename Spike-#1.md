# Spike nummer 1

Voor spike #1 heb ik het volgende concept gekregen om mee te experimenteren:

<img width="965" alt="Screenshot 2023-12-06 at 14 07 22" src="https://github.com/Siem-P/back-to-static-creative-coding/assets/64197688/05985568-f6ef-449c-987a-d59b50dc994b">


**Grotesque Abstract Gradient Card**

Hier heb ik inspiratie voor gezocht op Pinterest en een [board](https://nl.pinterest.com/siempostmus/creative-coding/) aangemaakt voor alle interessante pins.



Woensdag 6 december hebben we een kleine tussentijdse presentatie gehouden over de bevindingen.


## Gradient Blob

Ik ben hier mijn eerste ideetje gaan schetsen. Dat was een soort blob met een gradient er in. Ik wist dat hier hele complexe dingen mee kon gaan doen, maar ik wilde het eens proberen met alleen **border-radius**.

Dus ik heb even gelezen op MDN bij [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) en heb ik zo gelezen wat ik hier mee kan doen.

<hr>

## Grotesque font

Ik heb gezocht naar fonts die Grotesque waren en daar kwam ik [Work Sans](https://fonts.google.com/specimen/Work+Sans) tegen. Deze heb ik toegevoegd aan mijn voorbeeld. 

Dit is een google font dus ook ingeladen via HTML <link>.

### Schets
Ik heb een hele simpele schets gemaakt van mijn blobje, hierin heb ik een kleine visual laten zien en bepaalde CSS snufjes die ik nodig heb.

![image](https://github.com/Siem-P/back-to-static-creative-coding/assets/64197688/f9679e92-33ee-4e6f-83d7-46a91b8e80c0)

Ik had een normale `<div>` gebruikt, maar snel had ik al een `::after` gebruikt. Waarom? Dat moet ik nog even onderzoeken, maar ik wilde niet dat mijn element ruimte op ging nemen in het al kleine kaartje. Vandaar een ::after. Ik weet alleen niet of dit ook echt zo werkt.

Daarnaast heb ik een beetje gespeeld met de corners zoals te zien is op de foto. Uiteindelijk animeert de blob natuurlijk, dus zal het niet zo statisch zijn.


### Bouwen van de blob

In de blob heb ik een aantal css snufjes gebruikt om het werkend te krijgen zoals ik wilde experimenteren.

Zoals:
* ::after
* @keyframes
* border-radius (top-left/right && bottom-left/right
* transform (rotate)


Ik heb een standaard border-radius bepaald voor elke hoek, bij elke hoek heb je de linker en rechterkant van de hoek. Deze kan je aanpassen met bijvoorbeeld:

`border-top-left-radius: 50% 70%;`

Als je twee waardes meegeeft, dan verander je eerst de linkerkant van de top-left en met de tweede waarde de rechterkant van de top-left.


In de @keyframes is het mogelijk om de `border-radii (-meervoud voor border-radius)` een nieuwe waarde te geven. Als je dit dan in de keyframe een aantal keer veranderd, dan begint het blobje een beetje te leven.

In de pen is te zien hoe de HTML & CSS er verder uit ziet:
**https://codepen.io/siem-p/pen/wvNNmog**


## Gradient Wave

Als tweede experimentje heb ik een hele complexe SVG animatie in mijn codepen geduwd. Ik kan ook niet goed uitleggen hoe deze werkt. Maar ik vind het wel erg cool!

Generator voor SVG waves
https://svgwave.in/

![image](https://github.com/Siem-P/back-to-static-creative-coding/assets/64197688/067f616a-f887-4394-b094-76563925585c)
