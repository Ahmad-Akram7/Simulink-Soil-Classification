# Soil Classification Models in MATLAB/Simulink

This repository contains two Simulink models that demonstrate selected parts of the Unified Soil Classification System (USCS) and the AASHTO soil classification system. The project is intended for learning and coursework: it makes a small set of soil-property inputs visible as a block-based calculation workflow.

> **Important scope note**
>
> These models are simplified demonstrations, not complete implementations of ASTM D2487 or AASHTO M 145. The documented three-input interface is not sufficient to classify every soil group under either system. In particular, full USCS classification requires gradation information for coarse-grained soils, while AASHTO classification uses additional sieve-analysis results and may require a Group Index calculation. Do not use the displayed result as a geotechnical design decision or a substitute for a laboratory classification report.

## Models included

| Model | Standard referenced | What this project demonstrates |
|---|---|---|
| USCS | ASTM D2487 | A simplified plasticity-based distinction for selected fine-grained soils |
| AASHTO | AASHTO M 145 | A simplified group classification demonstration using limited soil-property inputs |

The models are useful for inspecting the decision logic and understanding how Atterberg limits relate to soil classification. Their output coverage is limited to the cases implemented in the Simulink diagrams.

## Requirements

- MATLAB R2023b or later is specified by the project.
- Simulink.

## Get started

Clone the repository:

~~~bash
git clone https://github.com/Ahmad-Akram7/Simulink-Soil-Classification.git
cd Simulink-Soil-Classification
~~~

Open the relevant model file from MATLAB:

- USCS_Model/USCS_Soil_Model.slx
- AASHTO_Model/AASHTO_Soil_Model.slx

In each model, the README identifies three Constant blocks:

| Block | Meaning | Documented input range |
|---|---|---|
| PercentPassing200 | Percentage passing the No. 200 (0.075 mm) sieve | 0–100% |
| LiquidLimit | Liquid limit, LL | approximately 20–100+ |
| PlasticLimit | Plastic limit, PL | approximately 10–60+ |

Edit the Constant block values, run the model, and inspect the Display block. Confirm the actual block names, units, and supported input ranges in the model before running a new case.

## USCS model

The USCS model is documented as using the percentage passing the No. 200 sieve and Atterberg limits to demonstrate selected fine-grained soil groups.

The simplified logic shown in the original project is:

1. Use the percentage passing No. 200 to distinguish the fine-grained branch.
2. Calculate the plasticity index: PI = LL − PL.
3. Use the liquid limit to distinguish low and high plasticity.
4. Use the Casagrande A-line relationship to distinguish clay-like and silt-like behavior.

The original README lists these output symbols:

| Symbol | General description |
|---|---|
| CH | Inorganic clay of high plasticity |
| CL | Inorganic clay of low plasticity |
| MH | Inorganic silt of high plasticity |
| ML | Inorganic silt of low plasticity |

This is not the full USCS decision process. A complete classification also considers soil composition, organic content where relevant, and particle-size distribution. Coarse-grained groups such as GW, GP, SW, and SP require gradation data and, where applicable, fines characteristics. The current three-input description does not provide those data.

![USCS Simulink model](Report/USCS%20MODEL.png)

## AASHTO model

AASHTO M 145 classifies soils and soil-aggregate mixtures for highway subgrade applications. The original project lists the following family of groups:

| Group | Broad description |
|---|---|
| A-1 | Gravel and sand mixtures with limited fines |
| A-2 | Gravel and sand with silty or clayey fines |
| A-3 | Fine sand |
| A-4 and A-5 | Silty soils |
| A-6 and A-7 | Clayey soils |

The exact group assignment depends on the required particle-size fractions and Atterberg limits. A complete AASHTO classification uses more sieve information than the percentage passing No. 200 alone; Group Index may also be required for subgrade evaluation. Therefore, any AASHTO symbol produced by this model should be treated as a limited demonstration until the full input set and calculation logic have been verified.

![AASHTO Simulink model](Report/AASHTO%20MODEL.png)

## Worked plasticity example

The following values are used to illustrate the plasticity calculations:

~~~text
Percentage passing No. 200 sieve = 60%
Liquid Limit (LL)                 = 55
Plastic Limit (PL)                = 28
Plasticity Index (PI)             = 27
~~~

The plasticity index is:

~~~text
PI = LL − PL = 55 − 28 = 27
~~~

The original project reports a CH output for its USCS model and an A-7-6 output for its AASHTO model for this example. Treat these as the model's reported outputs, not an independently verified full-standard classification. A laboratory report should include the complete required gradation and plasticity data and the applicable group-index calculation.

## Repository layout

~~~text
Simulink-Soil-Classification/
├── USCS_Model/
│   └── USCS_Soil_Model.slx
├── AASHTO_Model/
│   └── AASHTO_Soil_Model.slx
├── Report/
│   ├── USCS MODEL.png
│   └── AASHTO MODEL.png
├── LICENSE
└── README.md
~~~

## Development priorities

- [ ] Add sieve-analysis inputs required for coarse-grained USCS groups.
- [ ] Implement and test the full USCS decision tree, including gradation and fines criteria.
- [ ] Add the additional AASHTO sieve fractions required by M 145.
- [ ] Implement Group Index calculation and clearly distinguish group classification from subgrade evaluation.
- [ ] Add input validation for impossible values, including PL greater than LL.
- [ ] Add reference test cases with independently checked expected classifications.
- [ ] Document the exact standard editions, clauses, equations, and assumptions used by each block.
- [ ] Compare Simulink outputs against hand calculations and verified laboratory classifications.

## References

Use the editions and amendments specified by the relevant project or authority. Consult the original standards for authoritative classification rules:

- ASTM D2487 — Standard Practice for Classification of Soils for Engineering Purposes (Unified Soil Classification System).
- AASHTO M 145 — Classification of Soils and Soil-Aggregate Mixtures for Highway Construction Purposes.
- [ASTM International](https://www.astm.org/)
- [AASHTO](https://www.transportation.org/)

## Author

Ahmad Akram — [GitHub](https://github.com/Ahmad-Akram7)

---

**Portfolio status:** Academic Simulink demonstration. It illustrates selected classification concepts and needs broader inputs, verification cases, and technical review before it can be described as a standards-compliant classification tool.
