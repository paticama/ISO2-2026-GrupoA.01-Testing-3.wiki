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

## Test Suite Implemented (`src/test/java/iso2/irrigation`)

All tests are implemented with **JUnit 5** (`junit-jupiter 5.10.2`) and cover the test units, equivalence classes, boundary values, error guessing combinations (`EG1`–`EG6`), Each-Use, Pairwise, Decision Coverage (`D1`–`D12`), and MC/DC:

| Test Class | Target Unit | Tests | Techniques Covered |
|---|---|---:|---|
| `domain/SensorReadingTest.java` | **TU1** (`SensorReading`) | 30 | EC, BVA, EG (`NaN`, `±Infinity`, `null`, validation order), Each-Use, Decision Coverage & MC/DC (`D10`–`D12`) |
| `domain/IrrigationAdvisorTest.java` | **TU2** (`IrrigationAdvisor`, `IrrigationAction`) | 64 | Each-Use (all final values of `m`, `t`, `r`, `time`), Error Guessing (`EG1`–`EG6`), Pairwise interactions, Decision Coverage (`D1`–`D9`), MC/DC (`D1`, `D4`, `D5`, `D6`, `D9`) |
| `ui/ConsoleAppTest.java` | `ConsoleApp` (UI) | 13 | Injected `BufferedReader` / `PrintStream`: valid inputs, comma decimals (`25,5`), `y`/`yes`/`n`/`no`, invalid format, domain errors, EOF |
| **Total** | | **107** | |

---

## Execution Results (Maven Surefire)

Command executed:

```bash
mvn clean test
```

| Metric | Value |
|---|---:|
| **Tests run** | **107** |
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

- The required **80% minimum coverage threshold** is amply exceeded (**94.7%** instruction coverage and **100%** branch coverage across the entire project).
- All critical business-logic classes (`IrrigationAdvisor` and `SensorReading`) achieve **100% instruction, branch, line, and method coverage**.
- Only `Main.main` remains uncovered because it solely wires `System.in` / `System.out` and delegates execution to `ConsoleApp`.