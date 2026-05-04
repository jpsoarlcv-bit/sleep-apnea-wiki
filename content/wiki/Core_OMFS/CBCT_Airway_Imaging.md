# CBCT Airway Imaging

**Tags:** #CBCT #Imaging #Airway #OSA #OMFS #SurgicalPlanning #3D #VSP
**MOC:** [[Sleep_Disorders]]
**Related:** [[Obstructive_Sleep_Apnea]] | [[Cephalometric_Analysis_OSA]] | [[Maxillomandibular_Advancement]] | [[DISE_Drug_Induced_Sleep_Endoscopy]] | [[Upper_Airway_Anatomy]] | [[Polysomnography]] | [[Craniofacial_Morphology_OSA]] | [[Genioglossus_Advancement]] | [[Palatal_Surgery_OSA]] | [[Perioperative_Management_OSA]] | [[Nasal_Surgery_OSA]] | [[Pediatric_OSA]]

---

> **High-Yield OMFS Summary**
>
> | Question | Answer |
> |----------|--------|
> | When is CBCT mandatory? | Pre-MMA (VSP requires DICOM data); TMJ assessment; osteotomy root-mapping; SARME/MARPE planning |
> | Most important single CBCT metric? | **Min-CSA (minimum cross-sectional area)** — OSA threshold <52 mm²; location + shape guide surgical target |
> | What does CBCT add over lateral ceph? | 3D airway volume, lateral wall thickness, Min-CSA level and shape, bilateral TMJ, tooth root mapping — none visible on 2D |
> | Min-CSA post-MMA typical range? | **150–340 mm²** (from pre-op <52 mm²) — verified against post-op PSG at 3–6 months |
> | Correct FOV for airway analysis? | **Large craniofacial FOV (23×17 cm or 20×19 cm)** — captures cranial base to hyoid; medium/small FOVs are inadequate |
> | CBCT vs DISE — roles? | CBCT = **structural narrowing** (awake, upright, static); DISE = **dynamic collapse** (sedated, supine) — both needed |
> | Can CBCT replace lateral ceph? | Yes — synthetic ceph generated from CBCT data; eliminates duplicate radiation exposure |
> | When does CBCT NOT predict PSG outcome? | Non-anatomical OSA (loop gain, arousal threshold phenotypes); obesity-driven concentric collapse; confirm with post-op **PSG** regardless |

---

## 1. Introduction and Role of CBCT in OSA Management

Cone beam computed tomography (CBCT) is the imaging backbone of modern OMFS surgical planning for OSA. While the lateral cephalogram (see [[Cephalometric_Analysis_OSA]]) provides an efficient sagittal overview of skeletal architecture, it is fundamentally two-dimensional — a projection of a three-dimensional tube onto a flat film. It cannot measure the airway transversely, cannot quantify volumetric collapse risk, and cannot locate the precise axial level of maximum narrowing. CBCT closes all three of these gaps simultaneously.

For the OMFS surgeon, CBCT is not a supplementary imaging adjunct — it is the **planning substrate** on which every MMA movement is designed and verified before the patient reaches the operating theatre. The DICOM dataset from a single large-FOV CBCT acquisition provides the raw material for:

- Semi-automated 3D airway segmentation and volumetric quantification
- Minimum cross-sectional area (Min-CSA) identification — the single most clinically validated CBCT metric for OSA
- Virtual surgical planning (VSP): osteotomy simulation, movement vectors, airway prediction, and splint fabrication
- Complete TMJ morphology assessment (bilateral, independent, without superimposition)
- Tooth root and inferior alveolar nerve (IAN) canal mapping for osteotomy safety
- Synthetic lateral cephalogram generation — eliminating the need for a separate ceph exposure

### 1.1 Clinical Indications for CBCT in the OSA Context

| Indication | Rationale | Status |
|-----------|-----------|--------|
| Pre-MMA surgical planning | VSP requires DICOM; osteotomy design; intermediate and final splints | **Mandatory** |
| TMJ assessment before MMA | Condylar morphology; erosion; resorption; articular surface integrity | **Mandatory** |
| Tooth root / IAN mapping | Root proximity to Le Fort I; IAN for BSSO; incisor apices for GA osteotomy | **Mandatory** |
| Post-MMA outcome assessment | Volumetric change; Min-CSA improvement; soft tissue repositioning | Standard of care |
| SARME / MARPE planning | Palatal suture patency; mid-palatal density; TAD placement sites | **Mandatory** |
| Airway analysis when ceph is discordant | Clinical or PSG severity unexplained by 2D measurements | Strongly recommended |
| Pediatric OSA with craniofacial contribution | Adenoid shadow; arch width; TMJ; airway assessment when full workup indicated | Selective — radiation justification required |
| Nasal surgery planning | Septal deviation 3D; nasal floor width; nasal valve assessment | Selective — may combine with MMA dataset |

---

## 2. Advantages Over 2D Cephalometry and Limitations

### 2.1 What 2D Lateral Cephalometry Cannot Show

The limitations of lateral cephalometry for airway analysis are not technical failings of the equipment. They are **fundamental physical constraints of projecting a three-dimensional collapsible tube onto a single sagittal plane** — constraints no improvement in X-ray technology can overcome:

```
2D LATERAL CEPH — STRUCTURAL BLIND SPOTS FOR AIRWAY ANALYSIS

  Lateral pharyngeal wall thickness   → INVISIBLE
    (dominant collapse direction in obesity-driven OSA; parapharyngeal fat
     closes the airway medially; this movement has no AP component visible
     on a sagittal film)

  Transverse airway dimension         → INVISIBLE
    (the width of the airway at any axial level is completely absent from
     a lateral projection — you cannot know if the airway is 5 mm wide
     or 25 mm wide from a lateral ceph alone)

  Airway volume                       → CANNOT CALCULATE
    (a single sagittal measurement is a chord across a tube, not its
     cross-section; tube volume requires integrating all axial slices)

  Level of minimum cross-section      → APPROXIMATED ONLY
    (PAS on lateral ceph is measured at an arbitrarily chosen level near
     the tongue base; the actual narrowest axial level could be 10 mm
     superior or inferior)

  Parapharyngeal fat pad volume       → INVISIBLE
    (the dominant soft tissue driver of concentric velum collapse)

  Bilateral TMJ morphology            → SUPERIMPOSED / DISTORTED
    (condylar erosion and resorption are invisible on a midline film where
     both condyles are superimposed)
```

