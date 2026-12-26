# Sherlog: a Racket inference engine

**Sherlog is a rule-based inference engine (an expert system) written from scratch in Racket.** You give it if–then rules and some facts, and it reasons
its way to new conclusions, in both directions:

- **Forward chaining** starts from the facts and derives everything that follows, showing which rule proved each fact.
- **Backward chaining** starts from a question like "who is a villain?" and works back to the facts that prove it.

It ships with two knowledge bases: one **identifies animals** from what you observe about them, and one works out
**the role a cartoon character plays** in its story (hero, villain, sidekick…).

> Status: **complete**. Built by a team of four as Project 2 of CSC 3315 (December 2026). All 31 tests pass.

## Example

Ask a question with backward chaining:

```text
$ racket -l racket/base -t backward.rkt -e "(query '(cheetah ?x))"
'((cheetah chester))

$ KB=cartoons.kb racket -l racket/base -t backward.rkt -e "(query '(villain ?x))"
'((villain tom) (villain ursula) (villain mother-gothel) (villain hans) (villain dame-devin) (villain evil-queen))
```

Or derive everything with forward chaining. Each conclusion shows the rule and the facts behind it:

```text
$ racket -l racket/base -t forward.rkt -e "(show-forward)"
(albatross alba)
   by R15 from ((bird alba) (is-good-flyer alba))
(bird alba)
   by R4 from ((flies alba) (lays-eggs alba))
(carnivore chester)
   by R5 from ((mammal chester) (eats-meat chester))
...
```

The rules are plain data, so a new domain needs no new code:

```racket
(R9 (if (mammal ?x) (carnivore ?x) (has-tawny-color ?x) (has-dark-spots ?x))
    (then (cheetah ?x)))
```

## How it works

```text
 animals.kb / cartoons.kb ──▶ load.rkt ──▶ indexed rules and facts
                                                │
                       ┌────────────────────────┴────────────────────────┐
                       ▼                                                 ▼
              forward.rkt                                        backward.rkt
   facts ──▶ fire every rule whose "if" part          goal ──▶ find rules that conclude it
             matches ──▶ new facts ──▶ repeat                   ──▶ prove each "if" part in turn
             until nothing new                                   (with cycle detection)
                       └───────────────── both use unify.rkt ────────────┘
                                 (pattern matching with ?variables)
```

- **Unification** (`unify.rkt`) matches patterns such as `(cheetah ?x)` against facts such as `(cheetah chester)`,
  following the algorithm in *Artificial Intelligence: A Modern Approach* (AIMA, Fig. 9.1).
- **Indexing** (`load.rkt`) keeps facts and rules in hash tables, so the engine only looks at rules that could apply.
- **Forward chaining** (AIMA Fig. 9.3) only re-checks the rules that use a newly derived fact, and can save its
  results to `derived.kb`.
- **Backward chaining** (AIMA Fig. 9.6) returns every answer it can prove, and never loops forever on circular rules.

## Team

- **Badr:** backward chaining (D3, `backward.rkt`).
- **Reda:** the cartoon domain design (D4, `D4-cartoon-domain.md`).
- **Kaouthar:** finished forward chaining (D2, `forward.rkt`).
- **Jihane:** the animal knowledge base, loader and unification (D1), the cartoon knowledge base (`cartoons.kb`), and this repository.

## What's in it

| File | What it does |
|---|---|
| `animals.kb` | The animal knowledge base (D1): 15 rules and 37 facts about the test animals. |
| `cartoons.kb` | The cartoon knowledge base (D4): 22 rules and 38 facts about the characters. |
| `D4-cartoon-domain.md` | The design of the cartoon domain: observations, rules, reasoning chains and the choices we made. |
| `load.rkt` | Reads a knowledge base and indexes it in three hash tables: facts by name, rules by what they conclude, and rules by what they need. `fact-known?` checks whether an exact fact is in the file. |
| `unify.rkt` | Unification (AIMA 3rd ed., Fig. 9.1), plus substitution and variable renaming. |
| `forward.rkt` | Forward chaining (D2, AIMA 3rd ed., Fig. 9.3). Prints each derived fact and its rule. `save-derived` writes the derived facts to `derived.kb`. |
| `backward.rkt` | Backward chaining (D3, AIMA 3rd ed., Fig. 9.6), with cycle detection. `query` returns every instance of a goal it can prove. |
| `try-load.rkt` | Checks that `load.rkt` reads both knowledge bases with the right numbers of rules and facts. |
| `tests-cartoons.rkt` | Backward-chaining tests on the cartoon knowledge base. |

Each `.kb` file has two blocks, written as Racket lists:

