# Concert Landing Page


> **Live demo:** https://mariahbork.github.io/artist_landing_page/

A landing page for a fictional concert, built with **HTML and CSS**. The exercise was
structuring a promotional page around a single goal: getting the visitor to buy a ticket.

## Page structure

| Section | Purpose |
|---|---|
| Hero | Banner image, event title, subtitle and the main call to action |
| About the show | Who is performing and why it matters |
| Date and venue | When and where, with an image of the crowd |
| Tickets | Second call to action, linking to the ticket page |
| Lead capture | Form collecting name and email for updates |

## Design decisions

**Two calls to action, not one.** A ticket button at the top catches the visitor who
already decided; a second one after the event details catches the one who needed
convincing. That is the standard structure for a conversion page, and the exercise was
about applying it.

**The lead form as a fallback.** Someone who is not ready to buy can still leave an email
— a lower-commitment action that keeps the visitor reachable.

**Content before style.** The page reads well as plain HTML: the hierarchy comes from the
heading structure, not from font sizes, so it stays usable if the CSS fails to load.

## How to view

```bash
git clone https://github.com/MariahBork/artist_landing_page.git
cd artist_landing_page/"Aula 3 - Atividade"
```

Open `index.html` in the browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Structure

```
Aula 3 - Atividade/
├── index.html    full page markup
├── style.css     layout, hero and form styles
└── images/       banner, performance photo, crowd and logo
```

## What I would do differently

- **Make the hero responsive.** The banner is a fixed-width image; on a phone it would
  either overflow or shrink the text to nothing. A `background-size: cover` hero with a
  minimum height would adapt.
- **Wire the form to a backend.** Submitting does nothing today — the leads go nowhere.
- **Add the date and venue as structured data** (`schema.org/Event`), so search engines
  can show the event directly in results.
- **Reuse the call-to-action button** as a single class instead of styling it twice.

---

**Author:** Mariah Bork · Computer Science, Univali
