- Score van de test (website van mijn gym: https://www.brotherhoodhaarlem.nl/):

<img width="609" height="265" alt="image" src="https://github.com/user-attachments/assets/d6c29828-2cfc-427a-a6af-c1e6fa591c60" />

- Kleurcontrast bij de footer is niet helder. Contrast is te laag waardoor het voor vele gebruikers lastig of zelfs onmogelijk is om de content te lezen. Ik zou dit in code aanpassen door de color van de teksten een witte kleur te geven net als bij de h1-tag in de footer.

<img width="331" height="213" alt="image" src="https://github.com/user-attachments/assets/4c863ace-5a77-4fa5-8151-4450eef9d056" />

<img width="616" height="346" alt="image" src="https://github.com/user-attachments/assets/e78eedbd-a629-4d78-bdc4-d53a2eae8c98" />

<img width="611" height="403" alt="image" src="https://github.com/user-attachments/assets/55630e36-e38c-4f20-86b0-9c063758b3e4" />

<img width="591" height="200" alt="image" src="https://github.com/user-attachments/assets/1fc6e622-9637-4f9a-b90a-c1aad4751406" />

- Naam van het designteam is een link en een link is afhankelijk van kleur om onderscheidend te zijn vergeleken met andere tekstjes op de website. Ik zou dit probleem oplossen door middel van een hover toe te voegen op de link. Wanneer je erover heen hovert met je huis komt er een horizontale rode-streep onder het link-tekstje te staan.

<img width="87" height="17" alt="image" src="https://github.com/user-attachments/assets/fe797afc-1471-4b56-8459-fdb5ac95251a" />

<img width="620" height="353" alt="image" src="https://github.com/user-attachments/assets/e439b243-bf26-48a6-a9a4-bbcb0d6fe940" />

- Heading-elementen zijn niet op volgorde in elkaar gezet. Tekst bovenin begint met h1 en onderste tekst eindigt met h5. Er worden veel heading-elementen overgeslagen. Ik zou dit probleem oplossen door i.p.v. h5 een font-weight te gaan gebruiken, zodat heading-elementen niet overgeslagen worden.

<img width="327" height="313" alt="image" src="https://github.com/user-attachments/assets/e80c42f7-32ca-43b2-89bd-2e0b1725973c" />

<img width="614" height="319" alt="image" src="https://github.com/user-attachments/assets/22d95cd0-1ce4-41ff-bd35-7fe09cdd4b12" />

## Passed audits
<img width="734" height="448" alt="image" src="https://github.com/user-attachments/assets/26d4b4ab-e6a5-498c-9516-d04ab8463877" />
<img width="724" height="451" alt="image" src="https://github.com/user-attachments/assets/4c0f52b5-963a-4a77-9acf-621dfac81f7d" />
<img width="758" height="239" alt="image" src="https://github.com/user-attachments/assets/5240707d-eb67-413a-9f28-3d74ec6fdf92" />

## Uitleg
- aria- attributes match their roles:
  De ARIA-attributen passen goed bij de onderdelen waarop ze staan.

- aria-hidden="true" is not on the <body>:
  De hele pagina is niet per ongeluk onzichtbaar gemaakt voor schermlezers.

- roles have all required aria- attributes:
  Alle elementen met een rol hebben ook de juiste extra informatie.

- aria- attributes have valid values / are valid and not misspelled:
  Er zijn geen typefouten of verkeerde waarden in de ARIA-attributen.

- ARIA attributes are used as specified for the element's role:
  ARIA wordt op de juiste manier gebruikt en niet verkeerd toegepast.

- Uses ARIA roles only on compatible elements:
  Er staan geen ARIA-rollen op elementen die dat niet ondersteunen.

- Deprecated ARIA roles were not used:
  Oude of verouderde ARIA-rollen zijn niet gebruikt.

- Image elements have alt attributes:
  Elke afbeelding heeft een alt-tekst voor toegankelijkheid.

- Image elements do not have alt attributes that are redundant text:
  De alt-tekst herhaalt niet wat er al in de tekst staat.

- Document has a <title> element:
  De pagina heeft een titel in de browser-tab.

- html element has a lang attribute (and valid value):
  De taal van de pagina is goed ingesteld, bijvoorbeeld lang="nl".

- frame or iframe elements have a title:
  Ingesloten frames hebben een titel zodat schermlezers weten wat erin zit.

- Links have a discernible name:
  Alle links hebben een duidelijke tekst en niet alleen een icoon zonder naam.

- Lists contain only <li> elements:
  In lijsten staan alleen list items en geen vreemde elementen.

- List items are contained within <ul>, <ol> of <menu>:
  Alle li-elementen zitten netjes in een lijst en niet los in de HTML.

- Touch targets have sufficient size and spacing:
  Knoppen en links zijn groot genoeg om makkelijk aan te tikken.

- Skip links are focusable:
  De “skip to content”-link werkt en je kunt er met tab naartoe.

- user-scalable="no" is not used in the meta viewport element:
  Gebruikers kunnen inzoomen; de site blokkeert dat niet.