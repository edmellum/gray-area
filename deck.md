![](shard.jpg)

^ Vi snakker alle norsk her, ikke sant? Kanskje i varierende grad, men vi kan forstå hverandre. Samtidig er jo store deler av jobben vår å bli misforstått, å misforstå og å rydde opp i det. La meg vise dere hva jeg mener.

---

> «Funksjonen må være intuitiv»
-- Anonym interessent

![](blob.jpg)

^ Har dere hørt dette før? Ta opp hånden dere som er Android brukere, behold hånden oppe hvis dere mener iPhone er intuitiv. Bare for morroskyld la oss gjøre det motsatt vei. iPhone brukere opp med hånden, behold den oppe om dere synes Android er intuitivt. Hvordan er dette mulig? Hvordan kan vi bruke språk mellom hverandre som betyr noe helt annet for forskjellige folk? Om vi snakker om jordbær eller blåbær smaker best er det bare smak, men vi lager jo IT-systemer! Vi kan ikke være uenige om kravene! Vi mangler en ferdighet. En ferdighet som få bruker nå til dags, men hjelper stort både på jobb og ellers.

---

# Nyanse 🦸

![original](range.jpg)

^ Det vi mangler er nyanse. Nyanserer vi påstandene våre så må vi bruke litt flere ord, *men* da unngår vi misforståelser. Vi unngår også å stå på hver vår øy uten kompromiss. Sånn skaper vi praktiske løsninger og ett effektivt samarbeid. Ikke minst blir alt mer hyggelig når vi ikke snakker sånn som avisoverskrifter eller TikToks.

---

![](news.jpg)
![](some.jpg)

- "Sånn er ADHD"
- "Det er feil å trene på kvelden"
- "Alle burde gjøre dette"

^ "Sånn er ADHD", "Det er feil å trene på kvelden", "Alle burde gjøre dette". Siden vi alle blir bombardert med sånt språk blir det faktisk en superkraft å kunne nyansere! For å få denne superkraften må vi inn i gråsonen.

---

![](black-white.png)

^ Det vi må gjøre er å gå fra sort/hvitt

---

![](binary.png)

^ Eller som nerdene ville sagt, binært, 1/0, enten eller.

---

![](grayzone.png)

^ Til gråsonen!

---

# Inn i gråsonen

![original](shard-zoom.jpg)

^ I gråsonen kommer vi til å støte på 3 forskjellige motiverte samarbeidspartnere som vil utfordre oss med problematiske påstander som vi kan løse ved å lære oss supertriks innenfor superkraften vår. La oss møte den første samarbeidspartneren.

---

> «Koden vår er ikke god nok»

![](discussion1.jpg)

---

# Absolutte kvaliteter

![original](discussion1.jpg)

---

[.column]
``` csharp
public readonly Cell[,] Cells;
public readonly int CellSize;

public int Columns { get { return Cells.GetLength(0); } }
public int Rows { get { return Cells.GetLength(1); } }
public int Width { get { return Columns * CellSize; } }
public int Height { get { return Rows * CellSize; } }

public Board(int width, int height, int cellSize, double liveDensity = .1)
{
    CellSize = cellSize;

    Cells = new Cell[width / cellSize, height / cellSize];
    for (int x = 0; x < Columns; x++)
        for (int y = 0; y < Rows; y++)
            Cells[x, y] = new Cell();

    ConnectNeighbors();
    Randomize(liveDensity);
}

readonly Random rand = new Random();
public void Randomize(double liveDensity)
{
    foreach (var cell in Cells)
        cell.IsAlive = rand.NextDouble() < liveDensity;
}

public void Advance()
{
    foreach (var cell in Cells)
        cell.DetermineNextLiveState();
    foreach (var cell in Cells)
        cell.Advance();
}
```
[.column]
``` csharp
private void ConnectNeighbors()
{
    for (int x = 0; x < Columns; x++)
    {
        for (int y = 0; y < Rows; y++)
        {
            // determine X of left and right cells
            int xL = (x > 0) ? x - 1 : Columns - 1;
            int xR = (x < Columns - 1) ? x + 1 : 0;

            // determine Y of top and bottom cells
            int yT = (y > 0) ? y - 1 : Rows - 1;
            int yB = (y < Rows - 1) ? y + 1 : 0;

            // add the 8 neighbors surrounding this cell
            Cells[x, y].neighbors.Add(Cells[xL, yT]);
            Cells[x, y].neighbors.Add(Cells[x, yT]);
            Cells[x, y].neighbors.Add(Cells[xR, yT]);
            Cells[x, y].neighbors.Add(Cells[xL, y]);
            Cells[x, y].neighbors.Add(Cells[xR, y]);
            Cells[x, y].neighbors.Add(Cells[xL, yB]);
            Cells[x, y].neighbors.Add(Cells[x, yB]);
            Cells[x, y].neighbors.Add(Cells[xR, yB]);
        }
    }
}
```

^ Er dette pen kode? Her er det jo noe som ser gjentakende ut. Det er vel ikke bra kode?! Det er lengre enn nødvendig, ikke konsis, ikke kortfattet, ikke elegant!

---

```
{≢⍸⍵}⌺3 3∊¨3+0,¨⊢
```

