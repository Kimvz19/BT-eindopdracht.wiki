## Proces van mijn project

<details>
<summary>melding schoolproject</summary>

Mijn doel voor de melding was dat het opviel en dat het aansloot bij de styling van NS.
Ik heb de kleur van meldingen en icon gekozen die zijn uitgekozen door de NS. De melding blijft in het midden 
* https://www.ns.nl/platform/fundamentals/icons.html

<img width="900" alt="Scherm­afbeelding 2025-03-20 om 19 31 06" src="https://github.com/user-attachments/assets/002a27bf-6dde-4942-bf97-634e3212a462" />

<img width="571" alt="Scherm­afbeelding 2025-03-20 om 19 34 28" src="https://github.com/user-attachments/assets/319b4d78-a3c4-4a99-be44-ed0f693c3207" />

***

</details>

### home page 
<details>
<summary>basis</summary>

***
De opzet van de home page is heel algemeen. Ik heb de banner in een article geschreven en daaronder staan 2 sections die de gebruiker meer informatie geven: 
* kopje 1) goed om te weten
* kopje 2) veelgestelde vragen

<img width="405" alt="Scherm­afbeelding 2025-03-20 om 19 38 46" src="https://github.com/user-attachments/assets/83c89820-9d09-4b70-8369-c55ef243a8b7" />

</details>

<details>
<summary>styling</summary>

***
Voor de styling heb ik het opgedeeld in delen:
* De algemene styling van de home page 
* article styling 
* @support als :has() niet werkt 
* media queries 


<img width="499" alt="Scherm­afbeelding 2025-03-20 om 19 44 07" src="https://github.com/user-attachments/assets/3e18b275-a71b-468f-8f71-485dbe21041f" />

<img width="435" alt="Scherm­afbeelding 2025-03-20 om 19 44 40" src="https://github.com/user-attachments/assets/170414d0-aeb8-4b25-8054-b99b187f8964" />

</details>

<details>
<summary>Experimenten & nieuwe bevindingen</summary>

***

Ik merkte tijdens het stylen dat ik het lastig vond dat de tekst niet mee schaalde dus heb ik gebruik gemaakt van calc clamp voor main zodat deze meeschaalt als de width & height veranderd. Ook heb ik gebruikt van @support not als :has() niet werkt! Dit heb ik nog nooit gebruikt, maar leuk om iets nieuws toe te voegen.

<img width="735" alt="Scherm­afbeelding 2025-03-20 om 19 47 54" src="https://github.com/user-attachments/assets/c6b15b36-b1ca-4782-9bfa-4fbd151d27f3" />
<img width="431" alt="Scherm­afbeelding 2025-03-20 om 19 48 58" src="https://github.com/user-attachments/assets/02fa7021-4046-464a-b654-d3d2ef2f611a" />



</details>

***

### form page
<details>
<summary>basis</summary>

***

Ik heb nog nooit gewerkt met forms. Ik had geen begin kennis over input type="..." enzv, dus ik was verbaasd over de kracht van html en hoeveel je eigenlijk kunt met alleen html en css. Ik ben veel workshops gaan volgen om meer kennis te verzamelen voor mijn project. 
<br>
<br>
De workshops die ik heb gevolgd:
* forms basics
* html & css validatie 
* invoker commands
* validation API 

<br>
Ik ben eerst de globale opzet gaan maken van de form. Ik wilde niet voor de input al patterns, max-length enzv toevoegen. Dit heb ik later gedaan, want ik wilde de basis van basis goed hebben met geen fouten in mijn html.

<img width="300" alt="Scherm­afbeelding 2025-03-12 om 10 47 46" src="https://github.com/user-attachments/assets/bc08b219-3c09-43ef-a16b-da361cc3afde" />

<img width="553" alt="Scherm­afbeelding 2025-03-20 om 19 59 52" src="https://github.com/user-attachments/assets/fc8869c2-697c-4b1f-833c-97bb89d24728" />

<img width="1023" alt="Scherm­afbeelding 2025-03-20 om 19 59 21" src="https://github.com/user-attachments/assets/99c377c5-36c8-4bf1-959a-4df40093269d" />

</details>

<details>
<summary>stylen</summary>

***
De styling heb ik na de basis opzet gaan opmaken. Ik vond dit super leuk om te doen. Ik ben ook zeker tevreden over het uiterlijk van de form. 

<img width="478" alt="Scherm­afbeelding 2025-03-20 om 20 30 40" src="https://github.com/user-attachments/assets/f7241406-8e89-4888-acf4-9f4faae4e268" />

<img width="751" alt="Scherm­afbeelding 2025-03-20 om 20 32 00" src="https://github.com/user-attachments/assets/bcb70bfa-caa6-4054-a630-8d3644e0155c" />


</details>

<details>
<summary>display:none & block</summary>