### 2.2 CBCT Advantages — Feature-by-Feature

| Feature | 2D Lateral Ceph | CBCT |
|---------|----------------|------|
| AP airway dimensions (PAS, MPAS, IPAS) | ✅ Direct; reproducible | ✅ More precise; segmented per compartment |
| Lateral (transverse) airway dimension | ❌ Invisible | ✅ Direct axial measurement |
| Total airway volume | ❌ Not calculable | ✅ Semi-automated segmentation |
| Minimum cross-sectional area (Min-CSA) | ❌ Not identifiable | ✅ Auto-detected across all axial slices |
| Min-CSA location (retropalatal vs retroglossal) | ❌ Approximated | ✅ Precise axial level |
| Airway shape (elliptic vs round) | ❌ Not assessable | ✅ Aspect ratio calculated |
| Lateral wall thickness | ❌ Invisible | ✅ Direct soft tissue measurement |
| Parapharyngeal fat estimation | ❌ Not visible | ✅ Hounsfield unit density analysis |
| TMJ morphology (bilateral) | ⚠️ Superimposed, distorted | ✅ Independent bilateral assessment |
| Tooth roots + IAN canal (3D) | ⚠️ 2D approximation | ✅ Full 3D course mapping |
| Nasal septum and turbinates | ⚠️ 2D only | ✅ 3D anatomy for nasal surgery planning |
| Virtual surgical planning (VSP) | ❌ Not compatible | ✅ Native DICOM input |
| Post-surgical prediction | Manual acetate tracing | ✅ Digital 3D simulation with airway model |
| Synthetic ceph generation | N/A | ✅ Replaces separate ceph exposure |

### 2.3 CBCT Limitations — What It Cannot Do

Recognising what CBCT does **not** provide prevents misuse and over-reliance:

| Limitation | Clinical Consequence | Mitigation |
|-----------|---------------------|-----------|
| **Static, upright image** | Represents awake, upright anatomy — not the supine, sleeping state; airway is 2–4 mm wider upright vs supine | Cannot replace DISE; always interpret alongside dynamic assessment |
| **No dynamic collapse information** | A narrow Min-CSA does not tell you *which direction* the airway collapses or at what level the first apnoeic event originates | DISE provides collapse direction, degree, and pattern — essential for procedure selection |
| **Tongue position variability** | Tongue resting position varies between acquisitions; retroglossal volume can vary ≥20% between same-day repeat scans depending on tongue position | Standardise tongue position in protocol; cross-reference axial slices when values seem anomalous |
| **No functional OSA phenotyping** | Cannot measure Pcrit, loop gain, arousal threshold, or muscle responsiveness | CBCT addresses anatomy only; non-anatomical OSA contributors require [[Polysomnography]] analysis and specialist phenotyping |
| **Limited soft tissue contrast** | CBCT inferior to MRI for precise delineation of fat, muscle, and mucosal layers | MRI preferred for parapharyngeal fat quantification or suspected soft tissue mass |
| **Metallic artefact** | Beam hardening from crowns, bridges, or implants may corrupt airway segmentation at adjacent levels | Document restorations; use artefact-reduction reconstruction; manual segmentation correction needed |
| **Software segmentation variability** | Different platforms produce different volume outputs from identical DICOM data | Use the same software platform for pre- and post-operative comparisons |
| **Cannot confirm surgical outcome** | An excellent CBCT post-MMA does not confirm OSA resolution — some patients with dramatically improved airway anatomy retain elevated AHI from non-anatomical factors | Mandatory post-op [[Polysomnography\|PSG]] at 3–6 months for every surgically treated OSA patient |

> **OMFS Pearl — The CBCT–PSG Disconnect:**
> One of the most important conceptual pitfalls in OMFS is assuming that a large post-MMA airway volume on CBCT confirms successful OSA treatment. It confirms that the skeletal movement was achieved and the airway anatomy expanded. A patient with pre-op Min-CSA 18 mm² and post-op Min-CSA 240 mm² but persistent AHI 22 has a residual non-anatomical OSA component — elevated loop gain or low arousal threshold — that requires medical co-management. CBCT success and PSG success must be assessed independently.

---

## 3. Standardized CBCT Protocol for Airway Evaluation

Protocol standardisation is not administrative formality — inconsistent positioning, FOV, or reconstruction settings produce non-comparable data across serial scans and between patients. The following protocol applies whenever CBCT is acquired with airway analysis as a clinical objective.

### 3.1 Patient Positioning

```
CBCT POSITIONING PROTOCOL — AIRWAY ANALYSIS
────────────────────────────────────────────

Body:
  ├── Seated upright OR standing (machine-dependent)
  └── Upright critical — supine CBCT (experimental research settings)
      produces 2–4 mm additional pharyngeal wall displacement;
      artificially narrows airway relative to upright clinical standard

Head position — Natural Head Position (NHP):
  ├── Patient looks at a distant reference point straight ahead
  ├── NOT placed in cephalostat-enforced FH orientation or neck extension
  ├── NHP is more reproducible than FH orientation AND more clinically
  │   meaningful — mirrors how the patient stands and walks
  └── Document if unusual habitual posture observed (torticollis, etc.)

Teeth:
  ├── Centric occlusion (CO) or maximum intercuspation (MIP)
  ├── NOT in construction bite, protrusive jaw position, or open bite
  └── Record deviation from CO if present — affects mandibular position
      and therefore retroglossal airway measurement

Lips:
  ├── Lightly closed, at rest
  └── Forced mentalis activation (strained lip closure) elevates
      hyoid and alters soft palate tension — avoid

Tongue:
  ├── Resting on floor of mouth; NOT protruded or elevated
  ├── Patient instructed NOT to swallow during the 15–40 second scan
  └── Swallowing during acquisition is the most common single cause
      of retroglossal segmentation artefact — instruct clearly
```

