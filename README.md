# MLIR, Demystified — An Interview-Prep Course

An interactive, single-page HTML course that teaches how **MLIR** (Multi-Level Intermediate
Representation) works — built for people with **zero compiler background** and focused on
**technical-interview preparation**.

MLIR is the authoritative compiler infrastructure that lives in the
[LLVM monorepo](https://github.com/llvm/llvm-project) under the `mlir/` directory (it originated
at Google and was donated to the LLVM Foundation in 2019).

## ▶️ How to view

Just open **`index.html`** in any browser — no build, no server, no dependencies (only Google Fonts via CDN).

```bash
git clone https://github.com/RajatVerma-p/mlir-demystified.git
cd mlir-demystified
open index.html        # macOS  (or: xdg-open index.html on Linux)
```

## 📚 What's inside

Six scroll-based modules, each with animated diagrams, group-chat visualizations, code↔plain-English
translations, quizzes, glossary tooltips, and explicit **🎤 Interview Question** cards with model answers:

1. **What MLIR Is & Why It Exists** — the reusable-compiler-infrastructure pitch; MLIR vs LLVM IR.
2. **Anatomy of the IR** — Operations ▸ Regions ▸ Blocks ▸ Operations; the recursive structure.
3. **Dialects & TableGen** — extending MLIR with your own ops/types via ODS; Op vs Operation.
4. **SSA, Values & Def-Use Chains** — write-once values, block arguments (no phi nodes), RAUW.
5. **Pattern Rewriting & Canonicalization** — match-and-replace optimization; C++ vs declarative DRR.
6. **Progressive Lowering** — Dialect Conversion from tensors down to LLVM IR and machine code.

## 🛠️ Rebuilding

The page is assembled from parts (`_base.html` + `modules/*.html` + `_footer.html`):

```bash
bash build.sh   # regenerates index.html
```

## Source & attribution

All code snippets are drawn faithfully from the official MLIR documentation and the
[Toy tutorial](https://github.com/llvm/llvm-project/tree/main/mlir/docs/Tutorials/Toy)
in the LLVM monorepo. This course is an independent educational resource.

Generated with the `codebase-to-course` skill.
