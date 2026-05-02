# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

Academic submission for **UFAM — Linguagens de Programação 2026-1, Lista de Exercícios I** (Prof. Dr. Marco Cristo). Authored by Yago Lobato, Daniel Trindade, and Nathã Barbosa. The graded deliverable is one Jupyter notebook: `lista1_Yago_Daniel_Natha_ipynbipynb.ipynb`. A standalone `lista1.kt` file mirrors the Part III Kotlin code so it can be compiled/run outside Jupyter (`kotlinc lista1.kt -include-runtime -d lista1.jar && java -jar lista1.jar`) — the notebook remains the source of truth; if you change the Kotlin in one place, mirror it in the other.

## Notebook structure

The notebook is divided into three parts; do not reorganize them:

- **Part I — Conceptual.** Markdown answers defining functional-programming terms (anonymous/first-class/higher-order/recursive/pure functions, lazy evaluation, monads, recursive data structures).
- **Part II — Farkle in functional Python.** A sequence of small functions building up to a full game simulation: `rolar_dados`, `contar`, `valores_unicos`, `pontos_por_numero`, `pontuacao_jogada`, `turno`, `escolha_heuristica`, and a 1000-game `simular`. The `partida` driver is **provided** in the spec — keep its signature and recursive structure intact.
- **Part III — Kotlin translation.** A standalone `passwordClassification` function (3.1), an LLM-assisted Kotlin port of the Part II Farkle code (3.2), a Kotlin test harness for `pontuacaoJogada` with ≥10 cases (3.3), and a written Kotlin-vs-Python comparison (3.4).

Note: many Part II / Part III code cells are tagged `<language>kotlin</language>` in the notebook source even though Part II must be Python. That tag is a notebook-metadata quirk — write Python in Part II cells regardless.

## Hard constraints on Part II (Farkle, Python)

These are graded requirements, not style preferences. Violating them invalidates the answer:

- **No imperative `for` or `while` loops.** Use recursion, list comprehensions, `map`, `filter`, `reduce`.
- **No mutation.** Build new lists/tuples instead of modifying existing ones. Do not reassign accumulator variables in a loop pattern.
- **Pure functions wherever possible.** The unavoidable impurity is `random.randint` inside `rolar_dados`; isolate it there.
- **Recursion is mandatory** wherever the spec says so explicitly — at minimum: `contar`, `valores_unicos`, `turno`, and `partida`.

## Farkle scoring rules (used by `pontos_por_numero` / `pontuacao_jogada`)

- Each `1` = 100 pts; each `5` = 50 pts (when not part of a triple).
- Triple of `1` = 1000 pts; triple of `2`–`6` = 100 × face value.
- Straight `[1,2,3,4,5,6]` = 1500 pts (consumes all 6 dice). `pontos_por_numero` is defined to **never** receive this arrangement — `pontuacao_jogada` handles the straight case before delegating.
- Six of a kind scores as **two triples** (e.g. six 1s → 2000, six 2s → 400, six 5s → 1000), per the worked examples in cell 1540af5c.
- A roll that scores zero is a **Farkle** — the player loses all points accumulated during the round and the turn ends.

The `partida` driver uses `pontuacao_max=10000` as the win condition. The prose in the spec saying "10 ou mais pontos" is a typo — follow the code (10000).

## Conventions for the Kotlin port (Part III)

- Preserve the functional style: prefer `List`, `map`/`filter`/`fold`, `tailrec` recursion, and immutable `val`. Avoid `var` and mutable collections.
- Match Python function names by camelCase convention (`pontuacaoJogada`, `pontosPorNumero`, etc.) — the test harness in 3.3 calls `pontuacaoJogada` specifically.
- `passwordClassification` returns `Pair<String, List<String>>` where the second element lists *unmet* criteria using the Portuguese labels `tamanho`, `maiúscula`, `minúscula`, `dígito`, `caractere especial` (preserve accents and order).

## Working with the notebook

- Edit cells in place; do not split the deliverable into separate `.py` / `.kt` files. The submission is the notebook itself.
- The filename `lista1_Yago_Daniel_Natha_ipynbipynb.ipynb` contains a duplicated `ipynb` — leave it as-is unless the team agrees to rename. Per the spec, the final submission name should follow `Aluno1_Aluno2_Aluno3.ipynb` in alphabetical order.
- The notebook references images at `img/brasil-brasao.png` and `img/UFAM-logo.png` in the header. That directory does not exist locally; the images render only in the course's environment. Do not attempt to "fix" the broken paths.