^ Sånn! Dette er kortfattet! Dette er 17 bokstaver som løser akkurat det samme problemet som den forrige koden. Det er skrevet i et helt ekte programmeringsspråk som brukes mye på Wall Street for å tjene milliarder på milliarder hvert år. Men det er jo litt vel spesielt? Litt veeel voldsomt?

---

# {≢⍸⍵}⌺3 3∊¨3+0,¨⊢

^ Ja det finnes faktisk for "god kode" i alle retninger. For kortfattet, for gjenbrukbar, for elegant, for lesbar. Det er en balanse å ha god nok kode! Det samme gjelder produkter og design. Å si vi kan ikke prodsette fordi funksjonen ikke er bra nok, eller designet ikke er bra nok er absolutt og unyansert og dekker til hva vi egentlig ønsker.

---

> «Koden vår er ikke god nok»

^ Så hva kan vi gjøre? Her er et triks: Bygg på påstanden. Bruk "Ja og...".

---

# *Ja og* den mangler masse tester

---

> «Den er heller ikke elegant!»

---

# *Ja og* så er nok testene det vi burde løse først

---

> «Ja det er helt sant»

---

![](super5.jpg)

---

![](discussion2.jpg)

> «Skal vi være smidig hvor alle bare gjør det de har lyst til? Eller skal vi ha litt kontroll i bedriften?»

---

# Falske sammenligninger

![original](discussion2.jpg)

---

![](black-white.png)

^ Det vi må gjøre er å gå fra sort/hvitt

---

![](black-white.png)

[.column]
## **«Skal vi være smidig hvor alle bare gjør det de har lyst til?»**
[.column]
## **«Eller skal vi ha litt kontroll i bedriften?»**

---

# Hvor mye skal folk utenfor team fortelle teamene hva de skal gjøre?

---

> «Ikke for mye, men vi må jo ha kontroll»

---

# Hva er *et eksempel* på hvordan det ser ut?

---

> «Tja, de kan jo ikke bare bestemme å bryte loven»

---

# *Ja og* de må holde seg til å lage ting som har med forsikring å gjøre

---

> «Ja nettopp, de må følge strategien! Ellers må de jo bare gønne på så lenge de viser frem hva de gjør på noe sånne smidig demo greier»

---

![](super6.jpg)

---

> «Alt må automatiseres»

![](discussion3.jpg)

---

# Cargo culting

![original](discussion3.jpg)

---

# *Ja og* vi må automatisere det kundene brukes mest først

---

> «Ja og det må være helt automatisert!»

---

# Hva er *et eksempel* på noe som er helt automatisert?

---

> «Kundene trenger aldri å snakke med noen sånn som Google»

---

## *Som kontekst:* Google har gratisprodukter som fungerer slik. De betalte produktene har både chat og telefonstøtte. Det er et av salgsargumentene

---

> «Gratisprodukter ja... Det har jo ikke vi. Nei, men vi burde automatisere der vi kan!»

---

![](super4.jpg)

---

# 3 supertriks for å nyansere

- "Ja og ..."
- Be om eksempler
- Legg til kontekst

^ Hva er galt med disse rådene?

---

![](thinking.jpg)

^ Vi mangler superkraften vår, nyanse! Alle disse rådene må også nyanseres! Prøv å bli litt bedre på alle sammen når dere sitter i møter. Men når dere slår en spøk så slå til! Kom med noen heftige påstander ved lunsjbordet. Og ikke prøv å bli perfekt, det lønner seg ikke. Ett litt kjedeligere råd enn en punktliste dere skal følge, men ta det med en klype salt, nyanser det. Takk for tiden deres!

<!--

---

# Enten-eller-ord

- Bra
- Dårlig
- Feil
- God
- Elegant
- Intuitiv

^ Binære ord på nerdespråk.

---

# Enkelt grensesnitt

^ Alle som har iOS, åpne iMessage, og ikke rør noe mer! Se så enkelt grensesnitt, det er ingen knapper... eller søkefelt. Uten å røre! Gjett hvordan du søker gjennom? OK, nå kan dere prøve. Er det dette vi mener når vi sier enkelt?

---

# <bra ting> produkt

- Intuitivt produkt
- Effektivt produkt
- Solid produkt
- Tilpasset produkt
- Enkelt produkt
- Simpelt produkt
- Bra produkt

---

# <bra ting> kode

- Lesbar kode
- Elegant kode
- God kode

---

# Hva mener vi?

- Lite antall klikk til hver funksjon?
- Få visuelle elementer?
- Lite dekorasjon?

---

# Selvdokumenterende kode

- Bra navngitte variabler
- Bra navngitte funksjoner
- Bra navngitte moduler
- Bra API-dokumentasjon

---

# Hvorfor?

Si hvorfor du mener noe

- "Nå gjetter jeg litt, men ..."
- "Jeg så noen på KS gjøre ..."
- "Jeg leste nettopp en artikkel fra Google som sa ..."

^ Mye mer nyanse enn "Dette er riktig"

---

# Hjelp andre!

Nyanser kollegene dine sine poeng (uten å overkjøre dem!)

- ", men ..." 🙅
- "ja og ..." 🤩

---

# Kontekstualiser

Sett poeng i relevant kontekst

- "X funker ikke" 🙅
- "Hvis man har kompetanse i Y så blir X naturlig" 🤩
-->
