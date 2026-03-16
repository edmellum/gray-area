![](shard.jpg)

^ We all speak English here, right? Maybe to varying degrees, but we can understand each other, right? Collaborate?

---

> «The feature must be intuitive»
-- Anonymous stakeholder

![](blob.jpg)

^ Who's heard this statement before? OK, let's run an experiment. Android users, hold your hand up. Keep it up if you think the iPhone is intuitive. And let's do it the other way. iPhone users, hand up, keep up if intuitive. How is this possible? How can we use language, specific professional language, but it still means different things between different people! If we're talking about what's best between strawberries or blueberries it's fine, but we're making IT-systems! We can't disagree about the specifications! We're missing a skill. Nuance!

---

# Nyanse 🦸

![original](range.jpg)

^ If we nuance our statements we have to use a few more words, *but* then we avoid misunderstands. We avoid being entrenched in each of our view points, without being able to compromise. That way we can create practical solutions and an efficient collaboration. Everything also just gets nicer when we're not talking like newspapers or TikToks.

---

![](news.jpg)
![](some.jpg)

- "ADHD works like this"
- "Exercising at night is wrong"
- "Everyone should eat more fiber"

^ As we're all getting bombarbed by language like this it, nuance becomes a super power! To attain this super power we have to go in to the gray area!

---

![](black-white.png)

^ Go from black and white...

---

![](binary.png)

^ Or as the nerds would say, binary, 1/0, either or...

---

![](grayzone.png)

^ To the gray area!

---

# Into the gray area

![original](shard-zoom.jpg)

^ In the gray area we're going to meet 3 different motivated collaborators that'll challenge us with tricky statements that we can solve by learning *super moves* within our super power. Let's hear what our first collaborator says:

---

> "Our code isn't good enough"

![](discussion1.jpg)

---

# Absolute qualities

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

^ Pretty code? It repeats. That's not good is it? Longer than necessary, not concise, not elegant!

---

```
{≢⍸⍵}⌺3 3∊¨3+0,¨⊢
```

^ There! This is concise! Just 17 letters that solve the exact same problem as the previous code. Real programming language. Used by Wall Street to make billions a year. But it's a little special? Unusual? A bit much?

---

# {≢⍸⍵}⌺3 3∊¨3+0,¨⊢

^ There is actually too much "good code" in all dimension. To concise, too reusable, too elegant, too readable. Having good code is a balance. The same goes for product and design. Saying we can't deploy because our new feature isn't good enough, or the design isn't good enough, is absolute and not nuanced. It hides what we realy want.

---

> "Our code isn't good enough"

^ Så hva kan vi gjøre? Her er et triks: Bygg på påstanden. Bruk "Ja og...".

---

# *Yes and* it's missing tests

---

> "It's not elegant either"

---

# *Yes and* the tests are probably what we should solve first

---

> "Yeah that's true"

---

![](super5.jpg)

---

![](discussion2.jpg)

> "Are we going to be agile where everyone just does what they want? Or are we going to have some control in our organization?"

---

# False comparisons

![original](discussion2.jpg)

---

![](black-white.png)

^ Det vi må gjøre er å gå fra sort/hvitt

---

![](black-white.png)

[.column]
## **"Are we going to be agile where everyone just does what they want?"**
[.column]
## **"Or are we going to have some control in our organization?"**

---

# What's *an example* of having some control in our organization?

---

> "Well they follow the law of course"

---

# *Yes and* they have to make things that are insurance related

---

> "Yes exactly! And they have to follow the strategy. Within those limits they should go for it and show some agile demo stuff"

---

![](super6.jpg)

---

> "Everything must be automated"

![](discussion3.jpg)

---

# Cargo culting

![original](discussion3.jpg)

---

# *Yes and* we have to automate what our users use the most first

---

> "Yes and it has to be completely automated!"

---

# What's *an example* of something that's completely automated?

---

> «Customers never need to talk to anyone just like Google»

---

## *As context:* Google's free products work like that. Their paid products have both chat and telephone support. That's one of their sales arguments

---

> "Oh right, free products... We don't have that. Well we should automate where we can!"

---

![](super4.jpg)

---

# 3 super moves to nuance

- "Yes and ..."
- Ask for examples
- Add context

^ What's missing?

---

![](thinking.jpg)

^ Nuance! Use it in meetings. But not at lunch. Tweak it, detail it, nuance it. Thank you for your time.
