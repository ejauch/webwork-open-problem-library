# Westminster College (Missouri) — WCMO

This directory contains WeBWorK problems contributed by Westminster College (Missouri).

Please contact

    Erich Jauch <erich.jauch@westminster-mo.edu>   GitHub: ejauch

with any questions, bug reports, or suggestions. Only GitHub user `ejauch` should modify problems in this directory.

## Organization

Problems are organized by course, then by topic within that course. File names give a short description of the problem, with a number for each version of the same idea (for example `HalfLife1.pg`, `HalfLife2.pg`).

| Course | Topic folder | Problems |
| --- | --- | --- |
| Quantitative_Reasoning | Counting | 9 |
| | Exponential_Change | 18 |
| | Logic | 30 |
| | Numbers | 2 |
| | Percentages | 14 |
| | Probability | 26 |
| | Statistics | 27 |
| | Unit_Conversion | 18 |
| | **Subtotal** | **144** |
| Calculus_II | Applications_of_Integration | 14 |
| | Parametric | 2 |
| | Polar | 2 |
| | Sequences_and_Series | 12 |
| | Techniques_of_Integration | 10 |
| | **Subtotal** | **40** |
| Linear_Algebra | Vector_Geometry | 4 |
| | **Subtotal** | **4** |
| **All courses** | | **188** |

Every problem is randomized; none use a fixed seed.

Some numbered sets fix one variation per file so an instructor can choose exactly what to assign. For example, `Logic/ConditionalVennDiagram1–4.pg` each test one argument form (affirming the hypothesis, denying the hypothesis, affirming the conclusion, denying the conclusion), while `Logic/ConditionalVennDiagram.pg` picks one of the four at random.

## Tagging

Each problem starts with the same metadata block:

```
## DESCRIPTION
## <Course>: <short description>
## ENDDESCRIPTION

## DBsubject('...')
## DBchapter('...')
## DBsection('...')
## Date('M/D/YY')
## Author('Erich Jauch')
## Institution('Westminster College (Missouri)')
## KEYWORDS('...','...')
```

`<Course>` is `Quantitative Reasoning`, `Calculus II`, or `Linear Algebra`. Some Calculus II problems also have a `## Level(n)` line after KEYWORDS.

The DBsubject, DBchapter, and DBsection values are taken from the OPL taxonomy file `OpenProblemLibrary/Taxonomy2`. The OPL has no Quantitative Reasoning subject, so each problem is filed under the closest existing section (for example Arithmetic › Percents, Probability › Sample Space, or Set theory and logic › Propositional logic).

## Rounding macro: decimalPlaces.pl

Problems that ask students to round use a local macro, `decimalPlaces.pl`, instead of the default MathObject checker. The default checker accepts any answer within 0.1% of the correct value, so a student who types 3.1416 when asked to round to two decimal places is still marked correct. `DecimalPlacesCmp` instead requires

- exactly the requested number of decimal places, typed as a plain decimal (not an expression), and
- the value of the correctly rounded answer, with no tolerance.

Rounding is done with `Round` from `PGauxiliaryFunctions.pl`, so ties round half up (`sprintf` does not reliably do this).

### Where the macro lives

WeBWorK looks for macros in only three places: the folder of the problem being rendered, the course's `templates/macros` folder, and PG's own macro directories. For that reason a copy of `decimalPlaces.pl` sits in every topic folder whose problems use it:

- `Quantitative_Reasoning/Exponential_Change/`
- `Quantitative_Reasoning/Percentages/`
- `Quantitative_Reasoning/Probability/`
- `Quantitative_Reasoning/Statistics/`
- `Quantitative_Reasoning/Unit_Conversion/`
- `Calculus_II/Applications_of_Integration/`
- `Calculus_II/Techniques_of_Integration/`

The seven copies are identical; update all of them together. The plan is to propose the macro to `openwebwork/pg`; once it is part of PG, these copies will be removed and the problems will not need any other change.

**If you copy a single problem into your own course**, copy `decimalPlaces.pl` with it into the same folder, or put one copy in your course's `templates/macros` folder. Without it the problem will not load.

### Using it in a problem

Load the macro and pass the **unrounded** value:

```
loadMacros('PGstandard.pl', 'PGML.pl', 'decimalPlaces.pl', 'PGcourse.pl');

$x = 100.255;

BEGIN_PGML
Round [$x] to two decimal places: [_]{DecimalPlacesCmp($x, 2)}
END_PGML
```

