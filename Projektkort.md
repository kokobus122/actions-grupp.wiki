Vi valde att använda Kanban eftersom projektet löper mellan 14 och den 22 december med en fast tid och rörligt omfång, eftersom att vi använder oss av kanban så slipper vi lägga dyrbar tid på utvecklingstid som inte behövs när vi kan komma direkt igång med ett kontinuerligt arbetsflöde.

Våra prioriteringar kan även komma att ändras då beroende på hur svårt något är att utveckla är, och just precis därför, använder vi oss av Kanban.

1. Syfte
Syftet är att hjälpa Hårresande AB att ersätta sin kalenderbok, Excel och post-it lappar med ett enkelt bokningssystem. Britt-Marie och frisörerna ska kunna llägga tiden på sina kunder istället för att leta bland deras kvitton och kalendrar.

2. Mål
 * Till slutdemon 22 december 2026 finns ett fungerande system där man kan registrera och hitta kunder, boka utan dubbelbokning och se dagens bokningar.
 * Betalningsregistrering tas in så långt tiden räcker.
 * Allt som räknas som klart uppfyller våran definition av done.
 * Tavlan och backloggen visar hela tiden vad som är klart och vad som behöver vänta.

3. Målgrupp
 * **Primärt** Britt-Marie samt frisörerna Ronny, Kim och Laila, som använder sig av systemet dagligen.
 * **Senare** Kunderna, som ska kunna boka själva en dag, detta ligger utanför vårat projekt.

4. MVP
De fyra första storyna i backloggen:
 1. Som Britt-Marie vill jag registrera en kund (namn, telefon, e-post) så att jag kan boka henne.
 2. Som Britt-Marie vill jag hitta en kund via namn eller telefon så att jag inte förväxlar tre Anna Andersson.
 3. Som frisör vill jag boka en kund på en ledig tid med en behandling, och att systemet stoppar dubbelbokning, så att två kunder aldrig sitter hos mig samtidigt.
 4. Som Britt-Marie vill jag se dagens bokningar (kund, frisör, behandling) så att jag slipper ringa och kontrollera.

**Därefter:** registrera betalning och se vem som inte betalat. Den dras in när det finns plats i flödet.
Varför MVP kommer först: Den löser de akuta problemen som kan komma upp, den hänger ihop som ett flöde som salongen kan använda på en vanlig dag och denna del är kort nog för att kunna bli klar på 8 dagar.

5. Metod: Kanban
Motivering:
 * Osäkra krav och ändrade prioriteringar: Britt-Marie vet vilka problem hon har men inte exakt hur lösningen ska se ut, och hon kan ändra sig när hon ser systemet. I Kanban kan prioritetsägaren ordna om backloggen när som helst, utan att vänta på ett planeringsmöte.

 * Kort tid och behov av ofta leveranser: Med åtta dagar vill vi leverera varje story så fort den är klar i stället för att samla ihop till en fast leveransgräns. Små kort och WIP limits gör att vi blir klara med lite i stället för att påbörja mycket.

 * Hur vi vill arbeta i teamet: Mobbprogrammering och små pull requests passar ett flöde där vi får ett kort i mål innan vi börjar på nästa.

6. Roller
Ansvar: 
Prioritetsägare  = Företräder Britt-Marie, ordnar backlogg samt godkänner kort.
Flödesansvarig = Leder dagliga möten och retron, Bevakar WIP limits.
Utvecklingsteam = Bygger, granskar pull requests.

7. Definition of Done
Ett kort blir klart när:
 * Koden är mergad till main via en pull request som minst en annan person har granskat.
 * Github actions är grön.
 * Alla acceptance criteria är uppfyllda.
 * Kortet ligger i Klar.

8. Avgränsning 
**Ingår**: Kunder, bokningar utan dubbelbokning, fast lista med behandlingar, dagens överblick, betalningsregistrering i mån av tid.

**Ingår inte:** Kundernas egen bokning, riktiga betalningar och API nycklar, sms/mejl, externa databasservar, inloggning.

**Antaganden:** kund identifieras via namn och telefonnummer. Öppetider är fasta.

9. Tavla och WIP Limits
**Kolumner:** Backlog -> Pågår -> Granskning -> Klar
Kolumn:              WIP limit:
Pågår               3 (färre än antalet personer)
Granskning          2

10. Regler för flödet
1. Dra alltid det översta kortet i Backlog när det finns plats i Pågår. 
2. Inget nytt påbörjas när WIP-gränsen är nådd. Hjälp till att få klart något som pågår
3. Varje kort är en liten user story med acceptance criteria, tasks och en ansvarig.
4. Små pull requests, granskade av minst en annan.
5. Kort flyttas till Klar först när Definition of Done är uppfylld.
6. Prioritetsägaren kan ordna om backloggen, men inte kort i Pågår.
7. Kort som fastnat mer än en dag tas upp på dagliga mötet.
8. Tavlan uppdateras direkt.