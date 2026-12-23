### 2026-12-15 – Strukturering av backlogg och Issues

## Viktiga beslut och ändringar i backloggen

**Standardisering av user stories och acceptance criteria**

Gick igenom issues kort och formaterade om dem enligt uppgiftens instruktioner samt la till testbara acceptance criteria på MVP korten för att enkelt kunna se att det uppfyller DOD. 

Jag bröt även ut en del av issue #5 för att MVP-korten stämmer med Projektkort, nu går det snababre att testa och merga i små pull requests och inte blockerar överblicken från att bli klar.

Jag la även till labels MVP och SENARE och sorterade om korten i Kanban Tavla så att håller det mest värdefulla först.

## Början av mobbprogrammering (onsdag 16 dec)

Vi gjorde klart första issuen med kundregistrering och sökfält med mobbprogrammering. Vi länkade även Vercel som en github action så att sidan publiceras varje gång något pushas till main.

## Avstämning (torsdag 17 dec)

Kanban review:
Vi har hunnit med 2 kravkort än så länge där vi hade som mest problem med "Välja behandling med fast tid och pris #3". Vid granskning av koden insåg vi att den hade använt sig av en väldigt gammalaktig javascript struktur och valde då att anpassa det till en mer modern react användning med t.ex useStates och liknande hooks. Första kravkortet gick smidigt att implementera samt att installera vite mm.

Retro:
Den mänskliga faktorn i kommunikationen är egentligen bristen inom arbetet som görs eftersom alla måste uppdateras kring vad som gäller. Även fast vi har mobbprogrammerat kan det hända att informationen försvinner på vägen när man försöker förmedla det mellan varandra. AI'n kan även missuppfatta information vilket leder till att man måste granska koden noggranare. Man har behövt skifta huvudfokuset från att skriva kod till att istället analysera. 

Tidsbristen är inte så allvarlig då vi har försökt prioritera de viktigaste kraven först och arbetar utifrån dem där vi följer Kanban tavlan.

Vi har även hunnit fixa dubbelboknings problemet och testat det i utvecklingsmiljön vilket kommer att pushas i nästa commit.

Vi råkade från början arbeta i main och råkade sedan stasha ändringarna så det ledde till att lite av arbetet på förmiddagen igår behövde skrotas. Som tur var kom vi ihåg det mesta och kunde göra om det snabbt igen. Vi hade också glömt att lägga en approve limit i branch protectionen som ledde till att man kunde pusha ändringar till main direkt utan att någon behövde approva det.

Som förbättring vill vi testa att implementera en funktion som stödjer bokningar för flera behandlingar åt gången. Om koden efter en gemensam granskning verkar rimlig implementerar vi det. React router skulle även vara en sak som vi prioriterar efter nästa MVP funktion då det förenklar användarupplevelsen kring navigationen.

Kanban framöver:
Vi valde att behålla vår WIP limit vid 1 eftersom vi mobbprogrammerar och inte har så många kravkort totalt

## Avslutande retro (23 dec)

**Datum:** 2026-12-23\
**Med:** Amar, Christofer, Radin, Samuel, Mattias
### Åtgärderna från halvtidsretron
- Mänskliga faktorn i kommunikationen: blev den av, och hjälpte den?

Vi såg till att konstant granska den kod som AI'n föreslog och gav tydliga prompts som Jouni gav oss under en av powerpoint presentationerna. 
Åtgärden hjälpte då vi kollade igenom koden noggrannare och såg till att anpassa den manuellt under utvecklingen.

- Tidsbrist

Vi nämnde att det inte var ett stort problem under halvtidsretron och vi höll det även bra till slutändan. Vi var tvungna att prioritera om ett av kravkorten då den krävde en funktion som inte var implementerad än. Det var relaterat till totala intäkter eftersom det systemet inte var helt implementerat än och låg under ett annat kravkort.

- Råkat arbeta i main

Vi råkade under några tillfällen arbeta i main branchen under första delen av projektet. Sedan kom vi på att det fanns ett kommando som sparade arbetet från main lokalt och kunde sedan föras över till den nya feature branchen som man menade att arbeta inom. På det sättet sparar man även mycket tid som annars skulle gått åt till att återställa arbetet manuellt till den nya branchen.

- Förbättringsfunktioner

Vi nämnde att vi ville implementera en funktion som tillåter kunden att boka flera behandlingar samtidigt. Senare kom vi på att det blev rätt så avancerat och skulle kräva mycket extra arbete för en funktion som inte hjälper så många kunder. Det är en lösning som inte gäller för allt för många kunder och det går även att boka flera behandligar i dagsläget, dock i separata bokningar. Alltså, lösningen gynnar inte tillräckligt många för att det ska vara värt så mycket utvecklingstid från vår del.

