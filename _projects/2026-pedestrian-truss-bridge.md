---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Preliminary design and weight comparison for a 12 m pedestrian bridge in Ithaca
technologies:
  - ENGRD 2020
  - Statics
  - Structural analysis
featured: true
image: /assets/images/engrd2020-pratt-truss.svg
imagealt: Dimensioned elevation of a six-panel Pratt truss with pin and roller supports
---

## Executive summary

The bridge concept uses two identical steel Pratt trusses spaced 2.0 m apart. The lightest of the four configurations evaluated uses a 2.0 m truss height and three circular hollow section sizes. The two longitudinal trusses have a combined member mass of 343.3 kg. Under the 30 kN pedestrian load plus their own weight, the idealized planar model gives a maximum downward joint displacement of 2.68 mm and a minimum member safety factor of 8.82. The assignment limits are 25 mm and 2.0, respectively.

## Geometry and load path

Each elevation spans 12 m between B0 and B6, with six 2.0 m panels. B0 is pinned and B6 is supported by a roller. B0–B6 are the deck-level joints. T1–T5 sit directly above B1–B5. Identical longitudinal trusses run along each side of the deck. Transverse floor beams are assumed to deliver pedestrian loading to the B joints, with equal sharing between the trusses. Under downward loads the Pratt arrangement puts the long interior diagonals primarily in tension.

## Free-body diagram and reactions

The line load on each truss is 15 kN / 12 m = 1.25 kN/m. Using tributary lengths gives 2.50 kN at each interior bottom joint and 1.25 kN at each end. Each member contributes half its weight to each end joint, including the top joints. The resulting downward forces for one truss are shown below. The diagram labels the pedestrian component, and the table gives the combined loads used in equilibrium.

| Joint | B0 | B1 | B2 | B3 | B4 | B5 | B6 | T1 | T2 | T3 | T4 | T5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Total down (kN) | 1.360 | 2.591 | 2.634 | 2.677 | 2.634 | 2.591 | 1.360 | 0.197 | 0.162 | 0.119 | 0.162 | 0.197 |

Horizontal equilibrium gives zero horizontal pin reaction. Taking moments about B0 gives the vertical roller reaction. The symmetrical load and geometry give equal upward reactions of 8.342 kN at B0 and B6.

## Member forces and section checks

The 12 joints give 24 force-balance equations for the 21 axial member forces and three reaction components. For each member connecting joints i and j, its column in the equilibrium matrix contains the unit vector from i to j in the two rows for i and its negative in the two rows for j. The reaction columns act in the B0 horizontal, B0 vertical and B6 vertical directions. Solving with the downward load magnitudes on the vertical right-hand side gives the forces below. The matrix is full rank for this geometry, which confirms in-plane stability under the idealized supports.

The preliminary material model assumes steel with Young’s modulus 200 GPa, yield stress 250 MPa and density 7,850 kg/m³. Circular hollow sections provide the same second moment of area about either centroidal bending axis. Dimensions below are outside diameter × wall thickness. With inside diameter d = D − 2t, the area is π(D² − d²)/4 and the second moment of area is π(D⁴ − d⁴)/64.

