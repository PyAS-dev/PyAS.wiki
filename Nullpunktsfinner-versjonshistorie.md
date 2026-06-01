# 0.0.1 – Alpha Release

**Nytt**

- **Støtte for førstegradslikninger** \[$`ax + b = 0`$\] inkludert:

  - Automatisk visning av desimaltall

- **Støtte for andregradslikninger** \[$`{ax}^{2} + bx + c = 0`$\]:

  - Løser både reelle og komplekse løsninger.

  - Viser løsninger i desimalform.

<!-- -->

- **Interaktiv tekstbasert meny**:

Valg mellom førstegrad- og andregradslikninger

**Bugs**

• B1 - Programmet kan kræsje ved feil input (f.eks. bokstaver i stedet
for tall).

# 0.1

**Nytt**

- **Støtte for brøksvar**

  - Automatisk visning av både desimaltall og brøkform.

  - Viser løsninger i både desimalform og brøkform når mulig.

  - Bruk av fraction.limit_denominator() for å vise løsninger i rasjonal
    brøkform.

- **Input-validering**

> Avslutter korrekt ved spesielle tilfeller (for eksempel $`a = 0`$ i
> førstegrad og andregrad).

# 0.1.15 – To Ukjente

**Nytt**

- **Likningssett med to ukjente (2x2 systemer):**

  - Bruker determinanter for å finne løsning.

  - Varsler hvis systemet ikke har en entydig løsning
    \[$`\det(A) = 0`$\].

# 0.2.2 – Stiloppdateringen

**Nytt**

- Automatisk visning av både desimaltall og brøkform (Q-løsning).

- Bruker unicode til å vise ‘’logisk og‘’ og ‘’logisk eller’’

**Bugs**

- B2 - Små formateringsfeil mulig med -0.0 ved utskrift.

# 0.2.5

**Nytt**

- Viser versjonnummer øverst på linje 1

# 0.2.11

**Nytt**

- Skriver nå andregradsuttrykk også på faktorisert form

# 0.5.27 – SymPy oppdateringen

**Nytt**

- Full omskriving av koden

- Løser likninger og likningsystem symbolsk istedenfor numerisk

- Bruker nå sympy og math-biblioteket

- Andregradsuttrykk ikke lenger skrevet på faktorisert form

- Viser ikke lenger svar i desimalform

# 0.6.15 – Matematiske funksjoner

**Nytt**

- Nytt modul: Matematiske funksjoner

Implementert 54 matematiske funksjoner fra grunnleggende aritmetikk til
avanserte spesialfunksjoner:

- Full menybasert tekstgrensesnitt for enkel navigering gjennom alle
  funksjoner.

> **Forbedringer**

- Standardisert **input og output** med sympy for numeriske og symbolske
  uttrykk.

- Alle funksjoner håndterer nå **flytende punkt- og sympy-input**,
  inkludert komplekse tall der relevant.

- Menyvalg støtter **både tall med og uten ledende nuller** (f.eks. 01 =
  1).

# 0.6.22 – Algebra-modulen

**Nytt**

- Nytt modul: Algebra

- Interaktivt konsollverktøy for algebraiske og numeriske operasjoner.

- Støtte for symbolsk algebra ved hjelp av **SymPy**.


**Forbedringer**

- Interaktiv meny med tre kolonner for enkel navigasjon.

- Bred støtte for både numeriske og symboliske beregninger.

- Unngår avhengighet av eksterne biblioteker utover sympy.

**Notater**

- `left_side` og `right_side` er foreløpig merket som under utvikling.

- Algebra-modulen kan brukes direkte fra terminalen via menyvalg.

**Bugs**

- B3 – `irrational_factor` fungerer foreløpig ikke

# 0.9.3 – Kalkulus-modulen

**Nytt**

- Nytt modul: Kalkulus

- Konsollverktøy for symbolske og numeriske operasjoner.

- Støtte for symbolsk analyse ved hjelp av **SymPy**.


**Bugs**

- B4 – `bezier_curve` fungerer ikke

- B5 – `solve_ode` fungerer ikke

# 0.9.21

**Nytt**

- Fikset `solve_ode`

# 0.9.23 – Betaprogrammet

**Nytt**

- Betaprogrammet er et tilbud der man kan betateste modulene før
  offisiell utgivelse i 2026. Filene finnes på
  <https://github.com/PyAS-dev/PyAS>

- Send gjerne tilbakemeldinger via Teams eller via papir til 9R

# 0.10.18 – Lineær Algebra-modulen

**Nytt**

- Nytt modul: Lineær Algebra

- Konsollverktøy for symbolske og numeriske operasjoner.

- Støtte for symbolsk analyse ved hjelp av **SymPy**.



> **Notater**

- Forbredningen av PyAS har startet og fullstending versjon kommer 22.
  Februar, 2026

# 0.11.7 – Foreningen

**Nytt**

- Alle moduler er nå forent og kommandoer kan kalles direkte fra en
  kjernemodul `pyas_core`

Har nå tatt bort menyer i alle moduler sammen med `left_side` og
`right_side`.

Fikset `bezier_curve`.

# 1.0.0 – Release

**Nytt**

- Gjorde variabelnavn mer beskrivende

- Fikset `irrational_factor`

**Notater**

- Det blir mer polishing av eksisterende moduler for de neste månedene
  så oppdateringer blir mindre

# 1.1.19

**Nytt**

- Fikset `absolute_value`, `sign`, `arctan2`, `dirac` og `heaviside`

# 1.2.5

**Nytt**

- Flyttet all dokumentasjon til https://github.com/PyAS-dev/PyAS/wiki

# 1.2.7

**Nytt**

- Nye kommandoer

- Endret mange kommandoer til å måtte referere eksplisitt hvilke variabler den skal ta hensyn til

- Støtter nå løsning av likningssystem av både algebraiske og ordinære differentiallikninger sammen med de numeriske ekvivalentene.

# 1.2.21

**Nytt**

- Tatt bort `complex_solutions_system`, `complex_solutions`, `complex_roots`

# 1.3.10

**Nytt**

- Endret navnet til mange kommandoer. Se PyAS Manual for mer informasjon

- Vi bruker nå en ny navnemetode der vi bruker PascalCase hvis det er lengere enn 1 ord, snake_case hvis det er ett ord og ellers den aksepterte matematiske forkortningen.