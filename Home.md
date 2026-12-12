# ISO2-2026-GrupoA.01-Testing-3 — Problem 3: Smart Greenhouse Irrigation System

**Course:** Software Engineering II (`ISO2`) — Academic Year 2026/2027  
**Group:** `A1.01` — Superior School of Informatics (ESI), UCLM  
**Main Project Wiki:** [ISO26-ISO2-A1.01](https://github.com/paticama/ISO26-ISO2-A1.01/wiki)

---

## 1. Problem Overview
Recommends greenhouse irrigation actions (*Heavy Watering, Light Watering, Critical Watering, Do Not Water, Emergency Drainage, Postponed*) from soil moisture, ambient temperature, rain forecast, and time of day, implemented with a decoupled `SOLID` Maven architecture (`SensorReading`, `IrrigationAdvisor`).

---

## 2. Task Division (Three-Pair Rotation)

| Step | Activity | Pair | Members & GitHub Usernames |
| :---: | :--- | :---: | :--- |
| **Step 1** | Program Implementation (Maven + SOLID) | Pair 3 | Alba de la Mata Domínguez (`@AlbaDeLaMata`) · Rafael Camilo Rubio Quintero (`@Rafbot5098`) |
| **Step 2** | Test Case Design (EC, BVA, Error Guessing, Each-Use, Pairwise/PICT, Decision, MC/DC) | Pair 1 | Antonio Natán Fechete Carpea (`@antoni0C0des`) · Patricia Camacho Rivallo (`@paticama`) |
| **Step 3** | JUnit 5 Test Implementation, Surefire & JaCoCo Execution | Pair 2 | Åsta Emilie Bergum (`@Aasta-EB`) · Victoria Rodríguez Álamo (`@victoriarodriguez5`) |

---

## 3. Test Design Summary (2 Test Units: `TU1` `SensorReading`, `TU2` `IrrigationAdvisor.recommend`)

| Criterion | Total Test Cases | Reduction vs. Combinatorial | Target Achieved |
| :--- | :---: | :---: | :---: |
| **Combinatorial (Cartesian max)** | 3,529 | Baseline | — |
| **Each-Use** | 33 | −99.1% | 100% partitions |
| **Pairwise (PICT)** | 209 | −94.1% | 100% 2-way pairs |
| **Decision Coverage** | 12 | — | 100% (12/12 decisions `D1`–`D12`) |
| **MC/DC Coverage** | 22 compound | — | 100% independent conditions |

---

## 4. Build & Coverage Verification

```bash
mvn clean verify
```
- **Surefire report:** `target/surefire-reports/`
- **JaCoCo coverage report:** `target/site/jacoco/index.html`