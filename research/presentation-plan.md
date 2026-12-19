# Presentation plan

The research method for this project came from a Reddit post; so does the presentation plan. John
supplied the presentation section verbatim on 2026-12-19. What follows is his source text, then what
it means for *this* family specifically.

---

## The source guidance, as given

> 1. The absolute best visual aid is a fan chart. It will immediately make apparent the gaps or
>    missing ancestors to focus efforts on. Google "genealogy fan chart" and show claude some
>    examples of those to have it made. I'd recommend starting this early and having it slowly get
>    larger and larger as you accomplish more.
>
> 2. In my case, I told Fable 5.2 medium to take the info we have assembled and make a "family book".
>    First it made a table background and 3D leather book in Blender, and then when it (animated)
>    opens, each page is part of an html "page", made to look a little yellowed/weathered. Complete
>    with a traditional family tree splash page, the fan chart on a splash page that could be zoomed
>    in on, a dad's side chapter, a mom's side chapter, a chapter on the history of the
>    villages/cities my ancestors lived in, a chapter on the boats they took to America, a chapter on
>    the battles they fought in, and a final few pages about the biggest remaining mysteries in the
>    genealogy research. Also an index on each ancestor, and a hyperlinked bibliography. The book was
>    packed with portraits, photos, maps, images of signatures and records, and a few interactive
>    things, like a map of central Pennsylvania where if you press the play button it shows my family
>    migration around the area as time speeds forward. FYI, if you have ancestors that fought in a
>    battle, chances are a public domain painting exists of the battle, so you can stick it in the
>    book too.
>
> You then email the html file (tell Claude to keep it under 25mb so outlook & gmail don't give you
> grief) to your relatives and suddenly you're the family hero.

**Hard constraint taken from this: the finished HTML must stay under 25 MB** so Outlook and Gmail
accept it as an attachment.

**Model split, per the standing project rules:** research is Opus at xhigh; the writing and the
finished book are Fable 5.2 at medium or high.

---

## 1. The fan chart — build this first

Seven generations from John. It is the honest picture of where this research stands, because the
empty wedges *are* the finding.

What it will show at a glance:
- The **Chastain** quadrant running deep — back to Abraham Chastain Sr., with the Virginia link
  marked as unproven rather than drawn solid.
- The **Jacobs** quadrant stopping dead at **Margaret**, with the wedge beside her — the father of
  her children — blank. Five records across 138 years left that slot empty, and the chart should
  show it empty rather than quietly omit it.
- **John Jacoups** present but thin: named only in his grandson's 1908 letter.
- The **Quinn** line stopping at Henry Edgar Quinn, whose own 1900 census page leaves his parents'
  birthplaces blank while everyone else's are filled.
- The **Mashburn** line running back through Noah into Georgia.

**Colour by evidence grade, not by branch** — Confirmed, Likely, Hypothesis. That turns the chart
into a working document instead of decoration, and it is the single most useful thing it can do.

Build it early and regrow it as the file grows.

## 2. The family book

Chapters, adapted to what this family actually has:

- **Splash:** traditional pedigree.
- **Splash:** the fan chart, zoomable.
- **Father's side — Jacobs and Mashburn.** Margaret is the centre of gravity of the whole book.
- **Mother's side — Chastain and Quinn.** The deep line, Virginia to South Carolina to Georgia to
  Alabama.
- **Places:** Etowah and DeKalb Counties — Attalla, Gadsden, Boaz, Rodentown, Fort Payne,
  Mountainboro. No ocean crossings in this family, so there is no boats chapter; the migration is
  the Appalachian frontier drift southwest, which maps just as well.
- **Wars:** Johnnie Quinn, killed 24 Dec 1944 in the Battle of the Bulge — well documented and well
  painted. Noah Mashburn, 8th Battalion Georgia Infantry, 1862. John T. Tanner, "killed in battle"
  on his widow's sworn pension form, regiment unknown.
- **The mysteries chapter**, which in this family is unusually strong: who fathered Margaret's
  children; who her mother was; whether the Chastains really reach Manakin Town; the unexplained
  2.3% Spanish & Portuguese; and the five Fort Payne weddings across eighty-five years.
- **Per-ancestor index** and a **hyperlinked bibliography**.

### An editorial rule for this book
Carry the evidence labels onto the page. Where something is family tradition, say so and name who
said it and when. The 1906 affidavit, the rejected application, the modern plaque on Margaret's
grave and a story told down the generations are four different kinds of thing, and the book is
better — not worse — for showing which is which.

### Images
Public-domain paintings exist for the Battle of the Bulge. Record images — the 1908 letter in
James's own hand, the examiner's rejection, the marriage bonds — are the most powerful illustrations
this family has, and they are documents rather than portraits, which suits the subject.

**Note:** John has not yet approved downloading record images into `evidence/`. The book needs them,
so that decision has to be made before it can be built.

### Interactive
The migration map is the one worth doing: Virginia 1700s → Greenville District, South Carolina →
Hall and Lumpkin Counties, Georgia → Cherokee County, Alabama → Etowah County. Press play and watch
it move southwest across five generations.

---

## Order of work

1. Fan chart, now, coloured by evidence grade.
2. Settle the `evidence/` download question — the book cannot be illustrated without it.
3. Build the book in Fable once the outstanding records are in: the 1939 certificate, whatever comes
   back from the Rodentown cousins, and whatever Aunt Joan remembers.