Signed axial stress is N/A. The yield safety factor is 250 MPa divided by the stress magnitude. Compression members also use an ideal pinned-end Euler screening check with effective length equal to member length. The smaller of the yield ratio and Euler load divided by compression demand is reported. The Euler check assumes lateral restraint at the compression-member end joints. [Euler buckling method](https://eng.libretexts.org/Under_Construction/Aerospace_Structures_%28Johnson%29/11%3A_Buckling_of_columns_and_plates)

| Member | Length (m) | Section (mm) | Axial force (kN) | Stress (MPa) | Safety factor | B3 unit-load coefficient |
|---|---:|---|---:|---:|---:|---:|
| B0–B1 | 2.000 | 42.4 × 3.2 | 6.982 | 17.72 | 14.11 | 0.5000 |
| B1–B2 | 2.000 | 42.4 × 3.2 | 6.982 | 17.72 | 14.11 | 0.5000 |
| B2–B3 | 2.000 | 42.4 × 3.2 | 11.175 | 28.36 | 8.82 | 1.0000 |
| B3–B4 | 2.000 | 42.4 × 3.2 | 11.175 | 28.36 | 8.82 | 1.0000 |
| B4–B5 | 2.000 | 42.4 × 3.2 | 6.982 | 17.72 | 14.11 | 0.5000 |
| B5–B6 | 2.000 | 42.4 × 3.2 | 6.982 | 17.72 | 14.11 | 0.5000 |
| T1–T2 | 2.000 | 60.3 × 3.2 | -11.175 | -19.47 | 10.36 | -1.0000 |
| T2–T3 | 2.000 | 60.3 × 3.2 | -12.573 | -21.90 | 9.21 | -1.5000 |
| T3–T4 | 2.000 | 60.3 × 3.2 | -12.573 | -21.90 | 9.21 | -1.5000 |
| T4–T5 | 2.000 | 60.3 × 3.2 | -11.175 | -19.47 | 10.36 | -1.0000 |
| B1–T1 | 2.000 | 42.4 × 3.2 | 2.591 | 6.57 | 38.02 | 0.0000 |
| B2–T2 | 2.000 | 42.4 × 3.2 | -1.559 | -3.96 | 24.11 | -0.5000 |
| B3–T3 | 2.000 | 42.4 × 3.2 | -0.119 | -0.30 | 316.63 | 0.0000 |
| B4–T4 | 2.000 | 42.4 × 3.2 | -1.559 | -3.96 | 24.11 | -0.5000 |
| B5–T5 | 2.000 | 42.4 × 3.2 | 2.591 | 6.57 | 38.02 | 0.0000 |
| B0–T1 | 2.828 | 76.1 × 3.2 | -9.874 | -13.47 | 12.19 | -0.7071 |
| T5–B6 | 2.828 | 76.1 × 3.2 | -9.874 | -13.47 | 12.19 | -0.7071 |
| T1–B2 | 2.828 | 42.4 × 3.2 | 5.930 | 15.05 | 16.61 | 0.7071 |
| T2–B3 | 2.828 | 42.4 × 3.2 | 1.977 | 5.02 | 49.84 | 0.7071 |
| B3–T4 | 2.828 | 42.4 × 3.2 | 1.977 | 5.02 | 49.84 | 0.7071 |
| B4–T5 | 2.828 | 42.4 × 3.2 | 5.930 | 15.05 | 16.61 | 0.7071 |

Positive force indicates tension. Negative force indicates compression. For example, B2–B3 carries 11.175 kN in tension. Its 394.1 mm² area gives 28.36 MPa axial stress and a yield safety factor of 250 / 28.36 = 8.82, the lowest in the trial (tied with B3–B4).

## OneNote analysis drawings

### Whole-truss free-body diagram

Sketch one longitudinal truss and label the pin at B0, the roller at B6, and the 12 m span. Show the downward pedestrian loads and member self-weight at the joints. Use vertical force balance and moments about B0 to check the two upward reactions. Use the combined loads from the table above, or label pedestrian load and self-weight separately.

{% assign reaction_pdf = '/assets/drawings/bridge-free-body-diagram.pdf' %}
{% assign reaction_file = site.static_files | where: 'path', reaction_pdf | first %}
{% if reaction_file %}
[Open the whole-truss free-body diagram (PDF)]({{ reaction_pdf | relative_url }})
{% else %}
*Drawing pending.*
{% endif %}

### Method of joints at B3

Isolate the bottom midspan joint B3. Show its downward joint load and the five member forces acting along B2–B3, B3–B4, T2–B3, B3–T4, and B3–T3. Write the horizontal and vertical equilibrium equations and use the signed forces from the table to check them. Label each member in tension or compression and show how symmetry cancels the horizontal components in pairs.

{% assign joint_pdf = '/assets/drawings/bridge-joint-b3-analysis.pdf' %}
{% assign joint_file = site.static_files | where: 'path', joint_pdf | first %}
{% if joint_file %}
[Open the B3 method-of-joints drawing (PDF)]({{ joint_pdf | relative_url }})
{% else %}
*Drawing pending.*
{% endif %}

## Vertical deflection

A downward unit load is applied separately at each unconstrained joint. Its induced member-force coefficients n are obtained from the same equilibrium matrix. The vertical displacement is the sum of N × n × L / (E × A), using N in newtons and dimensions in metres. The bottom midspan joint B3 moves downward 2.68 mm. The largest joint displacement occurs at the top midspan joint T3 and is 2.68 mm. [Virtual work method](https://eng.libretexts.org/Bookshelves/Mechanical_Engineering/Introduction_to_Aerospace_Structures_and_Materials_%28Alderliesten%29/03%3A_Analysis_of_Statically_Indeterminate_Structures/08%3A_Deflections_of_Structures-_Work-Energy_Methods/8.01%3A_Virtual_Work_Method)

## Mass and design iterations

For each trial, member mass is density × area × length. The reported mass sums the members in both trusses. Member self-weight and the force and deflection checks were recalculated for every trial.

| Height (m) | End posts (mm) | Top chord (mm) | Remaining members (mm) | Two-truss mass (kg) | Min. safety factor | Max. deflection (mm) |
|---:|---|---|---|---:|---:|---:|
| 2.5 | 76.1 × 3.2 | 76.1 × 3.2 | 76.1 × 3.2 | 595.0 | 9.70 | 1.44 |
| 2.5 | 76.1 × 3.2 | 60.3 × 3.2 | 42.4 × 3.2 | 376.6 | 10.40 | 1.95 |
| 2.0 | 76.1 × 3.2 | 60.3 × 3.2 | 42.4 × 3.2 | 343.3 | 8.82 | 2.68 |
| 3.0 | 76.1 × 3.2 | 60.3 × 3.2 | 42.4 × 3.2 | 411.4 | 8.65 | 1.59 |

Grouping members by demand and lowering the truss to 2.0 m reduced the longitudinal member mass by 42.3% relative to the uniform-section baseline. The minimum safety factor in the lightest trial leaves room to evaluate smaller sizes, especially in the tension members.

## Design development

The elevation and section table define the current candidate. The next iteration should compare smaller catalog sections and alternate truss geometries. Verify the material grade and size availability, then develop a dimensioned plan or end view showing the 2.0 m width and the bracing that provides lateral restraint. Account separately for the deck, floor beams, lateral bracing and connections. Their mass and any loads they transfer to the trusses are outside the current longitudinal member model. Complete the connection, local and out-of-plane stability checks before making a final design recommendation.