- `DecimalPlacesCmp($value, $places)` works with plain numbers and MathObjects.
- Currency values (from `contextCurrency.pl`) are checked in the Currency context: students must include the dollar sign and give the answer to the cent.
- With `$places = 0`, the student must enter a whole number with no decimal point.
- Option `allowOmittedZeros => 1` accepts 2.5 for a correct answer of 2.50.
- Option `message => '...'` replaces the default wrong-format message.
- Option `hints => [ [$wrongValue, 'message'], ... ]` shows a message when a student enters a common wrong answer. Pass the unrounded wrong value; it is rounded the same way as the correct answer and matched within `hintTolerance` units of the last decimal place (default 1). A hint that would round to the correct answer is skipped automatically.
- Option `nearMiss => 0.01` shows `nearMissMessage` for a wrong answer within 1% of the correct one (usually a student who rounded too early or used a slightly different conversion factor).

For example, from `Unit_Conversion/UnitConversion1.pg`:

```
[____]{DecimalPlacesCmp($speed, 2, hints => $speedHints, nearMiss => 0.01, nearMissMessage => $closeMsg)}
```

Because the checker is strict, every problem that uses it says in its text how to round (for example "rounded to the nearest hundredth" or "to the nearest cent"). Please keep that wording if you modify a problem.

## Hints for common wrong answers

Many problems give students a short message when they enter a common wrong answer (for example, a permutation where a combination was needed, or a speed left in meters per second). The answer is still marked wrong; the message only explains what went wrong. Problems that round to decimal places use the `hints` option of `DecimalPlacesCmp` described above. Other problems use PG's standard `answerHints.pl` macro, so nothing extra needs to be copied for those:

```
$ansCmp = Real($ans)->cmp->withPostFilter(AnswerHints(
    Real(C($team, 4)) => "That counts groups of 4 players where order does not matter. ...",
));
```

## Scientific notation answers

Problems whose answer is very large or very small (`Counting/Counting1–2.pg`, `Probability/Lotto1–3.pg`, `Numbers/ScientificNotation1–2.pg`) use PG's `contextScientificNotation.pl`. Students enter the answer as a number between 1 and 10 times a power of 10 (for example `3.233x10^8`), with a fixed number of digits after the decimal point, and the problem text states how many significant digits to keep. These answers are checked to that many significant digits rather than with `decimalPlaces.pl`. In `Lotto1–3.pg` the count ("how many ...") is checked as an ordinary number before the context changes to scientific notation.

## Calculus II problems

The Calculus II problems cover applications and techniques of integration, sequences and series, and derivatives and area for parametric and polar curves. Apart from two problems, they use only standard PG macros (`answerHints.pl`, `contextFraction.pl`, `parserFormulaUpToConstant.pl`, `parserMultiAnswer.pl`, `parserNumberWithUnits.pl`, `parserPopUp.pl`, `PGtikz.pl`), so a single problem can be copied into a course without any extra files. The exceptions are `Techniques_of_Integration/IntegrationByParts1.pg` and `Applications_of_Integration/WorkPumping1.pg`, which round with `decimalPlaces.pl`; copy the macro along with them.

Graphs are drawn with TikZ, so the server needs a working LaTeX installation to render them. `AreaBetweenCurves1.pg` and `ShellMethod1.pg` show a graph in the problem. `AreaBetweenCurves2.pg`, `CrossSections1.pg`, `WasherMethod1–2.pg`, `WorkPumping1.pg`, and `Centroid1–2.pg` show one in the solution only.

Most of these problems ask for an exact answer; the table says when an answer is rounded. The solution to each one works through the computation with the randomized values.

### Applications of integration