Vi ville även implementera en react router som nästa MVP funktion. Det tillåter oss att separera innehållet till flera flikar och det var även något som vi hann implementera i tid. Vi såg till att prioritera om tavlan och gjorde klart den direkt efter demon.

### Plus: vad fungerade bra?

- Bra kommunikation och samarbete
Gruppen upplevde att alla förstod varann och man kunde fråga varann om något inte var tydligt. Alla tog sitt egna ansvar och bidrog till gruppen utan negativa reaktioner.

- Kanban tavlan

Vi hänvisade regelbundet till kanban tavlan för att veta vad som behövdes arbeta på härnäst. Eftersom det var första gången för oss alla att använda den här metoden och projects featuren på github var det nytt men enkelt att lära sig. Det som gjorde det ännu mer användbart var att man kunde klicka in sig på issuen direkt i tavlan och sedan läsa av det som behövde göras. Man kunde tydligt se vad som granskades, behövde göras, var klart osv. Definition of Done var även tydlig och alla såg till att korten flyttades direkt efter en ändring.

- Kanban metoden

WIP gränsen hjälpte oss att få arbetet gjort och inte lämna det bakom eftersom gränsen låg på 1 i "Pågår" delen. Det betydde att vi behövde göra klart det innan vi kunde gå vidare till nästa krav. Vi hade från början satt gränsen på 3 men insåg snabbt att det var orealistiskt eftersom vi alltid mobbprogrammerade i gruppen. Man kunde enkelt checka vilket krav som behövde prioriteras och det ledde till att medlemmarna kunde hänvisa dit istället för att konstant fråga gruppen om statusen.

- Pull requests

Vi införde approval gränser på commits till main och att man behövde mergea från en feature branch. Det gjorde att man inte kunde råka commita dit direkt. Det var första gången för oss men det gick smidigt för vår grupp och det såg även till att en annan person kollat igenom koden innan den pushas till produktion.

### Minus: vad kan bli bättre? & Varför blev det så?
- Mobbprogrammeringen

Vi kände att man ibland blev lite fast när man mobbprogrammerade som en hel grupp och vissa skulle istället föredragit att man delade upp arbetet. Till exempel att man har två mobbgrupper som arbetar på mer "uppdelade" features inom dessa kravkort. Vi borde tagit mer initiativ och bytt driver oftare samt att resten kunde dokumenterat de ändringar som skedde för att alltid hänga med i arbetet. Annars riskerar man att en person hamnar efter inte kanske vågar ställa en fråga.

- AI som bollplank

AI'n kunde i vissa fall ge hallucinerade förslag som vi behövde granska extra noga. Alltså arbete som vi kunde gjort snabbare manuellt men som istället gick till åt tid för granskning. Den utförde även extra steg för en av våra gruppmedlemmar där den commitade arbete direkt utan någon sorts bekräftelse i förväg. Ett exempel på detta kan man se här: https://github.com/kokobus122/actions-grupp/commit/df34216eba9ec1007286f46d156ccb6866df7533 där vi arbetade gemensamt genom Radins dator men det commitade arbetet direkt utan att han fick chans att ändra commit-meddelandet. Till nästa gång kommer vi se till att införa safeguards som begränsar AI'n från att verkställa beslut.

### Hade en annan metod passat bättre?
Scrum hade fungerat för detta projekt men vi kände att Kanban var det bättre alternativet då den fungerar som bäst under tidspress och upplägg som är otydliga. Scrum är dock tydligare för dessa typer av projekt och kan ha en mer fast struktur. Man har även fasta deadlines som gruppen arbetar mot.
### Till nästa projekt
- Tydlig PR granskning

Till nästa gång vill vi se till att införa tydliga regler för hur pull requests granskas. Dock så hade vi actions som checkade commitsen men det kan hjälpa för större projekt.

- Testning

Vi vill ha tydliga steg för hur man testar sidan innan man godkänner pull requesten. Det kunde även funnits mer tester under produktionen, som t.ex Jest som är ett test ramverk för JavaScript/React. Den tillåter en att skriva små tester som kan automatiseras under testmiljön.

- Fler avstämningar

Det skulle hjälpt att ha flera avstämningar under varje tillfälle, vi upplevde inte det som ett problem nu men det ger gruppen en bättre överblick på hur arbetet går till i sin helhet.
