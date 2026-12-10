

<!--
  Companion to the chronique "ChatGPT, édition 1759" -- NOT submitted to the journal (Gilbert, 2 Oct
  committee decision: no annex, just a link to the GitHub repository from the chronique itself). Kept
  here as documentation in that repository: https://github.com/friendly/chatgpt-1759.
  Executable Quarto document: it sources oracle.R and runs it, so the output shown is the program's own.
  Build with:  python build.py   (renders in a temp folder and writes Annex.docx and Annex.md, the
  version GitHub displays); python build.py --pdf also writes Annex.pdf
  Not included here on purpose: the program itself (oracle.R) and its tests (oracle-tests.R) stay separate files.
-->

# Migneret’s Oracle in R

*A companion to “ChatGPT, édition 1759”*, by Michael Friendly

## What this is

The column describes the procedure in Migneret’s pamphlet (1759) by
which a question of nine words yields a Latin hexameter. This document
presents a short R program that carries out that procedure, and shows
what it does. The program is a separate file, `oracle.R` (about 220
lines of base R, including the two tables of the pamphlet), and comes
with `oracle-tests.R`, a set of 40 checks against the worked examples
printed in the pamphlet. It is meant to be read as a transcription of
Migneret’s instructions into code: each step of the column is a small
function, and `Oracle()` chains them.

The files are in the `R/` folder of the public GitHub repository
<https://github.com/friendly/chatgpt-1759>: `oracle.R`,
`oracle-tests.R`, and `oracle-modern.R` (the Oracle asked four modern
questions, referred to in the column). Download or clone the repository
and work from its top folder; in RStudio, opening `chatgpt-1759.Rproj`
does this.

To use it, source the program and ask a question. The `encoding`
argument matters on systems where R does not read files as UTF-8 by
default.

``` r
source("R/oracle.R", encoding = "UTF-8")
```

## Using the Oracle

`Oracle(question, output, show.steps)` takes a question as a single
string, or as a vector of words. The question of Table 1 in the column,
in Migneret’s words:

``` r
Oracle("Celui que j'aime deviendra-t-il cette année mon époux ?")
```

    Ecce equidem licite prædicit talia numen.

With `show.steps = TRUE`, the program shows every step of the column:
the nine words, their letter sums, the key of remainders modulo 9, the
triangle, the six lines of the grid with the numbers they yield, and the
look-up in the two tables. Here it is for the second question of Table
1, spelled as in the pamphlet, with the eighteenth-century *François*:

``` r
Oracle("La paix sera-t-elle prochaine et avantageuse aux François ?",
       show.steps = TRUE)
```

    Step 1. Nine words
      la  paix  sera-t  elle  prochaine  et  avantageuse  aux  françois

    Step 2. Letter sums
      12    46      60    32         85  24          110   42        81

    Step 3. Sums mod 9 (a remainder of 0 counts as 9): the nine-digit key
       3     1       6     5          4   6            2    6         9

    Step 4. The triangle
      3 1 6 5 4 6 2 6 9
       4 7 2 9 1 8 8 6
        2 9 2 1 9 7 5
         2 2 3 1 7 3
          4 5 4 8 1
           9 9 3 9
            9 3 3
             3 6
              9

    Step 5. Six lines: column A is the band; digits of B-G become numbers
      I    band 9   digits 5 8 9 9 4 9   numbers 24 33 45 54 57 72
      II   band 6   digits 6 7 4 5 2 2   numbers 21 33 42 45 54 63
      III  band 3   digits 9 7 1 3 2 5   numbers 15 27 36 42 57 66
      IV   band 9   digits 3 8 9 1 9 2   numbers 27 33 45 48 63 69
      V    band 1   digits 3 6 8 1 4 7   numbers 11 20 35 41 50 59
      VI   band 3   digits 3 9 2 6 2 6   numbers 15 24 39 42 57 60

    Step 6. Each number is looked up in its band: part -> cell -> word
      I    parts G F E D C B   cells c  r  e  +  d  o    word credo
      II   parts G F E D C B   cells s  a  +  t  j  s    word satis
      III  parts G F E D C B   cells l  j  c  +  j  te   word licite
      IV   parts G F E D C B   cells do na b  j  +  t    word donabit
      V    parts B D F G E C   cells +  f  oe +  de ra   word fœdera
      VI   parts G F E D C B   cells n  +  u  m  e  n    word numen

    Credo satis licite donabit fœdera numen.

The machine reads letters, not meaning. With today’s spelling,
*Français*, the last sum changes and so does the answer:

``` r
Oracle("La paix sera-t-elle prochaine et avantageuse aux Français ?")
```

    Forte petis iuste promittit iubila tempus.

