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

## Avslutande retro (22 dec)

FYLL EFTER PROJEKT