### 3.2 Field of View — Selection and Justification

| FOV Class | Typical Dimensions | Primary Use | Covers Airway? | Airway Completeness |
|----------|-------------------|------------|---------------|---------------------|
| **Large — Full craniofacial** | 23×17 cm · 20×19 cm | MMA planning; full airway + bilateral TMJ + full dentition | ✅ Yes | Cranial base → hyoid/C3–C4 ✅ |
| **Medium-large** | 17×13 cm · 16×13 cm | Airway + partial TMJ + dentition | ⚠️ Conditional | May clip hyoid inferiorly — verify coverage |
| **Medium — Jaw only** | 13×9 cm · 12×9 cm | Dentoalveolar; wisdom teeth | ❌ No | Retropalatal only; retroglossal and hyoid absent |
| **Small — Region-specific** | 8×8 cm · 6×6 cm | Single tooth; isolated TMJ | ❌ No | Not suitable for airway |

> **Protocol Rule — Large FOV or Repeat:** Any CBCT acquired with a medium or small FOV that subsequently requires airway analysis must be repeated at the appropriate FOV. The repeat doubles the patient's radiation exposure. Order large FOV from the outset whenever MMA is in the treatment pathway.

### 3.3 Acquisition Parameters

| Parameter | Target Setting | Clinical Rationale |
|----------|---------------|-------------------|
| Voxel size | **0.3–0.4 mm** | 0.3 mm: optimal spatial resolution for Min-CSA accuracy; 0.4 mm: acceptable compromise for larger patients reducing file size |
| Tube current (mA) | 3–8 mA (machine-specific) | Modern machines auto-optimise; lower mA acceptable for airway analysis where soft tissue contrast dominates over bone detail |
| Tube voltage (kVp) | 80–100 kVp standard; up to 120 kVp for BMI >35 | Higher kVp needed to penetrate larger neck/parapharyngeal tissue volume |
| Scan time | 15–40 seconds | Longer acquisition = higher dose + greater motion risk; patient instruction before scan reduces swallow artefact |
| Reconstruction slice thickness | 0.3–0.5 mm | Match voxel size; thinner slices improve min-CSA accuracy at the expense of file size |
| File format | **DICOM (mandatory)** | Proprietary formats (JPEG exports, TIFF stacks) cannot be imported into VSP platforms — always export full DICOM |

### 3.4 Airway Segmentation Workflow

```
CBCT AIRWAY SEGMENTATION — STEP-BY-STEP PIPELINE
──────────────────────────────────────────────────

STEP 1 — Software import
  Load DICOM into segmentation platform:
  Dolphin 3D / ProPlan CMF / Materialise Mimics /
  OnDemand 3D / ITK-SNAP (open source)

STEP 2 — Define airway boundaries
  ├── Superior limit:   Posterior choanae / floor of nasal cavity
  ├── Inferior limit:   Tip of epiglottis / level of C3–C4 vertebra
  └── Lateral limits:   Mucosal surface of pharyngeal walls
      (do NOT include nasal cavity in pharyngeal volume unless
       specifically quantifying nasal airway separately)

STEP 3 — Apply segmentation threshold
  Air = approximately HU −1024 to −300
  ├── Semi-automated in modern platforms
  └── Manual correction required at:
      • Tongue base (soft tissue contact interrupts air continuity)
      • Epiglottis tip (frequently requires manual delineation)
      • Any level with dental metallic artefact

STEP 4 — Generate 3D airway model
  ├── Surface rendering (STL format) for visual inspection and
  │   communication with patient / orthodontist / anaesthetist
  └── Volumetric report (mm³) — total, retropalatal, retroglossal

STEP 5 — Identify Min-CSA
  ├── Software scans all axial slices → identifies smallest cross-section
  ├── Records:  area (mm²), axial level, width, height, aspect ratio
  └── Flag if Min-CSA location is unexpected (e.g., nasal rather
      than pharyngeal) — may indicate segmentation boundary error

STEP 6 — Segment compartments
  ├── Retropalatal: posterior choanae → inferior margin of soft palate
  ├── Retroglossal: inferior soft palate → epiglottis tip
  └── Compare volumes → identify dominant narrowing compartment

STEP 7 — Export to surgical planning report and VSP software
```

---

## 4. Key Measurements and Analysis

### 4.1 Minimum Cross-Sectional Area (Min-CSA)

Min-CSA is the single most clinically validated CBCT metric for OSA. It represents the smallest axial cross-section anywhere in the pharyngeal airway — the point at which resistance is highest and dynamic collapse most likely to initiate.

#### Reference Values and Clinical Thresholds

| Population | Min-CSA Value | Interpretation |
|-----------|--------------|----------------|
| Non-OSA adults | >100 mm² (mean ~130 mm²) | Normal structural airway |
| OSA patients (pre-treatment) | 15–52 mm² (mean ~29 mm²) | Structurally compromised; correlates with AHI severity |
| **OSA diagnostic threshold** | **<52 mm²** | Sensitivity 91%, specificity 71% (Schendel et al.) |
| Post-MMA — surgical success | **>100 mm²** | Correlates with AHI normalisation on PSG |
| Post-MMA — typical range | **150–340 mm²** | Expected outcome with ≥10 mm bilateral advancement |

#### Clinical Basis of the 52 mm² Threshold

| Study | Finding |
|-------|---------|
| Ogawa et al. (landmark CBCT-OSA correlation) | OSA group mean Min-CSA: **29 mm²** vs non-OSA: **103 mm²**; p<0.001 |
| Kim et al. (MMA outcomes series) | Pre-MMA mean Min-CSA: **26 mm²**; post-MMA mean: **228 mm²** |
| Schendel et al. (CBCT diagnostic accuracy) | Min-CSA <52 mm²: sensitivity 91%, specificity 71% for OSA |
| Abramson et al. (3D CT post-MMA) | Patients with Min-CSA >100 mm² post-MMA had significantly higher PSG AHI normalisation rates |

#### Text Description of Min-CSA Findings

