# MTL Testing

Notes and findings from my research project at IISc (September 2025 – March 2026), advised by
[Prof. Deepak D'Souza](https://www.csa.iisc.ac.in/~deepakd/).

**Problem.** Suppose an Intelligent Electronic Device (IED) implements a protection function, and
we have a **Metric Temporal Logic (MTL)** specification over its inputs and outputs. How do we
test whether every timed input/output behaviour of the device satisfies the specification? The
case study is the **auto-recloser**, the function that closes a circuit breaker again after a
fault has been cleared.

## Contents

| Path | What it is |
|---|---|
| `findings/autorecloser-automaton.pdf` | Two models of the auto-recloser: (1) a symbolic timed automaton that monitors the MTL property and reaches a violation state exactly when the property fails; (2) a parameterised timed input/output automaton (TIOA) of the auto-recloser, with its locations, clocks, invariants and transitions. The timer parameters are dead time, reclaim time and pulse lengths. |
| `findings/autorecloser-tioa.png` | Diagram of the auto-recloser TIOA. |
| `findings/autorecloser-tioa.drawio` | Editable source of the diagram ([draw.io](https://app.diagrams.net)). |
| `slides/adaptive-testing-presentation.pdf` | Presentation of *Adaptive Testing for Specification Coverage* (Bartocci, Bloem, Maderbacher, Manjunath, Ničković): interface-aware signal temporal logic (IA-STL), symbolic automata, and test generation as a cooperative reachability game. |
| `slides/online-testing-uppaal-presentation.pdf` | Presentation of *Online Testing of Real-Time Systems Using UPPAAL* (Larsen, Mikučionis, Nielsen): the T-UPPAAL tool, the rtioco conformance relation, and a randomised online testing algorithm on symbolic states. |

## References

- E. Bartocci, R. Bloem, B. Maderbacher, N. Manjunath and D. Ničković, *Adaptive Testing for
  Specification Coverage* ([arXiv:2010.06674](https://arxiv.org/abs/2010.06674)).
- K. G. Larsen, M. Mikučionis and B. Nielsen, *Online Testing of Real-time Systems Using UPPAAL*,
  LNCS 3395.
- J. Bengtsson and W. Yi, *Timed Automata: Semantics, Algorithms and Tools*.
- IS/IEC 60255-121:2014, *Measuring relays and protection equipment, Part 121: Functional
  requirements for distance protection*.
- ABB REL670 technical manual (1MRK 506 370-UEN), auto-recloser function (SMBRREC).

The papers, standards and manuals themselves are not included in this repository.