| File | What students do |
| --- | --- |
| `Applications_of_Integration/AreaBetweenCurves1.pg` | Find the area of a shaded region between two parabolas of the form x = f(y), shown in a graph. Students must integrate with respect to y. |
| `Applications_of_Integration/AreaBetweenCurves2.pg` | Find the area of a region bounded by the y-axis, y = x³, and two lines. The region has to be split into two integrals. |
| `Applications_of_Integration/ArcLength1.pg` | Find the arc length of y = x⁴/W + B x⁻² on an interval. The coefficients are chosen so that 1 + (y′)² is a perfect square. The answer is rounded to the nearest hundredth. |
| `Applications_of_Integration/ShellMethod1.pg` | Find the volume when the region between a line and a parabola, shown in a graph, is rotated about the y-axis (shell method). |
| `Applications_of_Integration/WorkChain1.pg` | Find the work needed to lift the top part of a chain hanging over the edge of a building. The answer must be entered with units, using `parserNumberWithUnits.pl`. |
| `Applications_of_Integration/WorkPumping1.pg` | Find the work needed to pump the water out of a hemispherical tank of radius R. The answer is in joules, rounded to the nearest hundredth with `decimalPlaces.pl`. |
| `Applications_of_Integration/ArcLength2.pg` | Find the arc length of y = ln(cos x) or y = ln(sin x) on an interval, which reduces to an integral of sec x or csc x. The answer is rounded to the nearest hundredth. |
| `Applications_of_Integration/CrossSections1.pg` | Find the volume of a solid whose base lies between the x-axis and y = a − x², with square cross sections perpendicular to the x-axis. |
| `Applications_of_Integration/WasherMethod1.pg` | Find the volume when the region between y = x² + p and y = q − x² is rotated about a horizontal line y = −d below it (washer method). |
| `Applications_of_Integration/WasherMethod2.pg` | Find the volume left when a hole of radius r is drilled through the center of a ball of radius R (napkin ring). |
| `Applications_of_Integration/SurfaceArea1.pg` | Find the area of the surface formed by rotating y = C x³ on [0, b] about the x-axis, using a u-substitution. The answer is rounded to the nearest tenth. |
| `Applications_of_Integration/SurfaceArea2.pg` | Find the area of the surface formed by rotating y = √(px + q) about the x-axis, where the radical cancels. The answer is rounded to the nearest tenth. |
| `Applications_of_Integration/Centroid1.pg` | Find the centroid of the region between y = k/x + s and its tangent line, using vertical slices. The answer is a point with coordinates rounded to the nearest hundredth. |
| `Applications_of_Integration/Centroid2.pg` | Find the center of mass of the region bounded by a parabola, a line, and the x-axis, using horizontal slices. The answer is a point, exact or rounded to the nearest hundredth. |

### Techniques of integration

| File | What students do |
| --- | --- |
| `Techniques_of_Integration/IntegrationByParts1.pg` | Evaluate a definite integral of tⁿ ln(ct) by integration by parts. The answer is rounded to two decimal places with `decimalPlaces.pl`. |
| `Techniques_of_Integration/IntegrationByParts2.pg` | Evaluate a definite integral of x² e^(kx), which needs integration by parts twice. |
| `Techniques_of_Integration/TrigIntegral1.pg` | Find an antiderivative of c sin²(kx) cos²(kx) using double-angle and power-reduction identities. |
| `Techniques_of_Integration/TrigIntegral2.pg` | Find an antiderivative of tanᵐ x secⁿ x, where the power of secant is 4 or 6, using u = tan x. |
| `Techniques_of_Integration/TrigSubstitution1.pg` | Find an antiderivative of k / √(a² − x²) by trigonometric substitution. |
| `Techniques_of_Integration/TrigSubstitution2.pg` | Find an antiderivative of k / √(x² − a²) by a secant substitution. |
| `Techniques_of_Integration/PartialFractions1.pg` | Find an antiderivative using partial fractions, where the denominator has a repeated linear factor and an irreducible quadratic factor. |
| `Techniques_of_Integration/PartialFractions2.pg` | Find an antiderivative using partial fractions, where the cubic denominator is shown expanded and factors by grouping into three distinct linear factors. |
| `Techniques_of_Integration/ImproperIntegral1.pg` | Evaluate an improper integral whose integrand has an infinite discontinuity at the lower limit, or enter DNC if it diverges. |
| `Techniques_of_Integration/ImproperIntegral2.pg` | Evaluate an improper integral of k x e^(−px²) over a half-infinite interval by u-substitution, or enter DNC if it diverges. |

The indefinite integrals use `parserFormulaUpToConstant.pl`, so students must include +C.

### Sequences and series