A Min-CSA of 18 mm² — a typical severe OSA pre-operative finding — appears on axial CBCT as a tiny sliver of air, often shaped like a flattened oval or a crescent. The pharyngeal walls are visibly touching or nearly touching. At this area, even minor increases in soft tissue pressure (postural change, REM sleep, sedation) will completely close the lumen. Contrast this with a post-MMA Min-CSA of 220 mm² — a rounded or oval space roughly 15 × 15 mm — that represents a structurally robust airway incapable of complete collapse under normal sleep-related neuromuscular relaxation.

### 4.2 Airway Volume

Total airway volume is a useful secondary metric and a sensitive measure of overall surgical gain, though it has lower specificity for OSA diagnosis than Min-CSA alone.

#### Reference Values

| Compartment | Non-OSA Normal | OSA Pre-Treatment | Interpretation |
|------------|---------------|-------------------|----------------|
| Total pharyngeal volume | >15,000 mm³ | 4,000–8,000 mm³ | Highly variable; less specific than Min-CSA |
| Retropalatal volume (RPV) | ~5,000–8,000 mm³ | 1,500–3,000 mm³ | Reduced = retropalatal (velum) dominant |
| Retroglossal volume (RGV) | ~5,000–8,000 mm³ | 1,500–3,000 mm³ | Reduced = retroglossal (tongue base) dominant |
| RPV:RGV ratio | ~1:1 | Asymmetric | Identifies which compartment is surgical priority |

#### Segmental Volume Ratio — Targeting the Operation

| RPV vs RGV | Structural Interpretation | Primary Surgical Target |
|-----------|--------------------------|------------------------|
| RPV << RGV | Retropalatal dominant narrowing | Le Fort I advancement; UPPP/ESP for AP velum |
| RGV << RPV | Retroglossal dominant narrowing | BSSO; genioglossus advancement (GA); MMA |
| Both reduced equally | Multilevel narrowing | Full MMA addressing both compartments simultaneously |
| Both near-normal; Min-CSA reduced | Focal single-level narrowing | Identify axial level precisely; DISE to confirm dynamic pattern |

### 4.3 Airway Length, Shape, and Site-Specific Narrowing

#### Airway Length

Total pharyngeal length (posterior choanae to epiglottis tip) is typically 80–90 mm in non-OSA adults. Increased pharyngeal length — seen in hyperdivergent facial patterns with inferior hyoid displacement (see [[Craniofacial_Morphology_OSA]]) — increases overall pharyngeal compliance, as a longer collapsible tube buckles more readily under the same external pressure. Post-MMA, hyoid elevation reduces pharyngeal length by 3–6 mm, contributing to improved mechanical stability.

#### Airway Shape — The Elliptic vs Round Distinction

Shape at the Min-CSA axial level is one of the most surgically informative CBCT findings:

```
AIRWAY SHAPE AT Min-CSA LEVEL

ELLIPTIC — narrow horizontally, taller vertically:
  ┌───────┐     Aspect ratio (width ÷ height) < 0.5
  │       │     Lateral pharyngeal walls closing medially
  │  AIR  │     → Driven by parapharyngeal fat pads (obesity)
  │       │     → OBESITY-DOMINANT pattern
  └───────┘     → MMA will help but weight loss is also essential
                 → DISE: expect concentric or lateral velum collapse
                 → Surgical outcome more variable than round pattern

ROUND / SQUARE — approximately equal dimensions:
  ┌──────────┐   Aspect ratio (width ÷ height) > 0.7
  │          │   AP narrowing dominant
  │   AIR    │   → Driven by skeletal retrognathia
  │          │   → CRANIOFACIAL-DOMINANT pattern
  └──────────┘   → Excellent MMA response predicted
                  → DISE: expect AP velum or AP tongue base collapse
                  → Most amenable to surgical correction
```

#### Site-Specific Narrowing — Axial Level Descriptions

| Min-CSA Axial Location | Anatomical Level | Structural Meaning | DISE Prediction |
|-----------------------|-----------------|-------------------|--------------------|
| At C1 vertebra / nasopharyngeal level | Retropalatal (velopharynx) | Palatal, tonsillar, or lateral wall narrowing | Velum collapse (V1–V2); tonsil-related |
| At C2 vertebra / oropharyngeal level | Retroglossal upper | Tongue base and/or lateral wall | Tongue base AP collapse (T1–T2) |
| At C3 vertebra / hypopharyngeal level | Retroglossal lower | Tongue base + epiglottic contribution | Tongue base + epiglottic (T2, E1–E2) |
| Multiple levels narrowed equally | Diffuse multilevel | Severe structural OSA; all walls contributing | Multilevel VOTE pattern; MMA mandatory |

### 4.4 Correlation with Cephalometric Landmarks

CBCT and lateral cephalometry measure complementary aspects of the same anatomy. A synthetic lateral cephalogram generated from the CBCT DICOM dataset gives access to all standard ceph measurements from the same imaging session — eliminating the need for a separate radiograph and enabling direct landmark-to-airway-volume correlation.

#### Key CBCT–Ceph Landmark Correlations

| Ceph Measurement | CBCT Correlate | Combined Interpretation |
|----------------|---------------|------------------------|
| **PAS** (posterior airway space at tongue base level) | Retroglossal AP dimension at same axial level; correlates with RGV | PAS <11 mm + RGV <2,000 mm³ = convergent evidence of severe retroglossal narrowing; strongest MMA indication |
| **MPAS** (retropalatal AP space) | Retropalatal AP dimension; correlates with RPV | MPAS <5 mm + RPV <1,500 mm³ = severe retropalatal narrowing; Le Fort I mandatory |
| **MP-H** (mandibular plane to hyoid distance) | Hyoid vertical position on CBCT; correlates with pharyngeal length | MP-H >15.4 mm + increased CBCT airway length = hyperdivergent pattern; CCW-MMA needed |
| **SNA / SNB** (jaw sagittal positions) | Position of maxilla and mandible relative to cranial base | Low SNB + reduced RGV = skeletal tongue base crowding confirmed in 3D |
| **PNS-P** (soft palate length) | Soft palate volume and length on CBCT sagittal reconstruction | Long palate + reduced RPV = retropalatal obstruction confirmed; Le Fort I + palatal surgery |
| **SN-MP** (mandibular plane angle) | Mandibular plane angle on synthetic ceph; correlates with hyoid depth | High SN-MP + long CBCT pharyngeal length + inferior hyoid = hyperdivergent airway profile |
| **Condylion position** | Condylar head 3D position; condylar volume bilateral | Condylar asymmetry >10% = condylar resorption concern; check ceph for mandibular cant |

