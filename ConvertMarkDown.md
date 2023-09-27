# Hoe kan je een markdownfile omzetten naar een ander type file

## Tools

### Pandoc
Om markdown te converteren naar een andere soort bestand gebruik ik volgende software pakketten:
* [**Pandoc**](https://pandoc.org/installing.html) is een cli-tool waarmee je markdown kan omzetten naar heel wat andere formaten (docx, LaTeX, PDF,... ) 
* [**MikTeX**](https://miktex.org/) is een TeX distributie die gebruikt wordt door Pandoc om documenten om te zetten

### Marktext

Installeren via chocolatey:

```powershell
choco install marktext
```

## Stappenplan

1. Installeer bovenstaande software
2. Herstart je PC om de PATH-variable goed te zetten
3. Update MiKTeX via de MiKTeX console
4. Open een Powershell-terminal
5. Geef volgend commando in:
```powershell
 pandoc "inputfile.md" --pdf-engine xelatex -o "testmarkdown.pdf"
```  
6. Bij een eerste poging zullen er nog wat pop-ups verschijnen om bepaalde dingen te installeren. Je kan een vakje uitvinken zodat je niet steeds opnieuw moet bevestigen.
7. Als alles goed gaat heb je je markdownfile nu omgezet naar pdf. Well Done!