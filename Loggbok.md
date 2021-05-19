## 4/2
Idag har jag färdig ställt er-diagramet, skapad databasen och påbörjat kodningen. Jag har bland annat skapa formeulär i slimfiler och börjar lite i app.rb. Jag har börjat användingen av helpers-funktioner. Nästa gång ska jag göra klart slimfilerna: login, register och påbörja hemskärmen. :)

## 11/2
Idag har jag skapat model.rb. Jag har skapat funtionerna för inloggning med däremot har jag inte gjort hur felhanteringen ska meddelas ännu. Det hade varit kul om det gick att text dök upp under text-fältet, vilket kanske går att lösa med localvariables som man skickar med text och därmed öppnar sidan igen. Exempelvis att man redirectar till en route som slim(:jfkkrf, locals:error....) typ så... Men det verkar som att allt spaaras som det ska i databasen vid registrering iaf. Nästa gång ska jag eventuellt experimentera med det jag skrev innan, fixa login-sidan och börja lite med CSS på dessa sidor.

## 25/2
Idag blev det inte mycket gjort då jag fastnade länge på små detaljer!! >:( Det tog jättlång tid innan jag såg att jag skrivet "password1" istället för "password". Och så strulade det men kopplingen till cssen :( Men jag fick inloggningen att funka iaf. Nästa gång: få css att funka, jobba lite css, fråga Emil kring mitt sätt att göra login- och registreringsidorna. Sedan kanske försöka med felmeddelandena och bolla med Emil hur detta kan gå till. 

## 4/3
Nästa gång bör jag sortera views-filerna i mappar inuti views-mappen. Kolla upp mer vad som innebär med REST och MVC.... (ta eventuellt bort detta). Använd begreppslistan vid skrivandet av demma dokumentation. 

Jag insåg att anledningen till att css-filen inte upptäcktes var att min mappstruktur var lite felaktig - jag saknade nämligen public-mappen. Efter att ha skapat en sådan fungerade det som det skulle. Jag påbörjade också fnkttionen att lägga en ett fordon. Jag bestämde mig även för att ge bilarna ännu ett attribut nämligen en avatar. Planen är att avataren ska väljas med input-type radio. Värdet/value på aliternativet/option kommer att göra att jag kan nå bilden på avataren med samma namn. Nästa gång ska jag sortera views-filerna. Jag ska fortsätta med CSS. Jag börjar också fundera om jag behöver använda dynamiska routes för att nå information om bilens bokningar etc. Då skulle bilens id kunna vara i sökvägen/routen eller om det räcker med sessions. Borde kanske också påbörja felmeddelandena. 

## 11/3
Idag jobbade jag forsatt med funktionen att lägga till en bil. Jag vill att man ska välja avatar genom att klicka på bilden av avataren och det löste jag med genom att använda label-taggar som inhåller img-taggar. Nu är det bara kvar att designa det snyggare med css. Sedan måste jag se till att de sparas i databasen. Så nästa gång jag jag fixa i model.rb och för att avancera skulle man kunna se till att regnumret innehåller tre bokstäver i början och totalt 6 tecken. 

## 18/3
Idag gjorde jag så att bilarna sparas i databasen, vilket ger via model.rb. Dessutom började jag på home-sidan som ska hämta information om både användaren och användarens bilar. Däremot kan jag behöva kolla upp om jag behöver skicka med sessions mellan varje route eller om det räcker vid inloggning. Jag har däremot inte ännu kontrollerat huruvida license_number innehåller 6 tecken vilket skulle kunna göras vid tid över. Jag har även börjat funderat på vad en admin skulle kunna ha för funktioner. Kanske kunna justera vems bilar tillhör vem. Nästa gång ska jag fortsätta med home och kanske med css.

## 25/3
Idag laddade jag ner alla program på min egna dator istället eftersom skoldatorn krånglar. Jag fick dock lite problem eftersom flera inställningar var tvungna att ställa in. Nästa gång: ngn form av felhanteringen eller koll eftersom även de som inte har bilar registrerade ännu ska kunna öppna home.

## 1/4
Jag har fixat css. Dessutom har jag lyckats skicka felmeddelande vid fel lösenord. Dock har jag inte lyckats om användarnamnet är fel. Jag måste hitta en metod där man kollar om användarnamnet överhuvud taget finns i tabellen. 

## 2/4 
Nu lyckades jag med att användarens bil ska synas på "home"-sidan. Jag använde mig av INNER JOIN vilket ersatte min tidigare metod. Detta gjorde att kommunikationen med databasen för detta endast krävde en rad istället för två. (Jag har bild på detta men blev lite osäker nu kring hur jag ska lägga in det hit.) Detta syns iaf i model.rb under funktionen user_car_information. Dock så använder jag den inbyggda funktionen ".first" vilket eventuellt gör att jag endast får första raden (detta kan jag kolla upp). För om jag hinner hade jag ju gärna gjort att man kan välja vilken av sina bilar man vill använda. Funderar även om om jag ska spara bilen och regnumret som en session och om man byter bil byts värdet på denna session.

## 4/4
Planen idag var att spara bokningen i databasen. Jag ordnade ganska mycket css först. Jag valde även att spara car_id och user_id i sessions för att nå dessa även på bokningssidan. För dessa anser jag inte behöver vara särskilt "hemliga". Ursprungligen var ju tanken att kalendern skulle synas men input-egenskaperna gjorde det bara möjligt att klicka fram kalendern. Funktionen ligger i model.rb och anropas i app.rb

## 5/4
Målet för dagen är att planera och påbörja admin-funktionerna. Jag började med att skapa en tabell ("AdminUsers") i databasen med identifierarna (?) id som primärnyckeloch user_id som är en foregin key till Users. Osäker om jag kommer behöva använda primärnyckeln men för säkerhetsskull skapade jag det. Jag tänker just nu att jag ska skapa en separat funktion i model.rb som kontrollerar om användaren är admin. Och antagligen kommer funktionen anropas i app.rb under home där det också skapas en session att personen är admin. 

Jag fick problem med att hämta informationen. Detta tror jag dock beror på att den inte upfattat att databasen har uppdaterats eftersom ajg testade att hämta datan från Users vilket gick. Så jaf får kolla vidare på detta. 

## 7/4
Min tanke är också att för att få tillgång till admin-funktionerna kommer jag kontrollera att du är admin när du är inne på admin-exklusiva routes efter som du ananrs skulle kunna skriva in ex "hemsidansadress.se/admin/statistics" om du vet routern och därför nå sidan även om inte knappen fanns på hemskärmen. Detta tänker jag att jag kan återanvända min admin_checker funktion till och bara omdirigera till home-sidan igen. Eller om jag använder sessionet som skapades vid home sidan. Detta förutsätter ju däremot att man tagit routen via home vilket inte behöver vara fallet om du går direkt till ex "hemsidansadress.se/admin/statistics". Funktionerna som ska vara exklusiva för admin tänker jag ska vara statistisk. Exempelvis hur många användare som app har, hur många bokningar som gjorts den senaste veckan etc för att analysera användandet av appen/hemsidan. 

Jag kunde "översätta" tiden vid bokning till en mer läsvänlig variant genom att använda den förinställda funktionen .strftime("%Y-%m-%d %H:%M"). Tiden vid bokning skapades ju genom en Time.now medan tiden bokad skapades ju genom formulöret och inoutet "datetime_local" vilket har ett annat format. Utmaningen till nästa gång blir därför att försöka omformatera även den för att göra den mer läsbar. Oklart hur än så länge. 

## 15/4
Nu fungerade inte längre den förintällda funktionen frö tid på sättet jag ville. Jag började idag med att man ska se bokningarna på hemskärmen. Jag löste det genom att den omvnaldas redan vid bokning. Att datum och klockslag står men inte sekunder och annat. Jag fixade även så att på statistiksidan kan man se totala antal bokningar. Jag började inte dokumentera enligt Yardock men det ska jag nog börja emd de kommande dagarna. 

## 22/4
Jag måste fixa mina routes lite mer strukturerat. Exempelvis att routerna ska följa strukturen av mapparna kanske? Och Yardoc. Jag kanske också ska fundera på hur jag ska kunna visa bokningarna. I och med att tidsformatet inte följer standarden kan det vara svårt att visa dessa snyggt
Helst vill man ju sortera baseras på datumet som bokningen gäller och inte datumet då bokningen genomfördes vilket är den naturliga ordningen i : databasen. Men nu kom jag på att jag manuellt kan konvertera den eftersom det är en string som ser ut ex: "2021-04-15T17:17" För att få tiden borde jag kunna ta de 5 sista elementen i stingen och datumet får jag ju av de första. Jag kanske kan använda split!! När jag skriver .split("T") delar den upp det just nu till en array med två element. Detta kan vara användbart.

## 25/4
Idag har jag fixat små saker som jag lagt åt sidan. Ex felmeddelande vid för kort lösenord vid registrering. Jag har även gjort så att du kan logga in utan att ha någon bil. Däremot så kan du inte öppna home page efter att du registrera en bild då den letar efter bokningar på bilen (vilket så klart ännu inte finns). Detta tänker jag fixa efter inlämning. Dessutom så funderar jag på hur man ska se till att ha samma bil. För just nu har jag gjort att registreringsnumret måste vara unikt - vilket det inte borde vara om man ska dela på bilen men å anda sidan vill jag ju inte att det då skapas en ny bil i databasen utan att personen i så fall skrivs in i relationstabellen CarUser och då tillskrivs samma bil som en annan utan att bilen förnyas. Jag vill kanske visa mer information på inställningar. Yardoc tänker jag också fixa efter inlämning. 

## 6/5
Idag började jag med kompletteringen. Först och främst tog jag bort sessions från model då detta var en lättfixad miss. Jag fixade även buggen som gjorde att sidan kraschade om du inte hade bokningar på din bil och den andra buggen om man inte har angett bil. Jag använde mig även av ett before-block som kollar inför varje route om du är inloggad (och ananrs redirectar till login) och om du är admin. Jag har även gjort en liten lista på vad som ska göras: 

* ** Ta bort sessions från model KLAR**
* uppdatera projektplan
* Yardoc
* strukturera slim och routes efter restful routes
* DRY-kod (beforeblock, helper functions)
* ** Before-block före admin grejs**
* Fixa buggar
* ** Buggen om man inte har bil**
* ** Buggen om man inte har bokning**
* ta bort bokningar
* ON DELETE CASCADE (ta bort saker är relaterade ifrån flera tabeller).
* ev logga ut (sessions delete)
* kolla genom dokumentationen eller är den på A-nivå?


***


## 8/5
Idag tänkte jag fortsätta min kompletteringen och nu tänkte jag se över om jag kan få mer fler CRUD-aspekter. Därför tänker jag att man ska kunna radera en bokning och en bil. 

##19
De senaste dagarna har jag fixat:
* yardoc
* restful routes
* uppdaterat projektplan/arkitektur
* before-block vilket bidrar till DRY-kod
* radera konto - on delete cascade
* ta bort sina egna bokningar (inte andras)
* fixat små buggar