***
Ik heb in het form alle fieldsets geschreven. In css zet ik ze uit. In js koppel ik ze aan de radio buttons, dat ze zichtbaar worden. Ik vond dit de makkelijkste manier om het overzichtelijk te houden voor mij als de gebruiker. Als de js niet werkt, kunnen de gebruikers zien waar ze verder moeten en wat ze moeten invullen. 

<img width="807" alt="Scherm­afbeelding 2025-03-20 om 20 34 37" src="https://github.com/user-attachments/assets/ce0554cb-3fd9-4c2b-8f58-ff48e1fe291b" />

<img width="689" alt="Scherm­afbeelding 2025-03-20 om 20 32 59" src="https://github.com/user-attachments/assets/c714f1c8-0eb5-4536-88c9-44e3f855ae43" />

<img width="1088" alt="Scherm­afbeelding 2025-03-20 om 20 32 36" src="https://github.com/user-attachments/assets/a7062f75-cd22-4300-9850-6a20d5d3a635" />

</details>

<details>
<summary>validaties</summary>

***
De validatie vond ik het leukste van het hele project. Ik had van het begin al een idee van hoe ik het wilde weergeven. Ik heb 3 states gemaakt, met pennetje dat aangeeft dat je nog niks hebt gedaan in de input, vinkje als het is goedgekeurd en kruisje als het niet goed is. 

<img width="615" alt="Scherm­afbeelding 2025-03-20 om 20 36 32" src="https://github.com/user-attachments/assets/e31c926e-d697-4d49-b274-c36dcb3dbcf2" />

<img width="613" alt="Scherm­afbeelding 2025-03-20 om 20 36 45" src="https://github.com/user-attachments/assets/ee2e1a6a-1427-47d1-8fc6-1e60a5a46ed3" />

<img width="614" alt="Scherm­afbeelding 2025-03-20 om 20 37 04" src="https://github.com/user-attachments/assets/a34bee6a-2c17-4b46-9336-e9654cdf34c3" />


<img width="552" alt="Scherm­afbeelding 2025-03-20 om 20 35 01" src="https://github.com/user-attachments/assets/6c903b14-eb8c-423f-a1df-6501ae51ec7f" />

<img width="692" alt="Scherm­afbeelding 2025-03-20 om 20 41 40" src="https://github.com/user-attachments/assets/45aac5cb-a276-488d-8820-166fd8c255cc" />


</details>

<details>
<summary>invoker commands</summary>

***
Krijn had hier een workshop over gegeven. Ik heb het daarna toegevoegd aan mijn project! 1 voor de bsn nummer info geven & voor de submit button > 
<img width="886" alt="Scherm­afbeelding 2025-03-20 om 20 38 35" src="https://github.com/user-attachments/assets/60c09a67-d7a3-4951-a656-490521617ea0" />

<img width="948" alt="Scherm­afbeelding 2025-03-20 om 20 39 29" src="https://github.com/user-attachments/assets/dfe9da73-afea-47de-837a-bba6d741bfe6" />

<img width="530" alt="Scherm­afbeelding 2025-03-20 om 20 39 52" src="https://github.com/user-attachments/assets/969dd215-7170-4bde-bf2c-dab451d740eb" />

<img width="766" alt="Scherm­afbeelding 2025-03-20 om 20 38 49" src="https://github.com/user-attachments/assets/5a866faf-9063-46de-8dbf-4826a62d6819" />

</details>

<details>
<summary>data opslaan</summary>

***
Dit heb ik uitgewerkt met localstorage. lees meer op bij localstorage.
</details>

<details>
<summary> input type extra's </summary>

***

voor inputs met namen : 
<br>
* minlength 
* maxlength


maxlength voor voorletters : https://www.google.com/search?q=hoeveel+voorletters+kan+je+naam+hebben&rlz=1C5CHFA_enNL1019NL1020&oq=hoeveel+voorletters+kan+je+naam+hebben&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIHCAEQIRigAdIBCDY3MDNqMGo3qAIAsAIA&sourceid=chrome&ie=UTF-8

max length tussenvoegsels : https://www.vernoeming.nl/alle-333-voorvoegsels-tussenvoegsels-in-nederlandse-achternamen/#:~:text=Volgens%20een%20lijst%20van%20het,achternamen%20333%20verschillende%20tussenvoegsels%20voor.
<br>
De langste is de van der, 11 letters inclusief spaties.


Patterns voor de voornaam, tussenvoegsel en achternaam : https://chatgpt.com/share/67d166fd-12f8-8000-a3ee-b7d72ba46dab

<img width="859" alt="Scherm­afbeelding 2025-03-20 om 20 42 17" src="https://github.com/user-attachments/assets/b5efb007-4a37-412f-a711-e7608047078d" />


</details>

***


