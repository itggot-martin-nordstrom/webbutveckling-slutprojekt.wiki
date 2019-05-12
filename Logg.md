## Utvärdering
###Vad är jag extra nöjd med?
* Jag är stolt över att ha lärt mig att göra en databas, bygga upp den, hämta data från den och få en komplett sida av det.
* Jag är stolt över min SCSS då den funkar precis som jag tänkt mig och har några lösningar som jag tycker är väldigt smarta. Indelningen, article-bakgrunden, variablerna mellan de båda sidorna och att hämta variabler för att använda dem i min styling; allt med min SCSS känns väldigt bra.
### Om jag hade haft mer tid, vad hade jag gjort mer/annorlunda?
* Jag hade försökt använda mig av partials, för att man inte ska behöva läsa in alla 151 bilder på en gång. Det tar alltför lång tid att ladda sidan för tillfället så det hade varit ett sätt att optimera. 
* Databasen är inte fylld med relevant data, så om jag hade haft mer tid och ork skulle jag fylla den för att göra en komplett pokedex. 
* Små grejer som att inte ha "X line" på pokemon som inte har utvecklingar eller som hör ihop på andra sätt än bara utvecklingar. Att göra undantag där det behövs helt enkelt.
* Ha en snabbnavigation på index-sidan för annars tar det ett år att gå igenom.

## 12 maj, 2019
### Vad gjorde jag idag?
* Laddade ner alla bilder för sidan.
* Färdigställde databasen med färger, namn och line. Index-sidan är därmed färdigställd förutom pokemon_intro. Den sattes till en lorem-text.
* Jag har spelat in en uppvisning av sidan och skrivit kommentarer till den.
### Vad gick mindre bra och hur löste jag det?
* Jag hade varken tid eller ork att färdigställa databasen helt, d.v.s sätta in all information, ännu mindre korrekt information.

## 9 maj, 2019
### Vad gjorde jag idag?
* Stilade om väldigt enkelt till större sidor.
### Vad gick mindre bra och hur löste jag det?
* Jag fick inte så mycket annat gjort utöver det.
* Min navigation på index-sidan fungerar fortfarande inte
### Vad ska jag göra nästa gång?
* Stila om fler saker på sidorna för större enheter.
* Fylla min databas med färger, namn, beskrivningar, o.s.v

## 8 maj, 2019
### Vad gjorde jag idag?
* Färdigställde pokemon-sidan genom att lägga in statistik i min databas, anropa värdena likt jag gjort med bakgrunder för att få bredderna att variera med värdet.  
### Vad gick mindre bra och hur löste jag det?
* Det tog ett tag att hitta ett bra sätt att få bredderna att variera. Till slut blev det #{stat / 1.2}" för att det maximala värdet på stapeln skulle vara  120. stat[i].style.width = stat[i].attributes.stat.value +'%' plockar värdet och gör om det till procent som i sin tur sätts till linjens bredd. Jag hittade idén online men den gjorde det jag tänkte mig ändå.
* Jag försökte göra en snabbnavigation på index-sidan men min JS fungerade inte som jag hade tänkt och ligger därför på is för tillfället.
### Vad ska jag göra nästa gång?
* Förhoppningsvis stila om sidorna för större enheter.
* Fylla min databas med färger, namn, beskrivningar, o.s.v

## 30 april, 2019
### Vad gjorde jag idag?
* Jag har stylat knappar på min hemsida utifrån variablerna jag har skapat. Endast för mobil för tillfället.
* Justerat vissa storlekar från senaste gången jag jobbade.
* Lagt till ikoner från Googles Material Icons i artiklar och i knappar och fixat stylingen för dem.
* Lagt till en to_top-knapp på pokemon-sidan och fixat JS som tar dig till toppen av sidan.
### Vad gick mindre bra och hur löste jag det?
* Jag ville använda mig av position: sticky för min section--header på pokemon-sidan men den funkade inte. Problemet var att texten tog upp hela rutan i mitt grid. För att lösa det satte jag min h2 i en div för att den skulle ta hela höjden så att h2 kunde utgå ifrån en förälder.
### Vad ska jag göra nästa gång?
* Lägga till alla JS-funktioner som jag tänkte använda mig av på sidan.
* Eventuellt börja styla för större enheter.
* Eventuellt skapaa en snabb-navigation på index-sidan.

