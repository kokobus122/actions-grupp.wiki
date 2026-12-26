## Hur vi organiserade arbetet
Vi använde en Kanban-tavla i GitHub Projects med kolumnerna Backlog, Pågår, Granskas och Klar. Vi mobbprogrammerade nästan hela tiden, alltså satt hela gruppen tillsammans på samma kort. All kod gick via pull requests från en egen branch, och någon annan i gruppen fick godkänna innan den mergades. Vi pratade med varandra via Teams och Discord.

## Hur Kanban påverkade samarbetet
Tavlan gjorde att alla kunde se vad som pågick, vad som granskades och vad som var klart. Man behövde inte fråga gruppen om status hela tiden. Ett exempel är att vi kunde klicka in på ett kort och direkt läsa vad som skulle göras. Det som fungerade sämre var att mobba med hela gruppen samtidigt. Ibland hamnade någon efter utan att våga fråga. Nästa gång skulle vi byta driver oftare eller dela upp oss i två mindre grupper.

## Hur Kanban påverkade leveransförmågan
WIP-gränsen gjorde att vi blev klara med ett kort innan vi började på nästa. Från början hade vi WIP 3 i Pågår, men vi märkte snabbt att det inte passade, eftersom vi alltid mobbade på samma kort. Vi sänkte den till 1, och då lämnade vi aldrig något halvfärdigt. Vi kunde också ändra ordningen på tavlan när som helst. Till exempel flyttade vi upp betalning från Senare till MVP när grunden var klar.

## Hur Kanban påverkade kvaliteten
Vår Definition of Done krävde att koden var granskad av någon annan och att GitHub Actions var grön. Det gjorde att fel hittades innan de hamnade i main. Ett exempel är att ett stavfel i sökfältet upptäcktes vid granskningen av PR #15 och rättades i en egen pull request. Main var skyddad, så ingen kunde råka pusha direkt dit.

## Hur väl leveransen mötte Britt-Maries behov
Britt-Marie kan nu registrera och hitta kunder, välja behandling med fast tid och pris, boka utan dubbelbokning, se dagens bokningar och registrera betalning med kort eller Swish. Det löser hennes största problem: dubbelbokningar, kundförväxlingar och kvittolådan. Det som saknas är dagens intäkter och att kunderna kan boka själva, som vi medvetet valde bort. Två saker är bra att veta: informationen sparas bara medan sidan är öppen och försvinner vid omladdning, och vi har kvar testkunder på startsidan för att kunna visa till exempel dubbelbokningskontrollen. I ett riktigt system skulle data sparas och testkunderna tas bort.

## Hur vi använde AI
Vi använde AI som bollplank och som stöd när vi skrev kod. AI:n gav ibland felaktiga förslag, så vi fick granska koden noggrant. Ibland tog det längre tid än att skriva koden själva. En gång committade AI:n arbete direkt utan att vi hann ändra commit-meddelandet. Nästa gång vill vi sätta upp spärrar så att AI:n inte kan göra sådant utan att fråga.

## När en annan metod hade passat bättre
Kanban passade bra för det här projektet, eftersom tiden var kort och kraven var osäkra. Scrum hade passat bättre i ett längre projekt, med fasta sprintar och en kund som kan komma på Sprint Review och ge feedback regelbundet. Scrum ger också en tydligare struktur med fasta mål för varje sprint.
