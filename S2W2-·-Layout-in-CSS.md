> Maandag 3 oktober 2022

## Analyseren
Vooraf heb ik goed naar het hoorcollege geluisterd en aantekeningen gemaakt.
Zo werd vertelt hoe het grid toegepast kan worden d.m.v. CSS en welke selectoren daarvoor nodig zijn.

## Ontwerpen
Allereerst maakte ik op papier de composities na en gaf deze dezelfde kleur. <br>Vervolgens Trok ik rechte lijnen om zo de vlak verdeling te bepalen en te tellen hoeveel kolommen en rijen er totaal zijn.<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 20 33 56" src="https://user-images.githubusercontent.com/89298385/194136228-6d1ae1ea-87a4-48e6-9702-b2d69d324537.png">
<br><br>
De eerste variant ontleedde ik de ontwerpen tot een breakdownschets.<br> Deze baseerde ik op de bestaande opzet en vulde deze in met de door mij bedachte stijlen.<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 20 35 07" src="https://user-images.githubusercontent.com/89298385/194136612-3827c4c2-8a17-441d-84d1-c6ea162e773a.png"><br>
<img width="400" alt="Schermafbeelding 2022-10-07 om 14 57 24" src="https://user-images.githubusercontent.com/89298385/194559305-df5d2bad-0dfb-410f-bc4f-79e3dca68182.png"><br>
<img width="400" alt="Schermafbeelding 2022-10-07 om 14 57 37" src="https://user-images.githubusercontent.com/89298385/194559336-25e44d0d-ddd4-415e-b987-4464011498d2.png"><br>
<img width="400" alt="Schermafbeelding 2022-10-07 om 14 57 30" src="https://user-images.githubusercontent.com/89298385/194559319-2950a06a-6115-4be4-8d9e-9160c5225a3a.png"><br>


## Bouwen
Halverwege het programmeren ontdekte ik de voordelen van het grid en de eenvoud daarvan.<br>
Dat doormiddel van `grid-area` het mogelijk was om een functie te geven aan een html element. Tevens het instellen met `grid-template-areas:` was het vrij eenvoudig de elementen uit te smeren over het grid.<br><br>

.html bestand<br><br>
![Schermafbeelding 2022-10-05 om 18 56 58](https://user-images.githubusercontent.com/89298385/194147277-9ccbdbb3-c4e9-4eb1-a661-d0f5f294471c.png)
<br><br>
.css bestand<br><br>
![Schermafbeelding 2022-10-05 om 18 58 14](https://user-images.githubusercontent.com/89298385/194147295-6e7897b4-e565-4b3a-a4f2-3f3154f9d03b.png)


## Integreren
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 15 43" src="https://user-images.githubusercontent.com/89298385/194246241-a8235fb4-4662-43fe-a4ce-37afe0f9ccf9.png">
<br>
De eerste layout was vrij eenvoudig. Omdat ik in het grid de eerste kolom en rij een fractie van 1 gegeven, krijgt die een vierkante verhouding.<br> Tegen deze layout liep ik niet tegen blokkades aan.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-1.html">Basis Layout 1</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 15 43" src="https://user-images.githubusercontent.com/89298385/194246244-302f0e40-059d-4bd3-ad9c-627704b052d4.png">
<br>
De tweede layout was nog makkelijker dan de eerste. <br>Omdat de compositie bestaat uit 1 kolom hoefde ik alleen de vier rijen te defineren.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-2.html">Basis Layout 2</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 16 07" src="https://user-images.githubusercontent.com/89298385/194246249-b5f41edc-4727-461a-a2f1-049778e1970b.png">
<br>
De derde layout ging de indeling compleet op zijn kop. De main sectie verscheen boven, <br>met vervolgens de footer daar tussen en onderin mocht ik de header samen met de nav op dezelfde rij neerzetten.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-3.html">Basis Layout 3</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 16 20" src="https://user-images.githubusercontent.com/89298385/194246250-2615e572-9e60-45ff-b911-e8fc1718f629.png">
<br>
Deze layout was erg eenvoudig om in verhouding te brengen. Nadat ik in zag dat de eerste kolom een 5e van het scherm bevatte en daarnaast een 1, wist ik gelijk het toe te passen in css.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-4.html">Basis Layout 4</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 16 33" src="https://user-images.githubusercontent.com/89298385/194246253-f919adf8-5f47-48eb-9df2-fdd1ca3d842d.png">
<br>
Toen ik eenmaal op stoom was, wist ik de vijfde ook gemakkelijk in elkaar te zetten. Ik verdeelde deze layout in 2 gelijke kolommen en ik zetten de footer in de tweede kolom beneden. Easy.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-5.html">Basis Layout 5</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-06 om 09 52 53" src="https://user-images.githubusercontent.com/89298385/194249456-2414f290-f617-4dab-8245-16dd7b6861f4.png">
<br>
De zesde layout is bijna symmetrisch, vanwege het feit dat de footer een stuk van de header afhapt. Dit voorbeeld had ik als laatste gefotografeerd.<br> 
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-6.html">Basis Layout 6</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 22 23" src="https://user-images.githubusercontent.com/89298385/194246255-bed74910-0b4e-49fd-9a14-ea1c7dcaef97.png">
<br>
Na zes layouts op te zetten, was de zevende bijna met mijn ogen dicht te maken. De navigatie neemt de volledige hoogte in beslag en alle andere elementen staan onder elkaar in de kolom daarnaast.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-7.html">Basis Layout 7</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 22 34" src="https://user-images.githubusercontent.com/89298385/194246258-928d80bf-d094-425a-bc06-13d80e8d22b8.png">
<br>
In tegenstelling tot layout nummer zes, is nummer 8 wel symmetrisch. De kolommen zijn allemaal even gelijk en in de hoogte bestaat de layout uit 2 rijen van 2/3.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-8.html">Basis Layout 8</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 22 48" src="https://user-images.githubusercontent.com/89298385/194246263-476bf11b-dce7-4e3b-b703-be18e41051da.png">
<br>
Bij nummer 9 is de vierkante verhouding van de kolom en eerste rij goed te zien in de header. Deze layout was ook de laatste van de basics. Ik heb deze makkelijk ervaren en heb veel potentie gezien in het gebruik van grid i.p.v. flexbox.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/basic-layout-9.html">Basis Layout 9</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 23 19" src="https://user-images.githubusercontent.com/89298385/194246265-ee553425-e3b1-4c46-9c48-760d5efd908c.png">
<br>
De eerste advanced layout leek moeilijker dan gedacht. In de eerste instantie leek het een uitdaging om de module flexibel te maken, maar uiteindelijk kon ik de nav een kolom naar links plaatsen en zo visueel hetzelfee resultaat generenen.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/advanced-layout-1.html">Advanced Layout 1</a>
<br><br>
<img width="400" alt="Schermafbeelding 2022-10-05 om 19 23 36" src="https://user-images.githubusercontent.com/89298385/194246266-2791dacd-672c-4279-bbd2-83a7597d2357.png">
<br>
Deze layout was voor mij persoonlijk een doorbraak nadat ik samen met Sander de Hont nogmaals naar zijn code meekeek en doormiddel van inspector de css aanpaste.<br>
<a href="https://stefan-espant.github.io/the-client-layout-in-css/src/basic/advanced-layout-2.html">Advanced Layout 2</a>

## Testen
Tijdens het testen kwam ik erachter dat er tussen de modules geen `gap` was toegepast en totaal niet ademden.<br>
Dit heb ik daarna toegepast op alle opdrachten.