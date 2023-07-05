# Wat is markdown?

* Markdown is een eenvoudige opmaaktaal gecreëerd door John Gruber in 2004
* Eenvoudig te lezen en schrijven in een gewone text editor
* Gemakkelijk omzetbaar naar **HTML**, en dus handig om te gebruiken bij het opmaken van tekst voor websites

# Waarom markdown?

* Elimineert HTML-tags
* Gemakkelijke opmaak (Vet, cursief, hoofdingen en lijsten)
* Eenvoudige omzetting van tekst naar HTML om zo op een eenvoudige manier inhoud te maken voor het WorldWideWeb.

# Tools voor Markdown

* **Visual Studio Code** met de Markdown All in One Extentie geïnstalleerd is een prima Markdown editor.  
Je kan in een splitscreen direct een preview zien van je markdown file. 

* De officiële Markdown Guide vind je [hier](https://www.markdownguide.org/)

# Syntax

## 1. Hoofdingen 

Met 1 of meerdere `#` kan je verschillende hoofdingen maken zoals in het onderstaande voorbeeld:

```Markdown
# H1
## H2
### H3
#### H4
##### H5
###### H6
```

# *H1*

## *H2*

### *H3*

#### *H4*

##### *H5*

###### *H6*


## 2. Lijnen

Met 3 of meer underscores of dashes creëer je een lijn:

```markdown
___
---
```
___
---

## 3. Paragrafen

Met 1 of meerdere blanco lijnen kan je een tekst opsplitsen in paragrafen. Het maakt niet uit hoeveel blanco lijnen je gebruikt, bij de omzetting naar HTML zal dit altijd resulteren in 1 enkele blanco lijn

```
Dit resulteert in slechts 1 blanco lijn 



```
*Dit resulteert in slechts 1 blanco lijn*



```
Dit is een lijn met een enter
maar dit resulteert niet in een enter in HTML. Wil je toch een nieuwe lijn bij het begin van een zin, dan moet je 2 spaties en een shift+enter gebruiken.  
Dan zal je wel op een nieuwe lijn beginnen.
```

*Dit is een lijn met een enter
maar dit resulteert niet in een enter in HTML. Wil je toch een nieuwe lijn bij het begin van een zin, dan moet je 2 spaties en een shift+enter gebruiken.  
Dan zal je wel op een nieuwe lijn beginnen.*

## 4. Quotes

Om een quote te maken in een tekstblok gebruik je een of meerdere '>'

```markdown
In deze tekst staat een quote:
> Dit is een quote
>> En dit is een quote in een quote
```
*In deze tekst staat een quote:*
> *Dit is een quote*
>> *En dit is een quote in een quote* 

Je kan quotes dus nesten

## 5. Accentueringen in een tekst

```
cursief = *cursief*

dikgedrukt = **dikgedrukt**

dikgedrukt cursief = ***dikgedrukt cursief***

doorstreept = ~~doorstreept~~

onderlijnt = <ins>onderlijnt</ins>

Alles = <ins>***~~Alles~~***</ins>

```
cursief = *cursief*

dikgedrukt = **dikgedrukt**

dikgedrukt cursief = ***dikgedrukt cursief***

doorstreept = ~~doorstreept~~

onderlijnd = **<ins>onderlijnd</ins>**

Alles = <ins>***~~Alles~~***</ins>

## 6. Lijsten

### a. Ongenummerde lijsten

```
* dit is een lijstitem
+ en dit ook
    * Dit is een genest lijstitem
        + Dit ook
```

* *dit is een lijstitem*

+ *en dit ook*
  * *Dit is een genest lijstitem*
    + *Dit ook*

### b. Genummerde lijsten

```markdown
Dit is een genummerde lijst:
1. item
2. item
3. item
```

*Dit is een genummerde lijst:*
1. *item*
2. *item*
3. *item*

**Note:** Als je niet wil dat dit omgevormd wordt tot een lijst kan je gebruikmaken van de het escapeteken \ :

```markdown
Dit is geen genummerde lijst:
1\. item
2\. item
3\. item
```
*Dit is geen genummerde lijst:
1\. item
2\. item
3\. item*

## 7. Links

### a. Inline links

Om een link te integreren in een tekst maak je gebruik van [] gevolgd door ().  
Tussen de vierkante haken plaats je de tekst die geassocieerd is met de link.  
Tussen de ronde haken plaats je de URL.  
Je kan de URL ook laten volgen door een tekst voor de tooltip die verschijnt als je met je muis over de link gaat.

```
Als je op [deze link](https://en.wikipedia.org/wiki/Lightweight_markup_language "Dit is de tekst van de tooltip") 
klikt kom je op de wiki van markdown terecht
```
Dit wordt:  

*Als je op [deze link](https://en.wikipedia.org/wiki/Lightweight_markup_language "Dit is de tekst van de tooltip") 
klikt kom je op de wiki van markdown terecht*

### b. Referenced links

Referenced links zijn links waarbij je de url niet direct meegeeft in de ronde haken, maar ergens anders in het document. Dit is handig om bv. al de links onderaan het document te groeperen. Hiertoe laat je het eerste paar vierkante haken volgen door een tweede paar met daarin een vrij gekozen ID. Onderaan kan je dan de url aan de ID koppelen op volgende wijze:


```
Als je op [deze link][link_ID] klikt kom je op de wiki van markdown terecht.

[link_ID]: https://en.wikipedia.org/wiki/Lightweight_markup_language 
```

*Als je op [deze link][link_ID] klikt kom je op de wiki van markdown terecht.*

[link_ID]: https://en.wikipedia.org/wiki/Lightweight_markup_language "Dit is de tekst van de tooltip"

### c. Snelle link

Je kan een url ook gewoon als link laten verschijnen door er de url te plaatsen tussen <>. 

```
<https://en.wikipedia.org/wiki/Lightweight_markup_language>
```
<https://en.wikipedia.org/wiki/Lightweight_markup_language>

### d. Link naar een header binnen een document

Als je een link wil naar een header, dan moet je de header-ID invoegen tussen de ronde haakjes. De header-ID maak je door rekening te houden met volgende regels:
1. Alle tekst omzetten naar lowercase
2. Alles wat geen tekst is verwijderen (leestekens, HTML, ...)
3. Spaties omzetten naar koppelteken (meerdere spaties = 1 koppelteken) 

```
Een link naar '### b. Referenced links' wordt:
[Referenced links](#b-referenced-links)
```
Een link naar '### b. Referenced links' wordt:
[Referenced links](#b-referenced-links)

## 8. Afbeeldingen

### a. Inline afbeeldingen 
Om een link te integreren in een tekst maak je gebruik van ![] gevolgd door ().
Tussen de vierkante haken plaats je de naam van de afbeelding en tussen de ronde haken plaats je de url van de afbeelding. Je kan de url ook laten volgen door een tekst voor de tooltip die verschijnt als je met je muis over de afbeelding gaat.

```
![Markdown symbool](https://raw.githubusercontent.com/dcurtis/markdown-mark/99572b4a4f71b4ea2b1186a30f440ff2fcf66d27/svg/markdown-mark.svg "Dit is de tekst van de tooltip")
```
![Markdown symbool](https://raw.githubusercontent.com/dcurtis/markdown-mark/99572b4a4f71b4ea2b1186a30f440ff2fcf66d27/svg/markdown-mark.svg "Dit is de tekst van de tooltip")

### b. Referenced afbeeldingen

Zelfde als [Referenced links](#b-referenced-links) maar dan met een '!' ervoor.



## 9. Emojis

## 10. Code

Je kan programma code weergeven in markdown door gebruik te maken van een codeblock. Dit doe je door 3 backticks te plaatsen op de lijn voor en de lijn na je code. Als je na de eerste backticks de programmeertaal specifieert, zal de juiste syntax highlighting toegepast worden.

```
    ```json
    {
      "voornaam": "Jeroen",
      "familienaam": "Courtens"
    }

    ```
```

wordt als volgt weergegeven:
```json
    {
      "voornaam": "Jeroen",
      "familienaam": "Courtens"
    }

```