The arithmetic does not care about the language of the question. Any
question of nine words with no W works (there is no W in Migneret’s
alphabet):

``` r
Oracle("Shall the one I love become my husband soon")
```

    Tanta lubens cupido nonindet prospera sydus.

## A Helpful Oracle

Migneret requires exactly nine words, and assures the reader that it is
“always easy” to put a question in that form. The program tries to be as
helpful as he is: when the count is wrong, it says how many words it
found, shows them, and says how many to add or remove.

``` r
answer <- tryCatch(
  Oracle("Celui que j'aime deviendra-t-il mon époux ?"),
  error = function(e) e)
cat(conditionMessage(answer))
```

    The Oracle listens gladly, but Migneret's machine weighs questions of exactly nine words, and I count 7 in yours:
      celui | que | j'aime | deviendra-t | il | mon | époux
    Add 2 more words (Migneret pads with words like "bientôt" or "cette année"), and I shall be happy to answer. Have no fear: as Migneret assures us, "il sera toujours facile d'en exprimer le sens dans ce nombre de termes" (p. 20).
    (I count as he does: a euphonic "-t-" stays with the word before it, so "deviendra-t-il" is two words, "deviendra-t" and "il".)

## How the program follows the pamphlet

<div custom-style="Titre illustration">

Table A1: The steps of the column and the functions of `oracle.R`

</div>

| Step | Functions | Pamphlet | What they do |
|:---|:---|:---|:---|
| 1 | `normalize_question()`, `check_nine()` | pp. 20–21 | Split the question into exactly nine words; a euphonic *-t-* stays with the word before it |
| 2 | `word_sums()`, `letter_values` | pp. 22–25 | Letter to number (A = 1 … Z = 23, I = J, U = V, no W); one sum per word |
| 3 | `mod9()` | pp. 25–26 | Remainder of each sum divided by 9; a remainder of 0 counts as 9 |
| 4 | `mix_triangle()` | pp. 26–30 | Remainders of adjacent pairs, row by row, down to a single digit |
| 5 | `triangle_columns()`, `grid_from_triangle()`, `grid_numbers()` | pp. 33–43 | Read the triangle in columns, lay it out in six lines by seven columns, turn each digit into a number |
| 6 | `look_up()`, `tabula_prima`, `tabula_secunda` | pp. 46–52 and plate | Look the numbers up in the two tables, and read the letters that spell each word |

<div custom-style="Légende illustration">

Reading note: page numbers are those printed in the pamphlet. `Oracle()`
chains the six steps; `format_steps()` and `print.oracle()` display
them.

</div>

<div custom-style="Crédits illustration">

Credits: the author.

</div>

Steps 3 and 4 are the shortest in the program. In R, Migneret’s
remainder (zero counting as 9) and his whole triangle take four lines:

``` r
mod9 <- function(x) (x - 1) %% 9 + 1

mix_triangle <- function(key) {
  Reduce(function(row, i) mod9(head(row, -1) + tail(row, -1)),
         seq_len(length(key) - 1), key, accumulate = TRUE)
}
```

## What the Oracle can say

Implementing Step 5 showed something the pamphlet does not say. Every
digit of the grid except those of column A is used only to compute
numbers, and those numbers lead to the same part of the tables whatever
the digit was. The proof is by construction: below, the digits of
columns B to G are all set to 1, and only the band (the digit of column
A) is varied. The program then spells, for each of the six lines of the
verse and each of the nine bands, the word that the tables give.

``` r
roman <- c("I", "II", "III", "IV", "V", "VI")
dummy <- matrix(1, 6, 7, dimnames = list(roman, LETTERS[1:7]))
word_for <- function(band, line) {
  g <- dummy
  g[, "A"] <- band              # only the band varies
  look_up(g, grid_numbers(g))$verse[line]
}
words <- outer(1:9, 1:6, Vectorize(word_for))
```

<div custom-style="Titre illustration">

Table A2: The 54 words the Oracle can say

</div>

| Band | I     | II      | III      | IV          | V        | VI        |
|:-----|:------|:--------|:---------|:------------|:---------|:----------|
| 1    | dico  | etensm  | fausto   | rumpet-tibi | fœdera   | fatum     |
| 2    | ista  | petis   | cupido   | complebit   | talia    | casus     |
| 3    | ecce  | scias   | licite   | nonindet    | prospera | numen     |
| 4    | tanta | nimis   | dubie    | solvet-tibi | commoda  | sydus     |
| 5    | forte | lubens  | uotis    | promittit   | gaudia   | hic-annus |
| 6    | iure  | satis   | certo    | prædicit    | iubila   | thema     |
| 7    | mille | magis   | dominans | uovet-tibi  | sœcula   | carmen    |
| 8    | nonne | optas   | iuste    | non-reddet  | prœmia   | tempus    |
| 9    | credo | equidem | merito   | donabit     | debita   | cœlum     |