#### The Discordant CBCT–Ceph Case

A critically important clinical scenario is the patient whose **lateral ceph appears borderline but whose CBCT reveals severe airway narrowing** — or vice versa. This occurs because:

- The ceph measures the sagittal airway at an arbitrary level; the actual Min-CSA may be 10 mm superior (at the velum) where parapharyngeal fat closes the airway laterally — invisible on ceph
- A patient with an obese neck and normal SNB/PAS may have a dramatically reduced Min-CSA on CBCT driven by thick lateral walls — confirming surgical indication despite "normal" ceph

> **Text Description — The Borderline Ceph / Severe CBCT Pattern:**
> Imagine a patient: SNB 79°, ANB 3° (borderline normal), PAS 10.5 mm (just above the 11 mm threshold). The lateral ceph does not strongly flag surgical candidacy. On CBCT, the Min-CSA is 21 mm²; the airway is elliptic (lateral collapse); lateral wall thickness at Min-CSA is 18 mm; retropalatal volume is 1,100 mm³. This patient has structurally severe OSA driven by parapharyngeal fat, confirmed on subsequent DISE as concentric velum collapse. MMA is indicated. The ceph underestimated severity because it is blind to the lateral dimension. CBCT changed the management.

See [[Cephalometric_Analysis_OSA]] for complete landmark reference values.

---

## 5. Interpretation for Surgical Planning

### 5.1 Reading the CBCT for MMA Candidacy

When reviewing a CBCT for an OSA surgical candidate, a systematic approach ensures no finding is missed:

```
CBCT SURGICAL REVIEW — SYSTEMATIC CHECKLIST
─────────────────────────────────────────────
□ 1. Min-CSA value and location
       → <52 mm²? (Threshold for structural OSA)
       → Retropalatal or retroglossal?
       → Shape: elliptic (<0.5) or round (>0.7)?

□ 2. Segmental volume ratio
       → RPV vs RGV — which is the dominant narrowing?
       → Both reduced? → full MMA both jaws equally

□ 3. Lateral wall thickness at Min-CSA
       → >15 mm? → parapharyngeal fat dominant → obesity management essential

□ 4. TMJ assessment (bilateral)
       → Condylar morphology: normal / flattening / erosion / resorption
       → Condylar volume symmetry: >10% asymmetry = resorption concern
       → If resorption present: MMA contraindicated until stabilised; TJR consult

□ 5. Synthetic ceph landmarks
       → SNA, SNB, ANB, SN-MP, MP-H, PAS → surgical movement targets

□ 6. Tooth roots and IAN canal
       → IAN position relative to proposed BSSO osteotomy level
       → Mandibular incisor root length for GA osteotomy safety
       → Le Fort I level relative to maxillary root apices

□ 7. Nasal airway
       → Septal deviation 3D; turbinate volume; nasal valve assessment
       → Plan combined nasal surgery if significant obstruction identified
         (see [[Nasal_Surgery_OSA]])

□ 8. Soft tissue landmarks
       → Hyoid position (estimate MP-H); tongue volume; soft palate length
```

### 5.2 CBCT Findings — Predicting Collapse Site and Surgical Target

| CBCT Finding | Structural Interpretation | Expected DISE Correlation | Surgical Target |
|-------------|--------------------------|--------------------------|----------------|
| Retropalatal Min-CSA; AP round/square | Sagittal palatal narrowing; skeletal | AP velum collapse (V1–V2 AP) | Le Fort I ± UPPP/ESP |
| Retropalatal Min-CSA; lateral ellipse | Parapharyngeal fat; lateral wall | Lateral or concentric velum (V2 lateral/concentric) | Weight loss + MMA; UPPP high failure risk |
| Retroglossal Min-CSA; AP round | Tongue base skeletal narrowing; retrognathia | AP tongue base (T1–T2 AP) | BSSO advancement; ± GA |
| Both levels reduced | Multilevel structural OSA | Multilevel VOTE | Full MMA — both jaws equally important |
| Normal Min-CSA; severe PSG-confirmed OSA | Non-anatomical OSA phenotype | Concentric collapse possible; or loop gain/arousal threshold | DISE mandatory; medical co-management; consider UAS |
| Thick lateral walls (>15 mm); elliptic Min-CSA | Parapharyngeal fat dominant | Concentric velum collapse likely | Weight loss primary; MMA may still improve but weight management essential |
| Condylar erosion + very low SNB | Idiopathic condylar resorption | Severe multilevel collapse | TJR + MMA; do not perform MMA on actively resorbing joints |

### 5.3 VSP Integration — From CBCT Dataset to Theatre

The CBCT DICOM dataset is the entry point for the entire virtual surgical planning (VSP) workflow:

```
CBCT → VSP → THEATRE

STEP 1  CBCT acquisition
        Large FOV · NHP · centric occlusion · 0.3 mm voxel
               ↓
STEP 2  DICOM import — VSP platform
        Dolphin 3D / ProPlan CMF / Materialise Mimics
               ↓
STEP 3  Segmentation
        Bony skeleton · teeth (individual crowns + roots) ·
        airway (semi-automated) · soft tissue envelope
               ↓
STEP 4  Virtual osteotomies
        Le Fort I: advancement amount / impaction / CCW rotation
        BSSO: advancement vector / rotation
        Genioplasty: direction and magnitude
               ↓
STEP 5  Airway simulation
        Pre- vs post-movement volume comparison
        Min-CSA prediction post-osteotomy
        Soft tissue change prediction (Dolphin vector model)
               ↓
STEP 6  Occlusal verification + splint design
        Final occlusion checked against digital dental models
        Intermediate splint (after Le Fort I) + final splint designed
        Splints 3D-printed or milled
               ↓
STEP 7  Export
        STL models · cutting guides · surgical plan briefing PDF
               ↓
THEATRE Surgeon executes planned movements using printed splints
        for intraoperative positioning verification
```