## 26 april, 2019
### Vad gjorde jag idag?
* Skrev ruby-kod som hämtade värden ur min databas och satte in dem på min hemsida. Fyllde ut min databas där det behövdes och satte in testvärden för en Pokémon
* Började styla min hemsida lite lätt. Byggde upp ett SCSS-nätverk och byggde ut två separata SCSS-filer för sidorna index och pokemon, samt en main.scss. På den satte jag upp en --watch som kompilerade och genererade CSS-kod i en fil i public-mappen. De olika filerna består främst av variabler som sedan anropas och sätts in i main.scss då det finns liknande data på de båda sidorna, men storlekar och ordning kan skifta.
### Vad gick mindre bra och hur löste jag det?
* Jag har inte fyllt ut min databas än men det kommer att göras sist då det är viktigare att all information syns och stylingen är rätt. Stylingen kan vara lite svår att genomföra just eftersom innehållet på de båda sidorna inte varierar så mycket. Därför skapade jag variabler för de båda sidorna och skriver över eller delar upp värdena på de båda sidorna där de skiftar. Se ovan. Jag har en ungefärlig utgångspunkt i en Adobe XD-prototyp som jag har skapat vilket underlättar till stor del. 
* Bakgrundsfärgerna kändes för intensiva, men var skrivna i hexadecimaler så att rgba() inte var en lösning i min CSS. Istället för att ändra värdena i databasen till ljusare eller blekare toner (vilket jag inte orkade just då) skapade jag ett ::before-element och satte färgen på den med en opacity på 0.2 för att få den att smälta in med bakgrunden.
### Vad ska jag göra nästa gång?
* Fortsätta styla min sida så att den ser bra ut med standardtext.
* Om jag hinner, bygga ut stylingen till tablet och desktop också.

## 25 april, 2019
### Vad gjorde jag idag?
* Bytte från .erb till .slim och fixade så att ingenting förändrades
* Lärde mig lite mer om webbserverprogrammering
* Byggde ut pokemon-sidan med sections efter att jag skapade nya kolumner i min databas
* Förberedde för att byta till SCSS eller SASS
### Vad gick mindre bra och hur löste jag det?
* Jag har fortfarande inte löst min JS, men jag kommer nog istället använda piltangenterna eller knappar på hemsidan istället.
* Jag har bestämt mig för att inte bygga upp sidan i partials på min sida. Det viktigaste med det här projektet är användningen av databaser.
### Vad ska jag göra nästa gång?
* Fylla ut min databas
* Starta styla min sida

## 11 april, 2019
### Vad gjorde jag idag?
* Gjorde om från origin_pokemon i min databas till line_starter och kompletterade den med pre_evolution.
* Lagt till en ny selektor @pokeline för att lättare kunna hitta det jag letade efter.
* Lagt till bakgrundsfärger i min databas för att lära mig och testa hur det funkar och om det går att använda.
* Läst på om JS smooth-scroll.
* Jag försökte hitta ett sätt att utarbeta min sida på så att jag kan ha alla animationer och övergångar som jag vill kunna ha på sidan.
### Vad gick mindre bra och hur löste jag det?
* När jag skapade min nya selektor dök den inte upp. För att lösa detta använde jag mig av p för att hitta den i konsolen. 
* När den i sin tur gav felaktig data behövde jag läsa på om index och börja från början för att hitta exakt det jag letade efter.
### Vad ska jag göra nästa gång?
* Bygga upp min sida med partials så att jag kan bygga upp allt på en sida för att kunna ha animationerna jag vill ha.
* Komma på alla parametrar jag ska använda och lägga in dem i min databas.

## 10 april, 2019
### Vad gjorde jag idag?
* Lärde mig om helpers
* Skapade en funktion som tog id av pokemon och gjorde om den till de tresiffriga som jag vill ha
* Implementerade siffror och namnen på pokémon på de sidorna som jag ville ha dem på.
### Vad gick mindre bra och hur löste jag det?
* Jag hade lite svårt att komma igång och komma ihåg allt som jag hade arbetat med sist. Därför läste jag på om sinatra och testade mig fram med olika värden i min .erb .
### Vad ska jag göra nästa gång?
* Fortsätta bygga ut hemsidan och kunna ha tillgång till all data som jag behöver för att sedan kunna lägga på CSS. Om jag hinner, byta till SCSS/SASS och från HTML.erb till .slim .

## 4 april, 2019
### Vad gjorde jag idag?
* Blev introducerad till slutprojektet.
* Brainstormade idéer med andra klasskamrater om generella lösningar (minimalism, fokus på animationer, fokus på JS, etc). Jag pratade dessutom med David om vilka funktioner man skulle kunna använda (databas) och hur man skulle kunna implementera dem på sidan och saker att tänka på.
* Valde temat för sidan: Pokédex.
* Jag har testat olika lösningar i XD och vet ungefär vilken riktning jag vill ta det
### Vad gick mindre bra och hur löste jag det?
* Det tog ett tag att bestämma temat på sidan. Jag ville använda mig av en ordentlig databas på ett sätt eller annat, och ungefär hur sidan skulle se ut. Genom att testa olika saker i XD bara för att komma igång så fick jag idén. 
### Vad ska jag göra nästa gång?
* Fortsätta med designen på hemsidan och testa mig fram tills jag hittar något som jag gillar. Förhoppningsvis färdigställa den så att jag har något att utgå ifrån efter det när jag ska börja utveckla. 
* Bygga upp databasen lite smått för att se hur man kan använda den på hemsidan.