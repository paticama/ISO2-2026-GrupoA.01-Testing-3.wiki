# ISO2-2026-GrupoA01-Testing-P3 — Testing Report (Step 3)

## Work Distribution by Pairs

| Step | Task | Responsible Pair |
|---|---|---|
| **Step 1** | Program implementation (Maven) | Pair 3 — Alba de la Mata Domínguez & Rafael Camilo Rubio Quintero |
| **Step 2** | Test case design (theoretical exercise) | Pair 1 — Antonio Natán Fechete Carpea & Patricia Camacho Rivallo |
| **Step 3** | JUnit 5 implementation, Surefire & JaCoCo | Pair 2 — Åsta Emilie Bergum & Victoria Rodríguez Álamo |

- **Step 2 document (PDF):** [ISO2-2026-GrupoA01-Testing-P3.pdf](https://github.com/paticama/ISO2-2026-GrupoA.01-Testing-3/blob/main/ISO2-2026-GrupoA01-Testing-P3.pdf)
- **Branching workflow:** dedicated hotfix branch `hotfix/junit-tests` created from `develop`.

---

## Step 2 — Test Case Design Summary (Pair 1)

| Technique | Section | Test Cases |
|---|---|---:|
| Maximum Combinatorial | Sec. 5 | 3529 (`648` TU1 + `2881` TU2) |
| Each-Use (each value at least once) | Sec. 6 | 33 (`16` TU1 + `17` TU2) |
| Pairwise Coverage (IPO / PICT) | Sec. 7 | 209 (`48` TU1 + `161` TU2) |
| Decision Coverage (`D1`–`D12`) | Sec. 8 | 12 (`DC-01`–`DC-12`) |
| MC/DC Coverage (7 compound decisions) | Sec. 9 | 22 (`MC-01`–`MC-22`) |

---

## Step 3 — Test Suite Implemented (`src/test/java/iso2/irrigation`)

All tests are implemented with **JUnit 5** (`junit-jupiter 5.10.2`) and reproduce every single test case and ID from Pair 1's Step 2 document, plus UI tests for `ConsoleApp`:

| Test Class | Target Unit | Tests | Design Sections Covered |
|---|---|---:|---|
| `domain/SensorReadingTest.java` | **TU1** (`SensorReading`) | 76 | Sec. 6 (`TC-TU1-01..16`), Sec. 7 (`PW1-01..48`), Sec. 8 (`DC-01..04`), Sec. 9 (`MC-16..22` + validation order) |
| `domain/IrrigationAdvisorTest.java` | **TU2** (`IrrigationAdvisor`, `IrrigationAction`) | 208 | Sec. 4 (`EG1`–`EG6`), Sec. 6 (`TC-TU2-01..17`), Sec. 7 (`PW2-001..161`), Sec. 8 (`DC-05..12`), Sec. 9 (`MC-01..15`), enum descriptions |
| `ui/ConsoleAppTest.java` | `ConsoleApp` (UI) | 13 | Injected `BufferedReader` / `PrintStream`: valid inputs, comma decimals (`25,5`), `y`/`yes`/`n`/`no`, invalid formats, domain errors, EOF |
| **Total** | | **297** | |

---

## Execution Results (Maven Surefire)

Command executed:

```bash
mvn test
```

| Metric | Value |
|---|---:|
| **Tests run** | **297** |
| **Failures** | **0** |
| **Errors** | **0** |
| **Skipped** | **0** |
| **Build status** | **SUCCESS** |

---

## Code Coverage Report (JaCoCo)

Generated at `target/site/jacoco/index.html` (`jacoco-maven-plugin 0.8.12`).

| Class | Instructions | Branches | Lines | Methods |
|---|---:|---:|---:|---:|
| `iso2.irrigation.domain.IrrigationAdvisor` *(critical)* | 111 / 111 (**100%**) | 30 / 30 (**100%**) | 27 / 27 (**100%**) | 5 / 5 (**100%**) |
| `iso2.irrigation.domain.SensorReading` *(critical)* | 66 / 66 (**100%**) | 14 / 14 (**100%**) | 16 / 16 (**100%**) | 5 / 5 (**100%**) |
| `iso2.irrigation.domain.IrrigationAction` | 63 / 63 (**100%**) | — | 12 / 12 (**100%**) | 3 / 3 (**100%**) |
| `iso2.irrigation.ui.ConsoleApp` | 133 / 133 (**100%**) | 10 / 10 (**100%**) | 34 / 34 (**100%**) | 6 / 6 (**100%**) |
| `iso2.irrigation.Main` *(entry point, excluded)* | 0 / 21 (0%) | — | 0 / 4 (0%) | 0 / 2 (0%) |
| **Total Project** | **373 / 394 (94.7%)** | **54 / 54 (100%)** | **89 / 93 (95.7%)** | **19 / 21 (90.5%)** |

---

## Conclusions

- The required **80% minimum coverage threshold** is amply exceeded (**94.7%** instruction coverage, **100%** branch coverage, **95.7%** line coverage, and **90.5%** method coverage).
- All critical business-logic classes (`IrrigationAdvisor` and `SensorReading`) and `ConsoleApp` achieve **100% instruction, branch, line, and method coverage**.
- Only `Main.main` remains uncovered because it solely wires `System.in` / `System.out` and delegates execution to `ConsoleApp`.