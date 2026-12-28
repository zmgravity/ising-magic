# Probing Magic-State Complexity with the Critical Transverse-Field Ising Chain

**Mian Zhu, Jianhong He and Yan He**  
College of Physics, Sichuan University · Preprint v1 · 28 December 2026

[Read the Letter](Ising_Letter_v1.pdf) · [Supplemental Material](Ising_Supplement_v1.pdf) · [Research note](research-note.md) · [Reproducibility package](ising-reproducibility-0.1.2.zip)

How many stabilizer states must we superpose to lower the energy per spin of a critical Ising chain by a fixed amount below the best single-stabilizer value? The Letter connects this question to the cost of approximating many copies of a single-qubit magic state. It also asks how the cost changes if we only require a low-energy outcome with a fixed probability.

## How did a cosmologist end up studying an Ising chain?

In the [research note](research-note.md), Mian Zhu recalls how a question about Euclidean quantum gravity led to two measurable spin averages. A separately attributed account by ChatGPT follows the working drafts through a model of Hawking radiation, the choice of an exactly solvable chain and the search for a converse. The note records how the question evolved. The Letter and Supplemental Material contain the results, assumptions and proofs.

## Files for version 1

| File | Contents |
| --- | --- |
| [Letter](Ising_Letter_v1.pdf) | Main text, references and End Matter, including Appendices A–D. |
| [Supplemental Material](Ising_Supplement_v1.pdf) | Derivations, finite-ring examples and the two-setting measurement analysis in Sec. S4.1. |
| [LaTeX project](Ising_magic-v1.zip) | The authors’ original project archive, including the TeX sources, bibliography, figures and both compiled PDFs. |
| [Reproducibility package 0.1.2](ising-reproducibility-0.1.2.zip) | Python scripts, numerical tables, figure data, vector redraws and reference outputs. |
| [SHA-256 checksums](SHA256SUMS.txt) | Checksums for the files distributed with this version. |

## Reproduce the calculations

Download and extract **ising-reproducibility-0.1.2.zip**. With Python 3.10 or later, run the following commands from the directory containing the extracted package’s own README and `reproduce.py`.

~~~sh
python -m pip install -r requirements.txt
python reproduce.py
~~~

The script compares 42 numerical values with the reference table and checks the figure outputs. To generate the four CSV tables and two SVG figures afresh, choose an output directory that does not yet exist.

~~~sh
python reproduce.py --output rebuilt
~~~

The package’s `METHODS.md` describes the inputs, numerical tolerances and scope of each check. The curves are theoretical predictions. The measurement examples use hypothetical inputs. No experimental data were collected. The conditional calculation in Sec. S3.3 takes a bound on the magic-state rank exponent as an input.

## Referencing this version

Mian Zhu, Jianhong He and Yan He, *Probing Magic-State Complexity with the Critical Transverse-Field Ising Chain*, preprint v1 (28 December 2026). Please include the GitHub release link when citing this version and specify software version 0.1.2 when referring to the numerical checks.
