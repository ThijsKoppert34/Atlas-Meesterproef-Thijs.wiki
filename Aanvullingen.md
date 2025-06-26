# Wat heb ik gedaan:

Deze update bevat meerdere verbeteringen op het gebied van design, interactie en content, met als doel de gebruikservaring te verbeteren en de structuur van het project te verduidelijken.

---

## Typografie & Toegankelijkheid

- Overal `font-size: clamp()` toegepast voor **responsieve typografie**
- Een **leesbaar font** ingeladen op de *Over ons*-pagina vanwege de hoeveelheid tekst
- Straatnamen zijn nu zichtbaar bij keyboard-navigatie op de homepage (*focus via Tab*)
- **Scroll feedback** toegevoegd op mobiel via `media queries`

---

## Navigatie & Paginastructuur

- De knoppen *Straten* en *Verhalen* rechtsboven vervangen door een nieuwe **Over ons**-pagina:
  - Bevat uitleg over de opdracht
  - Contactmogelijkheid toegevoegd
- Toegevoegd op verschillende pagina’s:
  - `Ga terug naar home`-knop op straatpagina's, generieke verhalen en gedetailleerde verhalen
  - `Volgende straat` & `Vorige straat`-knoppen onderaan elke straatpagina

---

## Straatpagina Verbeteringen

- **Unieke achtergrondafbeelding per straat** toegevoegd voor visuele herkenbaarheid
- **Achtergrondafbeelding van de Oosterparkbuurt** ingesteld als default voor straatpagina’s
- Straatpagina’s:
  - Scrollbaar gemaakt
  - Mobiele animaties uitgeschakeld voor betere performance

---

## Interactie & Animaties

- Hover feedback toegevoegd in de sidebar:
  - Straten lichten op bij hover
- **Animatie van lampjes vertraagd** wanneer er slechts één huis staat, zodat het effect rustiger overkomt maar nog steeds werkt

---

## Over ons-pagina

- Nieuwe pagina toegevoegd met:
  - Uitleg over wie het 4mei comité is
  - Contactgegevens
  - Mogelijkheid om bestande te uploaden

---