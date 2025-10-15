# Interactive elements in de header

## Header
- Er is een hover aanwezig bij het logo van de website. Als je met je muis erover heen gaat dan wordt de opacity lager:
<img width="358" height="62" alt="image" src="https://github.com/user-attachments/assets/83658d0e-09f8-4d15-92ff-322059b3e131" />
<img width="373" height="66" alt="image" src="https://github.com/user-attachments/assets/539c99d9-062f-47bf-b1e6-3cada560afba" />

- De navigatie-punten hebben ook een hover:
<img width="564" height="58" alt="image" src="https://github.com/user-attachments/assets/7a884ec9-bdc3-45ef-9f14-1ac2cc30971a" />
<img width="543" height="52" alt="image" src="https://github.com/user-attachments/assets/cecd6995-307f-4327-9a1b-68b95208e41e" />

***

## Main
- Er is geen hover aanwezig op de linkjes "Les aanbod" en "Gratis proefles". Het zou beter zijn om een hover toe te voegen zoals:
`a:hover {
  background-color: white;
}
`
Wat wel goed is is dat er een cursor-pointer aanwezig is.

- De socials-linkjes hebben wel een hover dat aanwezig is, maar de hover lijkt bijna sprekend op de originele kleur ervan. Alleen als je heel goed kijkt kun je de hover zien, maar dan alsnog is het niet de best practice. Je zou dit kunnen oplossen door in code de hover een lichtere kleur aan te geven dan de originele kleur.
<img width="588" height="230" alt="image" src="https://github.com/user-attachments/assets/eee2cbe0-268a-464c-8c8d-b1c8d7801c12" />

***

## Footer
- In de footer heb je ook een aantal linkjes (e-mail, de socials logo's en designteam naam), maar je kunt niet duidelijk zien dat het om linkjes gaat (dat kreeg ik ook uit de lighthouse test). Het beste zou zijn om een hover toe te voegen eraan, dat er bijvoorbeeld een streepje onder het link komt wanneer je met je muis eroverheen gaat.
<img width="738" height="231" alt="image" src="https://github.com/user-attachments/assets/6f494d4b-270e-4648-b5f1-9d9189c514ec" />