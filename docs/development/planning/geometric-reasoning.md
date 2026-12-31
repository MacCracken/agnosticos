# Geometric Reasoning — a geometry proof engine

> Take known facts about a figure, work out what follows, and show every step so that a separate
> program can check it. No trained model is needed.

| Field | Value |
|-------|-------|
| Status | **To look into** (the user, 2026-12-22). Not started, not scaffolded, no name, no consumer yet |
| Owns | nothing yet. A home of its own if it is built, not a part of hisab: hisab calculates, this proves |
| Builds on | [hisab](https://github.com/MacCracken/hisab) (coordinates, an exact turn test) · cyrius `gcd` · bayan (128- and 256-bit integers) |
| Related | the "checker proves it" bullet in [`generative-paradigms.md`](generative-paradigms.md) (trust and verification) · AlphaGeometry's row in [`self-improvement-lane.md`](self-improvement-lane.md) |
| Not this | spatial understanding of rooms or pictures (that belongs with [`multimodal-substrate.md`](multimodal-substrate.md)) · networks with 3D symmetry built in (a line in `generative-paradigms.md`) |

---

## Why it fits

- **It stands on its own without AI.** The published results below come from rules and arithmetic on a CPU.
- **The answer can be checked.** A proof is a list of small steps. The checker can be far smaller than the engine
  that found the proof, and it does not have to trust it.
- **It is the smallest full example of "a program proposes, a sound checker decides".** The planning notes already
  want that for firewall rules and permissions. Geometry has public problem sets to measure against; those do not.

## What exists, and how well it does

The common test is 30 olympiad problems (IMO-AG-30). An easier set has 231 textbook and contest problems.
All numbers are the authors' own. None was reproduced here.

| Method | Trained model? | Olympiad (of 30) | Source |
|---|---|---|---|
| Rules plus algebra, no extra points | no | 14, or 15 in HAGeo's rebuild | [Nature 2024](https://www.nature.com/articles/s41586-023-06747-5), [HAGeo](https://arxiv.org/abs/2512.00097) |
| Wu's method (algebra only, no readable proof) | no | 15 | [2404.06405](https://arxiv.org/abs/2404.06405) |
| Wu's method beside rules plus algebra | no | 21, on a laptop, 5 minutes each | [2404.06405](https://arxiv.org/abs/2404.06405) |
| AlphaGeometry | **yes** | 25, or 24 by HAGeo's count | as above |
| Rules plus algebra, extra points picked at random | no | 25 | [HAGeo](https://arxiv.org/abs/2512.00097) |
| Rules plus algebra, extra points picked by rules of thumb | no | **28** | [HAGeo](https://arxiv.org/abs/2512.00097) (ACL 2026) |

- On the 231 easier problems, Wu's method solves 75 %, rules plus algebra with hand-made heuristics 92.2 %, and
  AlphaGeometry 98.7 % (Nature 2024).
- The Wu result ran on a **Ryzen 7 5800H, the same processor as archaemenid**: 14 of its 15 problems took under
  5 seconds each, and one took 3 minutes.
- HAGeo used a **64-core machine**, up to 4,096 tries per problem and 1.5 hours for the 30 problems. Expect fewer on
  eight cores in the same time. Its rules-plus-algebra pass alone averages 1.75 seconds a problem.
- The rules go back to Chou, Gao and Zhang's deductive database (Journal of Automated Reasoning 25, 2000).
  AlphaGeometry's public list has 43.

**What this says:** the trained model bought AlphaGeometry its extra points, and simple picking has since done as well
or better. So a model is a late option here, not the foundation.

## Mistakes others have already made

Each one is a reason to build the checker first.

1. **A gap nobody noticed.** HAGeo's authors found step 9 of AlphaGeometry's published proof for IMO 2020 problem 1
   to be wrong: it assumes three points lie on a line, and nothing proves it.
2. **A choice nobody wrote down.** Two circles cross at two points. In its published proof for IMO 2009 problem 2,
   AlphaGeometry picked one at random without saying so, and with the other point two of the steps are false
   ([Newclid](https://arxiv.org/abs/2411.11938), a rebuild of the engine).
3. **Facts read off the drawing.** "These points are not on one line" and "these are on the same side" usually come
   from the coordinates of one example figure. They must be listed in the proof as assumptions.
4. **Dividing an angle equation.** Line angles repeat every 180°, so `2x = 0` means `x = 0` **or** `x = 90°`.
   Ordinary elimination divides and loses the second case. *(Our own reasoning, not from a paper.)*
5. **Rounding.** AlphaGeometry's algebra tables hold floating-point numbers and turn them back into fractions with a
   tolerance of 1e-15.

**The way around 4 and 5:** keep angle equations in whole numbers and combine them only by adding whole-number
multiples. The multipliers then *are* the proof of that step, and checking it is one addition. Where a division is
unavoidable, the proof has to name which case the figure picks. Length ratios do not have this problem.

## How to go about it

Each step is useful by itself, and stopping after any of them is fine.

1. **The checker.** A text format for figures, facts and proofs, and a program that accepts or refuses a proof line
   by line. *First step:* write by hand the proof that a triangle in a half circle has a right angle.
   *Done when* it accepts five hand-written proofs and refuses every version with one step changed, removed or
   reordered so that it no longer follows, plus one planted copy of mistake 1 and one of mistake 2.
2. **The figure.** Place the points in coordinates from a fixed seed, and test a claim on several figures before
   trying to prove it. A claim that fails is refuted at once. A claim that holds is only a guess until it is proved.
3. **The engine.** Apply the rules until nothing new appears, and remember why each fact holds. Then read the proof
   backwards from the goal and drop what it does not need. *Done when* every proof it writes passes the checker, and
   the scores on the 231 and the 30 problems are written down beside the published ones.
4. **Extra points**, by HAGeo's rule of thumb: a midpoint, reflection, foot of a perpendicular or crossing is worth
   adding when the coordinates show that it also lies on another line or circle of the figure. Random picking is the
   control it has to beat.
5. **Wu's method**, for problems the rules miss. It needs polynomials with large whole-number coefficients, and it
   gives a yes, not a readable proof.
6. **A model that suggests points**, only if step 4 falls short on something somebody needs.

## What we have, checked 2026-12-22

- **hisab 3.6.0:** points, lines, segments, triangles and spheres, and `orient2d_sign`, an exact test of which way
  three points turn (0 means they lie on a line). It takes no heap memory. Its test for four points on a circle is
  internal, so a public one would be a request to hisab.
- **cyrius:** `gcd`. **bayan:** 128-bit and unsigned 256-bit integers.
- **Missing:** any deduction engine, any proof format or checker, polynomials with exact coefficients. A search of the
  code and docs of all repos found none.

## Before building

- **It has no consumer.** By this arc's own rule, that means it is not scaffolded or named yet. Two candidates: a tool
  an agent can call (direction 6 in [`ml-landscape-review.md`](../ml-landscape-review.md) §8), and teaching.
- **"Not proved" is not "false".** The rules are incomplete, and they say nothing about inequalities. The program has
  to say which of the three it means: proved, refuted by a figure, or not decided.
- **Licences.** AlphaGeometry's code is Apache-2.0 and its other material CC BY 4.0, so its two problem files could be
  used with credit. Newclid's package declares Apache-2.0, though its repository has no licence file. HAGeo's
  repository holds a README and images, no code and no licence. Write ours from the published rules, not from any code.
