Välkommen till projektets dagbok!

2021-03-22

Brainstorma ideér.

2021-03-25

Skrev ned ideér och började få form på planering. Valde ämne och började skissa upp en bild av vad det skulle se ut som.

2021-03-29

Gjorde digitala bilder av layouten och började föra dagbok. Började skriva på mallen.

2021-03-31

Vidare utveckling av layout

2021-04-01

Utvecklar vidare med layouten. Problem uppstår men lös snabbt. Började jobba med bilderna.

2021-04-12

Forts. utveckla. Huvuddesignen för startsidan klar, men är fortfaranda väldigt barebones. Ska börja fila lite på den nu.

2021-04-19

Börjar bli riktigt nöjd med startsidan. Saknas fortfarande bilder, men det löser jag sen. Måste få till en bakgrundsbild, och börja skriva en bra header med en sorts inledningstext. Nästa problem är att få till så att bilderna på djuren ska länkas till deras respektive sida. Tänker att jag ska ha en liknande sida där men det kan ändras medans jag bygger den. Se bild på startsidans nuvarande status, ligger i planeringen med namnet "2021-04-19 startsida prototyp"

Länk fixad

2021-04-22

Problem med att det blir ett mellanrum mellan Header och nav i subsidorna. Inte löst ännu.

2021-04-26

Problem löst efter samråd med lärare. Arbetade vidare med subsidor, mallen är nästan klar, ska bara lägga till javascript i någon form och sedan börja introducera content. Fixade även så att man kan hoppa tillbaks till hemsidan om man trycker på header -oavsätt var man är.

2021-05-05

Missat skriva dagbok ett tag. Har jobbat med att få till en responsiv sidebar med javascript under tiden jag inte skrev. Problem har uppstått med att div inte låg i sidebar. Löstes idag dock, problemet var att div hette "Sidebar" istället för "sidebar" >:I

2021-05-06

Finlirade javascript, nu nöjd. Ändrade lite i almänna utseendet, tycker det ser bra ut. Fixade så att mindre skärmar kan se och läsa sidan på ett snyggt sätt. Kan behövas lite till finlir på den fronten. Kvar att göra: Skriva content!!!! 

Lite rädd att börja skriva varje sida innan jag är helt säker på att jag är klar med mallen, för annars måste jag gå in på varje och ändra. Snart där dock.

La nu till saker i footer. Endast copyright och kontakt, men tror det räcker så.

Känner för att göra så att sidebaren tar upp hela sidan i telefoner. Kan vara svårt iom att javascript måste ändras. Ska se...

Börjar nu med att fixa alla länkar till alla sidor

Alla sidor ihoplänkade, Nu saknas bara content och bilder

Buggtestade även lite grand

2021-05-13

Missat att skriva igår, men igår och idag fick jag till allt content som handlar om själva djuren. Nu är det bara kvar att skriva "kontakt" "jakttider" och "copyright", samt lägga till alla bilder.

Kom på nu att jag måste validera alla sidor :(. ska göras iaf.

Klar med allt content nu :).