See [[Maxillomandibular_Advancement]] §VSP workflow for complete surgical planning protocol.

---

## 6. Pre- and Post-Surgical Changes on CBCT

Serial CBCT (pre-operative and 6–12 months post-operative) provides objective quantification of surgical outcomes. These findings should always be interpreted alongside the post-operative [[Polysomnography|PSG]] — radiographic improvement and functional improvement are related but not identical.

### 6.1 Expected Volumetric Changes After MMA

| Measurement | Pre-MMA Typical Range | Post-MMA (6–12 months) | Magnitude of Change |
|------------|----------------------|----------------------|---------------------|
| Total pharyngeal volume | 4,000–8,000 mm³ | 12,000–22,000 mm³ | **+150–300%** |
| Retropalatal volume (RPV) | 1,500–3,000 mm³ | 5,000–10,000 mm³ | **+200–300%** |
| Retroglossal volume (RGV) | 1,500–3,000 mm³ | 4,000–9,000 mm³ | **+150–250%** |
| Min-CSA | 15–52 mm² | 150–340 mm² | **+500–900%** |
| PAS (at tongue base) | 5–9 mm | 12–18 mm | +7–10 mm |
| MPAS (retropalatal) | 3–6 mm | 8–14 mm | +5–9 mm |
| Pharyngeal length | 85–95 mm | 80–88 mm | Slight decrease (hyoid rise) |

> **Note:** Population-level averages from published MMA series (Kim, Abramson, Schendel). Individual results depend on advancement distance, CCW rotation, starting anatomy, and post-operative weight changes. Patients who gain weight post-MMA show attenuated or partially reversed airway gains.

### 6.2 Soft Tissue Changes Captured on Post-MMA CBCT

Each skeletal movement at MMA produces predictable soft tissue repositioning captured on serial CBCT:

| Structure | Change After MMA | Driving Mechanism |
|----------|-----------------|------------------|
| Soft palate (velum) | Anterior and superior displacement; increased tension | Le Fort I advancement pulls palatoglossus anteriorly; uvula retracts from posterior pharyngeal wall |
| Tongue base | Anterior displacement; increased resting tension | BSSO repositions genioglossus and geniohyoid origins anteriorly |
| Hyoid | Superior and anterior (MP-H ↓ by 3–6 mm) | Suprahyoid muscle group (geniohyoid, mylohyoid, digastric) carried forward with mandibular advancement |
| Lateral pharyngeal walls | Increased lateral separation | Mechanical tension from simultaneous tongue base and hyoid repositioning |
| Epiglottis | Reduced posterior folding tendency | Hyoid elevation reduces epiglottic inferior tethering |
| Uvula tip | Anterior displacement | Le Fort I palatal movement; palatal recontouring if UPPP combined |
| Nasal soft tissues | Alar base widening ~1 mm per 1 mm Le Fort I (Sheen ratio) | Alar base cinch suture placed at MMA to control this |

### 6.3 Correlating CBCT Changes with PSG AHI — The Evidence

| CBCT Change | Correlation with AHI Reduction | Clinical Notes |
|------------|-------------------------------|----------------|
| Min-CSA improvement | **Moderate–strong** | Most reliable single correlate; not 1:1 because non-anatomical OSA factors persist |
| Total volume increase | **Moderate** | Less specific than Min-CSA; useful as secondary outcome |
| Retropalatal volume change | **Moderate** | Best correlated with retropalatal-dominant OSA; less so for retroglossal-dominant |
| Shape change (elliptic → round) | **Moderate** | Suggests shift from lateral-wall to AP dominant — mechanically favourable |
| Airway length decrease (hyoid rise) | **Weak–moderate** | Captures CCW rotation benefit; less studied as standalone predictor |

### 6.4 Post-MMA CBCT Timing and Interpretation

```
POST-MMA IMAGING AND FUNCTIONAL ASSESSMENT TIMELINE

  Day 0–7:     NO imaging beyond clinical X-ray if complications arise
  Month 1–3:   Post-op PSG at 3 months — FUNCTIONAL outcome first
                → Confirms AHI reduction; guides CPAP weaning decision
  Month 6–12:  CBCT at 6–12 months — STRUCTURAL outcome
                → Postoperative oedema resolved; true airway dimensions
                → Compare Min-CSA pre vs post
                → Verify skeletal positions match VSP plan
                → Assess condylar remodelling
  Year 1+:     No routine CBCT unless:
                → Skeletal relapse suspected
                → Condylar resorption symptoms
                → Weight gain with recurrent OSA symptoms
                → PSG shows renewed AHI elevation requiring explanation
```

---

## 7. Comparison of Imaging Modalities

| Feature | CBCT | Lateral Ceph | DISE | MRI | PSG / HSAT |
|---------|------|-------------|------|-----|------------|
| **3D airway volume** | ✅ Primary tool | ❌ Not calculable | ❌ Not quantified | ✅ High soft tissue detail | ❌ |
| **Min-CSA** | ✅ Most validated | ❌ Not calculable | ❌ Not measured | ✅ Possible; not routine | ❌ |
| **Dynamic collapse pattern** | ❌ Static | ❌ Static | ✅ **Gold standard** | ⚠️ Research use only | ❌ |
| **AP airway dimensions** | ✅ Precise | ✅ PAS, MPAS, IPAS | ✅ Visualised | ✅ | ❌ |
| **Lateral airway dimensions** | ✅ | ❌ Invisible | ✅ Visualised | ✅ | ❌ |
| **Airway shape (elliptic/round)** | ✅ Aspect ratio | ❌ | ✅ Visual impression | ✅ | ❌ |
| **OSA severity / AHI** | ❌ | ❌ | ❌ | ❌ | ✅ **Gold standard** |
| **OSA phenotyping** (loop gain, arousal threshold) | ❌ | ❌ | ❌ | ❌ | ✅ Specialist PSG analysis |
| **TMJ morphology (bilateral)** | ✅ Bone detail | ⚠️ Superimposed | ❌ | ✅ Disc + bone | ❌ |
| **Skeletal measurements (SNA, SNB, etc.)** | ✅ Synthetic ceph | ✅ Primary tool | ❌ | ⚠️ Limited | ❌ |
| **VSP integration** | ✅ Native DICOM | ❌ | ❌ | ❌ | ❌ |
| **Tooth roots / IAN canal** | ✅ | ⚠️ Distorted | ❌ | ❌ | ❌ |
| **Soft tissue characterisation** | ⚠️ Limited | ❌ | ✅ Mucosal | ✅ Best | ❌ |
| **Parapharyngeal fat** | ⚠️ HU density | ❌ | ✅ Visual estimate | ✅ Precise | ❌ |
| **Radiation dose** | 68–1073 μSv | ~5 μSv | Zero (anaesthetic risk) | **Zero** | Zero |
| **Cost** | Moderate | Low | High (theatre) | High | Moderate (PSG) / Low (HSAT) |
| **Availability** | High (dental practice) | Very high | Specialist centre | Specialist centre | Variable |
| **Reproducibility** | High | High | Moderate | High | Moderate |
| **Post-operative follow-up tool** | ✅ | ✅ | ✅ (revision cases) | Rarely used | ✅ **Mandatory** |

