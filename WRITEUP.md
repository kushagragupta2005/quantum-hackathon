# Team Heckers - Track 3: Quantum Cryptography (BB84 QKD)

**Team name:** Heckers
**Team members:** Kushagra Gupta (24BCE1671)
**Institution:** VIT Chennai
**Track:** Track 3 - Quantum Cryptography

## Problem
Eavesdropping on classical networks can go unnoticed, while quantum mechanics makes any interception physically visible. Students find BB84 hard to picture from equations alone.

## Solution
An interactive BB84 Quantum Key Distribution simulator:
- Alice sends random bits as photons in random bases: rectilinear (+) or diagonal (x).
- Bob measures each photon in a random basis; they publicly compare bases and keep only the matches (sifting).
- An **Eve mode** toggle adds an intercept-and-resend attacker. Eve guesses the wrong basis half the time, disturbs the photon, and the Quantum Bit Error Rate (QBER) jumps to about 25%.
- Above about 11% QBER the simulator flags "Eavesdropper detected - abort".

## Results (bb84_simulation.ipynb, 4,000 photons, seed 42)
| Scenario | Sifted key | QBER | Verdict |
|---|---|---|---|
| No Eve | 2,023 | 0.0% | secure |
| Eve (intercept-and-resend) | 1,975 | 23.8% | abort |

## Links
- Live demo: https://kushagragupta2005.github.io/quantum-hackathon/
- Code + notebook: https://github.com/kushagragupta2005/quantum-hackathon
- Video: https://drive.google.com/drive/folders/14LGOne-H01rBJWVxGYFFi6vOr5ZrQPeh
- Dataset referenced: https://www.kaggle.com/datasets/bigquery/chrome-user-experience-report

## Files
- `index.html` - interactive simulator (open in any browser)
- `bb84_simulation.ipynb` - Python notebook, standard library only