Dags för validering >:( 

Css klarade sig. Html hade många fel.

Detta betyder att jag måste gå igenom varje html och fixa den. Detta kommer ta tid. Inte optimalt men nu minns jag detta tills nästa gång.

2021-05-14

Jobbar med att få till all validering nu. Validator störde sig på att jag hade en figcaption som barn av en länk. Försökte lösa länge. Fick en snilleblixt och bytte ut figcaption till en div vid namn ".figcaption", och bytte ut all css så de var för .figcaption istället. Fungerar nu!

Förstasidan helt validerad nu. Inga errors. Fixade alla alts så att bilder kan beskrivas för de som behövs.

Kom även på att jag inte behöve ha alternativ för mina bilder, då den enda sortens bild som visades var 300x300 bilder. Tog bort de andra, alltså 200x200 och 100x100, och sänkte laddningstid på hemsidan med 1 ms. 

Jag ska nu validera alla subsidor. För att se till att det inte tar ett år gör jag så att jag validerar en av dem och sedan kopierar jag över den till alla andra, och håller content intakt.

Första subsidan fixad, dags o fixa så alla sidor får denna uppdatering.

Gjorde en backup ifall att något går snett.

Haha! nu är alla i mappen viltdjur fixade, klappade, klara. Alla blev validerade. Går nu över till mappen allmänt.

Nu är även alla i allmänt mappen validerade. Ska se till så att mallen blir uppdaterad och validerad, samt se till att css:en fortfarande är valid.

Allting är nu validerat!

Html är validerat enligt https://validator.w3.org/nu/#file och https://validator.nu/, och css är validerat enligt http://jigsaw.w3.org/css-validator/validator. Javascript är validerat enligt https://beautifytools.com/javascript-validator.php. Fanns två fel där men det var pga att openNav och Closenav används i htmlen, och inte i javascripten.

Allt som saknas nu är att få in bilder sedan klar!

Måste även dubbelkolla allting efter det och skriva passande alts till bilder.

Att tänka på i framtiden: Gör alltid klart mallen först, och se till att den är helt validerad innan man börjar skriva content.

2021-05-15

Försöker få github pages att fungera. Behöver ändra alla mina länkar till relativa. 

Alla länkar är nu relativa. Har börjat testa hemsidan på olika saker nu, och ser att den fungerar väldigt bra nästan överallt. Har testat på min 27" skärm, min 24" skärm, min 32" tv, min samsung s9+, min ipad gen 4 och allting verkar fungera bra. Något som går att förbättras är att text ska bli mindre på mindre skärmar.

Fixat så mindre skärmar ser saker o ting bättre.

Kvar att göra: Testa olika webbrowsers, fixa bilder

2021-05-18
Bilder fixat

använder https://try.powermapper.com/demo/Report/d801fa2a-ae5f-49db-b33d-6f93ab87ad96 för att testa sidan, vilket visar vissa fel. Ska fixa de nu. Testar även sidan på firefox.

Firefox fungerade fint, hittade inga fel. 

Se planering för bild med upphittade problem.

Löste först problem med att när bilder inte laddades så förändrades sidan så den blev kortare. Ett problem jag inte kan lösa än är url längden, som är över 76 karaktärer lång, men kanske senare.

Testaren klagar även på att jag använder css grid, då den inte fungerar på vissa sökmotorer, men jag bedömer att detta inte är livsviktiktigt, och kommer ignorera det problemet. grid är trots allt grundläggande i min sida.

kommenterat all kod o lagt till metadata content.

Alla problem som powermapper upptäckte ska vara lösta nu, ska pusha till git och se.

Nu är alla problem lösta, förutom att internet explorer inte kan se grid, och att min url är för lång, vilket jag inte riktigt kan ändra på.

Fixar så att all html kod ser bättre ut med hjälp av https://www.10bestdesign.com/dirtymarkup/ 

Använder:
https://tinypng.com/
för att höja hastigheten på bilderna.
Ökade på så sätt performance avsevärt på subpages, från 75% till 87%.

Testade hastighet genom att inspektera sidan och använda lighthouse. Se bilder i "planeringmappen", med "lighthouse" i namnet.

Valde dock att endast komprimera bilderna i subsidorna, då de tjänade 84% på att komprimeras. De som jag använder som thumbnails tjänade endast 4% och jag bedömde att det inte var värt det att göra bilderna sämra för den lilla upphöjningen i hastighet.

Använder för att simulera sidan och testa så att den fungerar på alla ställen.
https://live.browserstack.com/dashboard#os=Windows&os_version=10&browser=Firefox&browser_version=88.0&zoom_to_fit=true&full_screen=true&resolution=2048x1536&url=https%3A%2F%2Fnicenilsson.github.io%2Fprojektet%2FMallen%2FSubSidor%2FViltdjur%2FLodjur.html&speed=1

2021-05-23

Sista inlämningsdag för hemsidan. Tänkte gå igenom och se till så att allt fungerar en sista gång, samt testa/simulera.

Alla länkar fungerar. Hemsidan fungerar bra på både pc och mindre skärmar, t.ex. mobil.

Planen reviderades flera gånger, t.ex. i hur förstasidan skulle se ut, då jag la till flera sidor som copyright, jakttider, och gjorde så att navbaren var statisk, och istället hade en sidebar.

Återvaliderade en gång till, då jag ändrat lite saker sen sist. Alla sidor validerade enligt https://validator.w3.org/, https://jigsaw.w3.org/css-validator/, https://validator.nu/ och http://validator.w3.org/unicorn/ . Simulerade även snabbt med https://live.browserstack.com/dashboard#os=Windows&os_version=10&browser=Firefox&browser_version=88.0&zoom_to_fit=true&full_screen=true&resolution=2048x1536&url=https%3A%2F%2Fnicenilsson.github.io%2Fprojektet%2FMallen%2FSubSidor%2FViltdjur%2FLodjur.html&speed=1 och testade en gång till med https://try.powermapper.com/demo/Report/d801fa2a-ae5f-49db-b33d-6f93ab87ad96 

Powermapper klagar fortfarande bara på att jag har långa urls och att grid inte fungerar på internet explorer- inget att bry sig om.

Bedömer nu att all kod är klar. Enda saken som saknas är dokumentation.

NiceNilsson out.