1. `(rules ...)`: the if–then rules.
2. `(facts ...)`: the facts about the test individuals.

`load.rkt` finds each block by its name, so the order of the blocks doesn't matter. The facts can be changed without touching the rules.

## Choosing the knowledge base

`load.rkt` reads `animals.kb` unless the `KB` environment variable names another file. A file name with no folder is looked up next to `load.rkt`. Set `KB` before running any program that uses `load.rkt`, and clear it afterwards.

In PowerShell:

```powershell
$env:KB = "cartoons.kb"      # use the cartoon knowledge base
Remove-Item Env:KB           # back to animals.kb
```

In Bash:

```bash
export KB=cartoons.kb        # use the cartoon knowledge base
unset KB                     # back to animals.kb
```

## Running the tests

You need [Racket](https://racket-lang.org/). From the repository folder, run:

```
raco test .
```

This runs every test in the folder and `try-load.rkt`. Run it with `KB` not set: most tests expect the animal knowledge base. `try-load.rkt` and `tests-cartoons.rkt` set `KB` themselves.

The tests sit in a `(module+ test ...)` block at the bottom of the file they check: `unify.rkt`, `load.rkt` and `backward.rkt` each have one. The cartoon tests are in `tests-cartoons.rkt`. To run one file's tests, use `raco test unify.rkt`, for example. `racket unify.rkt` runs nothing, because `racket` skips the test block.

## Running forward and backward chaining

These commands work in PowerShell and in Bash. They use the animal knowledge base unless `KB` is set.

Forward chaining prints every derived fact, each with the rule that concluded it and the facts it used:

```
racket -l racket/base -t forward.rkt -e "(show-forward)"
```

Backward chaining answers one question. This prints `'((cheetah chester))`:

```
racket -l racket/base -t backward.rkt -e "(query '(cheetah ?x))"
```

With `KB` set to `cartoons.kb`, try `(query '(villain ?x))` or `(query '(main-hero ?x))`.

To save the facts that forward chaining concludes, run:

```
racket -l racket/base -t forward.rkt -e "(save-derived)"
```

This writes every derived fact, but not the given ones, to `derived.kb` next to `forward.rkt`, and replaces the old `derived.kb` each time. The first line says which knowledge base the facts came from. The `.kb` knowledge base files are never changed. `derived.kb` is not in the repository: git ignores it.

## Notation

- A fact: `(has-hair chester)` means "Chester has hair."
- A rule: `(R1 (if (has-hair ?x)) (then (mammal ?x)))` means "if ?x has hair, then ?x is a mammal."
- Words that start with `?` are variables. When a rule lists several conditions, all of them must hold.
- Unifying `(has-hair ?x)` with `(has-hair chester)` gives the bindings `((?x chester))`. When two expressions can't be unified, the result is `#f`.

## The animal rules

| Rule | If | Then |
|---|---|---|
| R1 | has hair | mammal |
| R2 | gives milk | mammal |
| R3 | has feathers | bird |
| R4 | flies, lays eggs | bird |
| R5 | mammal, eats meat | carnivore |
| R6 | mammal, pointed teeth, claws, forward-pointing eyes | carnivore |
| R7 | mammal, has hooves | ungulate |
| R8 | mammal, chews cud | ungulate |
| R9 | mammal, carnivore, tawny, dark spots | cheetah |
| R10 | mammal, carnivore, tawny, black stripes | tiger |
| R11 | ungulate, long legs, long neck, tawny, dark spots | giraffe |
| R12 | ungulate, white, black stripes | zebra |
| R13 | bird, does not fly, long legs, long neck, black and white | ostrich |
| R14 | bird, does not fly, swims, black and white | penguin |
| R15 | bird, good flyer | albatross |

## Test animals

Between them, the test animals make every rule from R1 to R15 fire at least once.

| Animal | What the rules conclude |
|---|---|
| chester | cheetah |
| tara | tiger |
| gerry | giraffe |
| zola | zebra |
| olive | ostrich |
| pablo | penguin |
| alba | albatross |
| mystery1 | mammal only: not enough facts to name the species |
| mystery2 | mammal and carnivore only: not enough facts to name the species |

## The cartoon domain

The cartoon knowledge base answers the question "What role does a cartoon character play in its show?" Its 22 rules and the reasons behind them are in `D4-cartoon-domain.md`.

| Characters | What the rules conclude |
|---|---|
| spider-man | main-hero |
| toothless | sidekick |
| pink-panther | trickster |
| tom, evil-queen, ursula, mother-gothel, hans, dame-devin | villain |
| snow-white, ariel, raiponce, elsa, blair-willows | is-hero |
| angelo | is-clever only: not enough facts to name the role |