> **The Three-Modality Rule:**
> - **CBCT** answers: *where is the anatomy structurally narrow?*
> - **DISE** answers: *what site collapses, in which direction, and to what degree?*
> - **PSG** answers: *how physiologically severe is the resulting sleep disorder?*
>
> All three are essential for complete surgical evaluation of moderate-severe OSA. None replaces the others. A surgeon who relies on CBCT alone for surgical planning lacks collapse direction (DISE) and functional severity confirmation (PSG). A surgeon who relies on PSG severity alone lacks the anatomical roadmap for procedure selection.

---

## 8. Radiation Considerations and ALARA Principles

### 8.1 Effective Dose — CBCT in Context

Radiation dose for CBCT is expressed as **effective dose (μSv)** — the biologically weighted dose to all irradiated tissues, accounting for tissue radiosensitivity. Values vary substantially by machine, FOV, mA/kVp settings, and patient size:

| Modality | Effective Dose (μSv) | Background Radiation Equivalent | Notes |
|---------|---------------------|--------------------------------|-------|
| Dental periapical radiograph | ~5 μSv | ~1 day | Lowest dental radiation source |
| Lateral cephalogram | ~5–6 μSv | ~1 day | Equivalent to periapical |
| Dental panoramic (OPG) | ~14–24 μSv | ~3–5 days | Standard pre-operative dental imaging |
| **Small FOV CBCT** (6×6 cm) | ~35–85 μSv | ~7–17 days | Acceptable for limited indications |
| **Medium FOV CBCT** (13×9 cm) | ~45–150 μSv | ~9–30 days | Common jaw + airway compromise |
| **Large FOV CBCT** (23×17 cm) | **~68–1,073 μSv** | ~14–214 days | Wide range — machine and protocol dependent |
| Medical CT head | ~900–2,000 μSv | ~180–400 days | Highest ionising source in this context |
| Annual background radiation (UK avg) | ~2,700 μSv/yr | Baseline | For context |
| Chest X-ray | ~20 μSv | ~4 days | Reference comparison |

> The wide range for large FOV CBCT (68–1,073 μSv) reflects substantial machine-to-machine variability. Clinics using older or less optimised equipment may deliver doses approaching the lower end of medical CT. Clinics with dose-reduction protocols (lower mA, pulsed beam, auto-exposure control) approach the lower end. Always request dose optimisation reports from your CBCT provider.

### 8.2 ALARA Principles Applied to CBCT Airway Imaging

ALARA (As Low As Reasonably Achievable) is the governing principle for ionising radiation in clinical practice. Applied specifically to CBCT airway imaging:

| ALARA Principle | Practical Application |
|----------------|----------------------|
| **Justification** — every exposure must have a net clinical benefit | CBCT for MMA planning: justified — clinical benefit (surgical precision, airway prediction, splint fabrication) clearly outweighs dose. CBCT to "screen for OSA" in a patient who will not have surgery: not justified — use lateral ceph or HSAT instead |
| **Optimisation** — use lowest dose achieving diagnostic purpose | Select lowest mA and appropriate kVp; use auto-exposure control; 0.4 mm voxel acceptable for airway; reserve 0.2 mm for fine bone detail only |
| **FOV limitation** — smallest FOV covering the clinical objective | For airway analysis: large FOV mandatory. For a single implant: small FOV only. Never acquire large FOV "just in case" when a smaller FOV answers the specific question |
| **No duplicate exposures** | Generate synthetic cephalogram from CBCT — eliminates separate lateral ceph. Do not acquire CBCT and separate OPG if OPG can also be generated from CBCT data |
| **Children — heightened justification** | Growing patients have higher radiosensitivity and longer remaining life expectancy. Use lateral ceph + OPG for initial assessment; reserve CBCT for confirmed surgical planning only; never use large FOV CBCT for diagnostic screening in a child |
| **Serial scanning — minimum frequency** | Pre-operative (once); post-operative at 6–12 months (once). Not at every follow-up visit. Additional scans only for specific clinical indication (condylar resorption; relapse assessment) |
| **Documentation** | Record clinical justification for every CBCT in the patient record; note dose information if available from the machine report |

### 8.3 When MRI Is Preferable to CBCT

| Clinical Scenario | Why MRI Is Preferred |
|------------------|---------------------|
| Parapharyngeal fat quantification (research or complex obesity-driven OSA) | MRI discriminates fat/muscle/mucosa precisely; HU density on CBCT only approximates fat |
| TMJ disc-condyle relationship assessment | MRI is the gold standard for articular disc position and disc morphology; CBCT shows only bone |
| Suspected nasopharyngeal or oropharyngeal mass | MRI soft tissue characterisation superior; CBCT is inadequate for soft tissue tumour assessment |
| Paediatric patients requiring repeat follow-up imaging | MRI eliminates ionising radiation for serial assessments in growing patients |
| Soft palate internal structure (velar thickness, levator orientation) | MRI resolves muscle layers within the soft palate; CBCT cannot |