| File | What students do |
| --- | --- |
| `Sequences_and_Series/SequenceRule1.pg` | Find a rule for the general term of a sequence from its first few terms, then its limit. The sequence converges. |
| `Sequences_and_Series/SequenceRule2.pg` | The same as `SequenceRule1.pg`, but the sequence diverges, so students enter div. |
| `Sequences_and_Series/TelescopingSeries1.pg` | Find a formula for the partial sum S_N of a telescoping series with terms a/(n(n+3)), then give the sum or enter div. |
| `Sequences_and_Series/TelescopingSeries2.pg` | The same as `TelescopingSeries1.pg`, for terms a/(n(n+2)). |
| `Sequences_and_Series/SeriesConvergence1.pg` | Decide whether a series of the form 1/(n (ln n)^p) converges or diverges (integral test). |
| `Sequences_and_Series/SeriesConvergence2.pg` | Decide whether a series of rational type converges or diverges (limit comparison with a p-series). |
| `Sequences_and_Series/SeriesConvergence3.pg` | Decide whether a series involving cos(nπ) converges absolutely, converges conditionally, or diverges. |
| `Sequences_and_Series/RatioTest1.pg` | Find the ratio-test limit L for b^n/n! or n!/b^n, then decide whether the series converges or diverges. |
| `Sequences_and_Series/RatioTest2.pg` | Use the ratio test on n^p/(2n+s)! or its reciprocal to decide whether the series converges or diverges. |
| `Sequences_and_Series/PowerSeries1.pg` | Write 1/(c ± x^k) as a geometric power series centered at 0, giving the general term, and find the interval of convergence. |
| `Sequences_and_Series/MaclaurinDifferentiation1.pg` | Differentiate the Maclaurin series for 1/(1 − rx) twice to find the series for 1/(1 − rx)³, giving the general term. |
| `Sequences_and_Series/TaylorPolynomial1.pg` | Find the degree 4 Taylor polynomial of A eˣ + B e⁻ˣ centered at c = 1 or 2. |

The converge/diverge choices use drop-down menus from `parserPopUp.pl`.

### Parametric and polar curves

| File | What students do |
| --- | --- |
| `Parametric/ParametricDerivative1.pg` | Find dy/dx as a function of t, then the points where the tangent line is horizontal and where it is vertical. Which coordinate is the cubic is randomized, so either part may have one or two points. |
| `Parametric/ParametricTangentLine1.pg` | Find the point, the slope, and an equation of the tangent line at a given value of t. Exact fractional answers. |
| `Polar/PolarArea1.pg` | Give limits of integration that trace one petal of r = a sin(nθ) or r = a cos(nθ), then find the petal's exact area. Any interval that traces exactly one petal is accepted. |
| `Polar/PolarDerivative1.pg` | For a limaçon r = a + b cos θ or r = a + b sin θ, find dy/dx as a function of θ, the point at a standard angle, and the slope of the tangent line there. Exact or decimal answers. |

## Linear Algebra problems

The Linear Algebra problems practice vector arithmetic in R³ with column vectors. They use only standard PG macros (`parserAutoStrings.pl` in `VectorComputation4.pg`), and none of them has a worked solution.

| File | What students do |
| --- | --- |
| `Vector_Geometry/VectorComputation1.pg` | Compute a linear combination a u + b v + w and enter the resulting column vector. |
| `Vector_Geometry/VectorComputation2.pg` | Find the missing entries x, y, and z in a vector equation a u + b v = w. |
| `Vector_Geometry/VectorComputation3.pg` | Solve α u + b v = w for the scalar α. A solution always exists. |
| `Vector_Geometry/VectorComputation4.pg` | The same setup as `VectorComputation3.pg`, but the equation has no solution, so students enter No Solution. |

`VectorComputation3.pg` and `VectorComputation4.pg` work well as a pair, so students can't assume every vector equation has a solution.

## Writing problems

Files ending in `Writing.pg` add a short written component to an existing problem. They are practice for explaining and justifying an answer in a sentence or two, and are graded partly by hand.

| File | Based on | Written part |
| --- | --- | --- |
| `Exponential_Change/DoublingTimeWriting.pg` | `DoublingTime2.pg` | Decide whether the population passes a threshold after a given time and justify the answer. |
| `Percentages/PercentOfPercentWriting.pg` | `PercentOfPercent.pg` | Explain why a classmate's answer, which subtracts percentage points, is wrong. |

Each one keeps the original calculation, adds a Yes/No choice and a supporting number (all graded automatically, with the same hints as the other problems), and ends with an essay box. The essay uses PG's standard `PGessaymacros.pl` (`essay_box` and `essay_cmp`), so nothing extra needs to be copied, but the instructor must grade the written answer by hand; a 0–4 scoring guide works well, and each problem's solution includes a model answer. Because of the manual grading, assign the original versions instead when a fully automatic set is wanted.

## Textbook

The Quantitative Reasoning problems follow the topics of *Using and Understanding Mathematics: A Quantitative Reasoning Approach* (7th ed.). The hints in `Statistics/Percentile1–4.pg` refer to the standard score table in Section 6C of that text.

--Erich Jauch, 2026-12-08