<div custom-style="Légende illustration">

Reading note: the word at position $i$ of the verse (the column headed
by the roman numeral for $i$) is the one in the row for band $j$ (the
digit of column A). The words are spelled as the tables give them: *u*
for *v*, *i* for the *j* of the plate, the ligatures as Migneret prints
them. Five cells are two Latin words run together, since the tables have
no way to mark a space; the hyphen shows that reading: *rumpet-tibi*,
*solvet-tibi*, *uovet-tibi*, *non-reddet* and *hic-annus*. *Etensm*
(position II, band 1) is probably a misprint for *etenim*; *nonindet*
(position IV, band 3) looks like a similar compound beginning *non-*,
but the second word is unclear, so no split is shown.

</div>

<div custom-style="Crédits illustration">

Credits: computed by `oracle.R` from the tables of the pamphlet
(Migneret, 1759, plate between pp. 54 and 55).

</div>

There are nine words at each of six positions, and nothing else: the
Oracle can say exactly $9^6$ = 531,441 verses, whatever the question,
and every one of them differs from the others. That the digits other
than the six bands do not matter can also be checked on random keys:
replacing the digits of columns B to G by random digits never changes
the verse.

``` r
set.seed(1759)
same <- replicate(1000, {
  key <- sample(1:9, 9, replace = TRUE)
  g <- grid_from_triangle(mix_triangle(key))
  g2 <- g
  # scramble columns B to G
  g2[, -1] <- sample(1:9, 36, replace = TRUE)
  identical(look_up(g, grid_numbers(g))$verse,
            look_up(g2, grid_numbers(g2))$verse)
})
all(same)
```

    [1] TRUE

The six bands are the right-hand edge of the triangle, and the last
entry of row *r* of the triangle depends only on the last *r* digits of
the key. So the words of the question do not count equally. The first
word can alter only the first word of the verse:

``` r
q <- c("celui", "que", "j'aime", "deviendra-t", "il",
       "cette", "année", "mon", "époux")
Oracle(q)
```

    Ecce equidem licite prædicit talia numen.

``` r
Oracle(replace(q, 1, "ce"))
```

    Nonne equidem licite prædicit talia numen.

while the last word can alter all six:

``` r
Oracle(replace(q, 9, "ami"))
```

    Tanta etensm dubie uovettibi prospera sydus.

The Oracle sees a word only through its letter sum modulo 9. *Époux*
(75) and *mari* (39) both leave a remainder of 3, so the two questions
get the same answer, word for word:

``` r
Oracle(replace(q, 9, "mari"))
```

    Ecce equidem licite prædicit talia numen.

## Checks

`oracle-tests.R` (run with `Rscript R/oracle-tests.R` from the repo
root) makes 40 checks. The expected values come from the pamphlet, not
from the program: the four questions of pp. 20–21 (nine words each), the
sums, key and triangle of the worked examples (pp. 25 and 53), the grid,
numbers, parts and cells of the first example (pp. 36, 44 and 49–52),
and the two verses printed on pp. 52 and 55. Further checks concern the
transcribed tables: the 162 numbers of the first table all follow the
pattern the arithmetic dictates, and every cell of the second is a
letter, a syllable or a “+”.

The two printed examples confirm directly 60 of the 324 cells of the
second table. The others rest on a careful reading of the plate, and on
the fact that all but two of the 54 words they spell read as Latin
(Table A2). A misreading of a cell would be likely to show up as a
non-word in that table.

## Conventions of the transcription

The plate prints the long *s* (ſ), which is transcribed as *s*, and a
*j* where the verses print an *i*; the program converts one to the other
in its output. The pamphlet sets *ae* and *oe* as ligatures (*prædicit*,
*fœdera*); `typeset_latin()` does the same when a verse is printed. The
verses printed on pp. 52 and 55 read *licitè*, with a grave accent,
where the tables spell *licite*; the program returns the latter.

## Bibliography

<div id="refs" class="references csl-bib-body hanging-indent"
entry-spacing="0" line-spacing="2">

<div id="ref-Migneret1759" class="csl-entry">

Migneret, P.-J. (1759). *Invention d’une manufacture et fabrique de
vers, au petit métier, ou l’art de versifier par les seules règles du
calcul numérique*. Arkstée & Merkus.
<https://github.com/friendly/chatgpt-1759/blob/main/migneret_1759.pdf>

</div>

</div>