---

## 9. High-Yield OMFS Pearls

> **Pearl 1 — Min-CSA: Three Numbers That Drive the Plan**
> For every CBCT, extract three things from the Min-CSA: (1) the *value* (<52 mm² = structural OSA confirmed), (2) the *location* (retropalatal vs retroglossal = which jaw movement is primary), and (3) the *shape* (elliptic = obesity/lateral collapse; round = skeletal/AP collapse). These three data points from a single axial slice direct the surgical strategy more efficiently than any other single CBCT measurement.

> **Pearl 2 — Large FOV From the Start**
> Ordering a medium or small FOV CBCT that subsequently requires airway analysis means a repeat scan — doubling the patient's radiation exposure and delaying planning. If MMA is anywhere on the treatment pathway when you order imaging, order large FOV. The marginal dose increase is justified; the administrative and radiation cost of a second acquisition is not.

> **Pearl 3 — Generate Your Ceph From the CBCT**
> Synthetic lateral cephalograms reconstructed from CBCT DICOM data are validated as equivalent to conventional cephs for SNA, SNB, PAS, and MP-H measurements in multiple published studies. Generating the synthetic ceph eliminates a separate exposure (~5 μSv) and reduces patient burden. Calibrate your specific software's reconstruction against a conventional ceph at least once — minor landmark discrepancies exist between platforms.

> **Pearl 4 — CBCT Does Not Predict Collapse Direction**
> A perfectly narrow retropalatal Min-CSA on CBCT does not tell you whether that airway collapses anteroposteriorly (responding well to UPPP), laterally (responding to palatal procedures with lateral wall work), or concentrically (predicting failure of all palatal surgery and indicating MMA). That information requires DISE. Never select a soft tissue surgical procedure based on CBCT alone — always pair with DISE for procedure-level decision making.

> **Pearl 5 — Watch for the Discordant CBCT–Ceph Patient**
> The most important case CBCT identifies that lateral ceph misses is the patient with near-normal PAS (10–11 mm) but severely elliptic Min-CSA (18–25 mm²) with thick lateral walls. The ceph does not flag surgical candidacy; the CBCT reveals severe obesity-driven airway compromise. These patients need CBCT to receive appropriate treatment planning.

> **Pearl 6 — PSG Is Always the Outcome Arbiter**
> Post-MMA CBCT demonstrating dramatic airway expansion (Min-CSA 22 → 230 mm²) confirms that the surgery was executed correctly and the skeletal movement was achieved. It does not confirm that the patient's OSA has resolved. Non-anatomical OSA components (loop gain, arousal threshold) and weight gain can maintain clinical OSA despite excellent structural anatomy. Always confirm functional outcomes with PSG at 3–6 months — the CBCT documents the anatomy; the PSG documents the disease.

> **Pearl 7 — Tongue Swallow Artefact: Verify Before Reporting**
> If your retroglossal volume appears unexpectedly large or the retroglossal Min-CSA appears normal in a patient with severe OSA and low SNB, scroll through the axial slices manually. A patient who swallowed during acquisition will show an artificially open retroglossal space at that moment. Cross-reference with the sagittal reconstruction — if the tongue dorsum profile looks elevated or the epiglottis is displaced, the scan contains swallow artefact and the retroglossal measurement is unreliable.

---

## Wikilinks

| Page | Status |
|------|--------|
| [[Obstructive_Sleep_Apnea]] | ✅ Exists |
| [[Cephalometric_Analysis_OSA]] | ✅ Exists |
| [[Maxillomandibular_Advancement]] | ✅ Exists |
| [[DISE_Drug_Induced_Sleep_Endoscopy]] | ✅ Exists |
| [[Upper_Airway_Anatomy]] | ✅ Exists |
| [[Polysomnography]] | ✅ Exists |
| [[Craniofacial_Morphology_OSA]] | ✅ Exists |
| [[Genioglossus_Advancement]] | ✅ Exists |
| [[Palatal_Surgery_OSA]] | ✅ Exists |
| [[Nasal_Surgery_OSA]] | ✅ Exists |
| [[Perioperative_Management_OSA]] | ✅ Exists |
| [[Pediatric_OSA]] | ✅ Exists |
| [[Non_Surgical_Management_OSA]] | ✅ Exists |
| [[OSA_Comorbidities]] | ✅ Exists |
| [[Sleep_Disorders]] | ✅ Exists (MOC) |
| [[Miniscrew_Assisted_Maxillary_Expansion]] | ✅ Exists |
| [[Total_Joint_Replacement_MMA]] | ✅ Exists |
| [[Upper_Airway_Stimulation]] | ✅ Exists |

---

## Key References

1. Berry RB, Wagner MH. *Sleep Medicine Pearls*, 3rd Edition. Saunders/Elsevier, 2015.
2. Kim KB, Movahed R, Malhotra RK, Stanley JJ (Eds.). *Management of Obstructive Sleep Apnea: An Evidence-Based, Multidisciplinary Textbook*. Springer Nature, 2021.
3. Salman SO (Ed.). *Modern Management of Obstructive Sleep Apnea*. Springer Nature, 2019.
4. Ogawa T, Enciso R, Shintaku WH, Clark GT. Evaluation of cross-section airway configuration of obstructive sleep apnea. *Oral Surg Oral Med Oral Pathol Oral Radiol Endod*. 2007;103(1):102–108.
5. Schendel SA, Powell NB, Jacobson R. Sleepy hollow effect: the myth of normal skeletal anatomy in obstructive sleep apnoea. *J Oral Maxillofac Surg*. 2010;68(10):2430–2434.
6. Abramson Z, Susarla SM, Lawler M, Bouchard C, Troulis M, Kaban LB. Three-dimensional computed tomographic airway analysis of patients with obstructive sleep apnea treated by maxillomandibular advancement. *J Oral Maxillofac Surg*. 2011;69(3):677–686.
7. De Roo N, Bollen AM, Oberoi S. Comparison of a conventional lateral cephalograph and a synthetic lateral cephalograph derived from a cone-beam computed tomographic scan. *Am J Orthod Dentofacial Orthop*. 2018;153(1):80–86.
