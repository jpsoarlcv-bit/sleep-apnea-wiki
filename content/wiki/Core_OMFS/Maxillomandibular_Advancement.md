# Maxillomandibular Advancement (MMA)

**Tags:** #MMA #OMFS #Surgery #OSA #Orthognathic
**MOC:** [[Sleep_Disorders]]
**Related:** [[Obstructive_Sleep_Apnea]] | [[Upper_Airway_Anatomy]] | [[Cephalometric_Analysis_OSA]] | [[DISE_Drug_Induced_Sleep_Endoscopy]] | [[Genioglossus_Advancement]] | [[Total_Joint_Replacement_MMA]] | [[Polysomnography]] | [[Non_Surgical_Management_OSA]] | [[Oral_Appliance_Therapy]] | [[Palatal_Surgery_OSA]] | [[Pediatric_OSA]] | [[Perioperative_Management_OSA]] | [[Craniofacial_Morphology_OSA]]

---

## 1. Definition

**Maxillomandibular Advancement (MMA)** is a bimaxillary orthognathic surgical procedure that simultaneously advances the maxilla (via Le Fort I osteotomy) and mandible (via bilateral sagittal split osteotomy, BSSO) to enlarge the upper airway at multiple levels. It is the **most effective surgical treatment for OSA**, short of tracheostomy, with documented success rates of **86–100%** in appropriately selected patients.

### Mechanism of Airway Enlargement
MMA expands the pharyngeal airway through two simultaneous mechanisms:

| Structure Advanced | Airway Effect |
|-------------------|---------------|
| **Maxilla (Le Fort I)** | Pulls soft palate and palatoglossus anteriorly and superiorly → directly enlarges **retropalatal** airway; increases nasopharyngeal volume |
| **Mandible (BSSO)** | Advances genioglossus, geniohyoid, mylohyoid, and digastric (anterior belly) attachments → pulls tongue base anteriorly → enlarges **retroglossal** airway |
| **CCW rotation (both jaws)** | Simultaneous counterclockwise rotation amplifies airway gain at both levels while optimizing facial aesthetics |
| **Genioplasty (adjunct)** | Frees and advances genial segment → maximizes anterior tongue traction |

See [[Upper_Airway_Anatomy]] for anatomical basis of these effects.

---

## 2. Indications and Patient Selection

### Primary Indications
- **Moderate-to-severe OSA** (AHI ≥15) with documented upper airway obstruction amenable to skeletal expansion
- **CPAP intolerance or refusal** — the most common indication; MMA as definitive alternative
- **Concomitant dentofacial deformity** (Class II malocclusion, retrognathia, narrow arch) requiring correction
- **Failed Phase I (soft tissue) surgery** — MMA as Phase II intervention after unsuccessful UPPP or other soft tissue procedures
- **Craniofacial predisposing features:** mandibular hypoplasia, micrognathia, narrow maxillary arch, hyperdivergent facial pattern

### Strong Consideration (Per Salman, 2019)
- Patients with **mandibular hypoplasia, microgenia, and a narrow maxillary arch** — MMA strongly recommended even as first surgical intervention
- Patients preferring definitive resolution over CPAP dependency
- Surgeons who favor MMA-first approach argue that failed Phase I soft tissue procedures may cause palatal scarring that complicates subsequent MMA

### Contraindications
| Contraindication | Notes |
|-----------------|-------|
| Severe systemic comorbidities precluding general anesthesia | Thorough cardiac/pulmonary clearance required preoperatively |
| Active, uncontrolled TMJ disease | May require alloplastic TMJ replacement + MMA (see [[Total_Joint_Replacement_MMA]]) |
| Significant periodontal disease | Bone and periodontal health must be optimized first |
| Insufficient mandibular bone stock | Thin anterior mandible limits BSSO; alternatives: distraction osteogenesis |
| Patient unwilling to accept facial appearance changes | Informed consent essential; VSP visualization assists discussion |
| Morbid obesity (relative) | Encourage weight loss preoperatively; high BMI does not preclude MMA but increases risk |

### Patient Selection Pearls
- DISE should be performed to confirm multilevel collapse pattern (see [[DISE_Drug_Induced_Sleep_Endoscopy]])
- **Concentric velum collapse** on DISE predicts poor response to UPPP but good response to MMA
- Some patients with **above-average airway on imaging** may still have collapsible airway — MMA addresses the dynamic component, not just static narrowing
- Age is not an absolute contraindication; older patients may have higher comorbidity risk but similar surgical outcomes

---

## 3. Preoperative Workup

### 3.1 Sleep Medicine Evaluation
- Baseline **polysomnography (PSG)** confirming diagnosis and severity ([[Polysomnography]])
- Medical optimization: blood pressure control, cardiac clearance, glycemic control
- Discontinue anticoagulants per protocol

### 3.2 Clinical Examination
- Full head and neck exam: Mallampati class, tonsil size, retrognathia assessment, Epworth Sleepiness Scale
- **Neck circumference** (>43 cm M / >40 cm F)
- TMJ examination: range of motion, clicking, pain, condylar morphology
- Periodontal status and dental health assessment

### 3.3 Imaging
| Study | Purpose |
|-------|---------|
| **Lateral cephalogram** | SNA, SNB, ANB, PAS, MP-H, soft palate length, Frankfort–mandibular plane angle (see [[Cephalometric_Analysis_OSA]]) |
| **CBCT** | 3D airway volumetric analysis, Min-CSA, airway at multiple levels, TMJ assessment, bone stock evaluation |
| **Panoramic radiograph** | Dental status, tooth root positions, IAN canal proximity |
| **MRI TMJ** | Indicated if condylar resorption or disc displacement suspected |
| **DISE** | Dynamic collapse pattern, VOTE classification (see [[DISE_Drug_Induced_Sleep_Endoscopy]]) |

### 3.4 Orthodontic Preparation
Presurgical orthodontics is required in most cases (6–18 months):
- **Dental decompensation:** remove dental compensations for underlying skeletal discrepancy
- **Arch coordination:** ensure arches will coordinate post-advancement
- **Uprighting posterior teeth** on basal bone prior to surgery
- **Palatal expansion** (may be done surgically or orthodontically): widens maxillary arch, increases nasal floor width, accommodates mandibular advancement

> **Surgery-first approach (SFA):** Some centers perform MMA without presurgical orthodontics, completing orthodontic finishing postoperatively. This reduces total treatment time but requires meticulous planning and is not universally adopted.

### 3.5 Multidisciplinary Team Assembly
- **OMFS** — primary surgeon
- **Orthodontist** — presurgical/postsurgical orthodontics
- **Sleep physician** — preop PSG, postop follow-up
- **Anesthesia** — anticipated difficult airway planning
- **Myofunctional therapist** — pre/post-surgical muscle training (see [[Myofunctional_Therapy]])

---

## 4. Virtual Surgical Planning (VSP)

### 4.1 Overview
**Computer-Aided Surgical Simulation (CASS)** / VSP has become the **standard of care** for orthognathic surgery planning, replacing traditional model surgery and 2D prediction tracings. Planning accuracy: mean linear difference of **0.81 mm** (maxilla 0.71 mm, mandible 0.91 mm); mean angular difference **0.95°**.

### 4.2 VSP Workflow

```
Step 1: Data Acquisition
   ├── CBCT DICOM data (facial skeleton, airway, TMJ)
   ├── Intraoral scan or digital dental model (STL)
   └── Facial photographs and clinical measurements

Step 2: Digital Model Fusion
   └── Register dental model to CBCT → accurate tooth-bone relationship

Step 3: Virtual Osteotomies
   ├── Le Fort I osteotomy line planned
   ├── BSSO planned bilaterally
   └── Genioplasty planned if indicated

Step 4: Movement Planning
   ├── Define advancement amounts (typically ≥10 mm maxilla, ≥10 mm mandible)
   ├── Plan CCW rotation if indicated
   ├── Verify final occlusion
   └── Evaluate airway change (Dolphin 3D, InVivo Dental, Mimics, etc.)

Step 5: Airway Analysis
   └── Predict Min-CSA and volume change post-surgery

Step 6: Splint Fabrication (CAD/CAM)
   ├── Intermediate splint: guides maxillary position before mandible fixation
   └── Final splint: guides final occlusal position

Step 7: Patient Communication
   └── 3D visualization of planned outcomes shared with patient
```

### 4.3 VSP Software Platforms
Commonly used: **Dolphin 3D**, **InVivo Dental (Anatomage)**, **Mimics (Materialise)**, **OnDemand3D**, **ProPlan CMF**

### 4.4 Advantages over Traditional Planning
- Precision to **0.01 mm** for planned movements
- CAD/CAM splint fabrication (eliminates manual model surgery error)
- Patient can visualize and consent to expected outcomes
- Facilitates combined procedures (e.g., total joint MMA, segmental osteotomies)
- Reduced planning and operating time after learning curve is achieved

---

## 5. Surgical Technique

### 5.1 Anesthesia Considerations
- **Anticipated difficult airway** — all OSA patients should be assumed to have difficult intubation
- **Nasotracheal intubation** is standard (allows intraoperative occlusal check)
- Awake fiberoptic intubation if Mallampati IV or significant anatomical limitation
- Tracheostomy may be required in very severe OSA (AHI >80, SpO₂ nadir <70%) as precautionary airway
- **No patient-controlled analgesia (PCA)** postoperatively — opioids reduce pharyngeal tone and blunt hypoxic arousal response

### 5.2 Standard Surgical Sequence

The preferred sequence minimizes cumulative error and facilitates stable intermediate positioning:

```
① Genioplasty osteotomies (first, while access is optimal)
   └── Frees genial tubercle segment; do NOT advance yet

② Le Fort I Osteotomy — Maxilla
   ├── Horizontal osteotomy above apices from piriform to pterygoid plates
   ├── Down-fracture and mobilization
   ├── Advancement ≥10 mm (measure at pterygoid plates — most stable posterior reference)
   ├── Optional: CCW rotation (impaction posteriorly, advancement anteriorly)
   ├── Optional: transverse expansion (surgically assisted or palatal osteotomies)
   └── Rigid fixation (titanium plates) using intermediate splint for positioning

③ BSSO — Mandible
   ├── Medial horizontal cut (above inferior alveolar nerve entry)
   ├── Vertical cut through external oblique ridge
   ├── Sagittal split of ramus
   ├── Advancement ≥10 mm
   ├── CCW rotation of distal segment if planned
   └── Rigid fixation (positional screws + plates) using final splint

④ Genioplasty — Advance and Fix
   ├── Advance genial segment (carries genioglossus + geniohyoid attachments)
   ├── Fix with titanium plate and screws
   └── Resuspend mentalis muscle to prevent chin ptosis
```

### 5.3 Counterclockwise Rotation (CCW-MMA)

CCW rotation of the maxillomandibular complex is an advanced modification with specific indications and benefits:

| Feature | Detail |
|---------|--------|
| **Mechanism** | Posterior impaction of maxilla + anterior advancement → entire occlusal plane rotates CCW |
| **Airway benefit** | Greater anterior displacement of tongue base and soft palate per mm of advancement |
| **Aesthetic benefit** | Elevates the nasolabial angle, reduces lower face height, improves chin projection — especially favorable in hyperdivergent patients |
| **Indication** | Hyperdivergent facial pattern (high SN-MP angle), flat occlusal plane, Class II with prominent chin |
| **Caution** | CCW rotation of proximal and distal mandibular segments is a **risk factor for proximal condylar resorption (PCR)**; caution in female patients with pre-existing TMJ disease |

### 5.4 Advancement Targets
- Minimum effective advancement: **≥10 mm** at both maxilla and mandible for reliable OSA resolution
- Average in published case series: **10–12 mm** per jaw
- Larger advancements (>12 mm): greater airway gain but increased relapse risk and neurosensory complication risk
- When anatomically limited by dentition: **subapical (segmental) osteotomy** or **premolar extractions** can facilitate additional mandibular advancement

### 5.5 Palatal Expansion
- Performed if narrow maxillary arch is present (common in OSA patients)
- Surgical expansion up to **14 mm** reported
- Splint used to maintain transverse width postoperatively (removed at ~4 months)
- Widening nasal floor improves nasal airway patency

---

## 6. Variations of MMA

### 6.1 Standard MMA
Bilateral bimaxillary advancement as described above. The vast majority of cases.

### 6.2 MMA with Total Joint Replacement (TJR-MMA)
See [[Total_Joint_Replacement_MMA]] for full details.

- Indicated when **end-stage TMJ disease** (condylar resorption, ankylosis, severe degenerative joint disease) coexists with OSA
- Custom alloplastic TMJ prostheses (Biomet/Zimmer, TMJ Concepts) + simultaneous MMA
- VSP is **essential** — plans prosthesis positioning, ramus recontouring, and jaw movements simultaneously
- Allows MMA in patients who would otherwise have progressive relapse from ongoing condylar resorption
- Reported case: Min-CSA improved from 88 mm² to 186 mm²; maximal incisal opening improved from 5 mm to 38 mm

### 6.3 Modified/Segmental MMA (Seg-MMA)
- Posterior maxillary segment advanced + anterior segment managed separately via segmental osteotomy
- Indicated in Asian patients and those with anterior dental protrusion requiring intrusion/setback
- Avoids exaggeration of acuteness of nasolabial angle
- Mean outcomes: AHI 35.8 → 5.7 (Seg-MMA group) vs 44.9 → 7.6 (conventional MMA group) — both effective

### 6.4 Distraction Osteogenesis (DO)
- Alternative when advancements >10–20 mm are required, exceeding safe BSSO limits
- Internal or external distractor devices placed; activated at 1 mm/day after latency period
- Comparable outcomes to BSSO for smaller advancements; preferred for very large movements
- Especially useful in pediatric patients with craniofacial syndromes (see [[Pediatric_OSA]])

---

## 7. Outcomes Data

### 7.1 Key Meta-Analyses

| Study | n | Baseline AHI | Post-MMA AHI | % Reduction | Success Rate |
|-------|---|-------------|-------------|-------------|-------------|
| **Holty & Guilleminault (2010)** | 627 (22 studies) | 63.9 | 9.5 | 85.1% | 86.0% |
| **AASM Meta-analysis (9 studies)** | Severe OSA | 54.5 | 7.7 | **87%** | — |
| **Zaghi et al.** | — | — | — | ~86% | — |

> **Surgical success definition:** AHI reduction ≥50% **AND** postoperative AHI <20 events/hour

> **Comparison:** MMA reduces AHI by ~87%; UPPP reduces AHI by only ~33% in comparable populations.

### 7.2 Additional Outcome Metrics

| Metric | Pre-MMA | Post-MMA |
|--------|---------|---------|
| Mean AHI | 54.5–63.9 | 7.7–9.5 |
| % AHI reduction | — | 85–87% |
| CPAP discontinuation rate | — | ~93% |
| Minimum axial area (Min-CSA) | 29–169 mm² | 186–340 mm² (case series) |
| MPAS (mid-posterior airway space) | 2 mm (case) | 9 mm (case) |
| Epworth Sleepiness Scale | Elevated | Significant reduction |
| OSA-related QoL scores | Impaired | Significantly improved |

### 7.3 Long-Term Durability
- Surgical success is maintained at **long-term follow-up** (5–10+ years) in most studies
- Relapse of OSA can occur with **postoperative weight gain** or continued natural skeletal remodeling
- Bone relapse most common in **first 2 years** postoperatively
- Rigid fixation and adequate presurgical orthodontics minimize skeletal relapse

### 7.4 MMA vs. Other Surgical Approaches
| Procedure | AHI Reduction | Success Rate | Notes |
|-----------|-------------|-------------|-------|
| **MMA** | ~87% | 86–100% | Best evidence; multilevel |
| UPPP | ~33% | ~50% | Retropalatal only |
| Hypoglossal nerve stimulation | ~68% | ~66% (Woodson 2016) | Selected patients; BMI <32 |
| Genioglossus advancement (alone) | Limited | Lower than MMA | Usually combined with Phase I |
| Tracheostomy | ~100% | ~100% | Last resort; significant morbidity |

---

## 8. Complications

### 8.1 Rates Overview
- **Major complications:** ~1% (Holty & Guilleminault 2010 systematic review)
- Older patients and those with ≥1 preoperative comorbidities carry higher risk
- Most common "complications" (expected, not truly adverse): temporary difficulty breathing/eating and low mood in early recovery

### 8.2 Neurosensory Complications
| Complication | Incidence | Notes |
|-------------|----------|-------|
| Immediate postoperative hypoesthesia (IAN) | ~100% (expected) | Due to nerve traction/manipulation |
| Persistent long-term paresthesia | 12.5–14.2% | Varies by study and advancement amount |
| Permanent anesthesia | ~3% | Larger advancements, pre-existing nerve compromise |
| Mental nerve injury | Less common | Genioplasty-related |

### 8.3 Skeletal Complications
| Complication | Details | Prevention |
|-------------|---------|-----------|
| **Skeletal relapse** | Most common in first 2 years; excess movement and rotation are risk factors | Rigid fixation, adequate orthodontic preparation, avoid over-advancement |
| **Proximal condylar resorption (PCR)** | CCW rotation of both condylar segments is a risk factor; female sex, pre-existing TMJ disease | MRI TMJ pre-op; avoid CCW in high-risk patients; consider TJR-MMA |
| Malocclusion | May occur with inadequate orthodontic preparation or splint error | VSP, experienced orthodontist |
| Hardware failure/infection | Rare; may require hardware removal | Sterile technique, appropriate plate selection |
| Avascular necrosis | Historically described; rare with current techniques | Maintain adequate blood supply to segments |

### 8.4 Perioperative Airway Complications
- **Highest-risk window: first 72 hours postoperatively**
- Opioid analgesics reduce pharyngeal tone and blunt hypoxic arousal → obstruction risk
- **No PCA** — use small IV doses + longer-acting oral medications
- Continuous pulse oximetry monitoring mandatory
- **PAP must NOT be used immediately postoperatively** → risk of subcutaneous emphysema through surgical wounds
- IV dexamethasone intra- and postoperatively reduces edema
- Strict blood pressure control (MAP ~90–100) reduces bleeding risk

### 8.5 Other Complications
| Complication | Notes |
|-------------|-------|
| VTE (DVT/PE) | Incidence ~0.1% in maxillofacial surgery; use compression stockings, LMWH for at-risk patients |
| Pneumomediastinum | Rare; reported historically; spontaneous alveolar rupture mechanism |
| Nasal changes | Tip elevation, alar base widening post-Le Fort I; plan with patient preoperatively |
| Velopharyngeal insufficiency (VPI) | Rare; hypernasal speech; risk with large palatal advancements |
| OSA recurrence | Weight gain postoperatively is primary cause; counsel patients |
| Psychological/mood changes | Common early postoperative finding; proactive psychological support recommended |

---

## 9. Postoperative Management

### 9.1 Immediate Postoperative (Hospital)
- **ICU or step-down monitoring** for first 24–48 hours in severe OSA patients
- Continuous SpO₂ and respiratory rate monitoring
- Nasotracheal tube kept in place if airway security concerns — extubate only when fully awake
- IV dexamethasone to reduce edema
- Strict blood pressure control (MAP 90–100 mmHg)
- Avoid PCA opioids; use IV doses + oral medications

### 9.2 Diet and Jaw Function
- **Full liquid diet:** 0–2 weeks
- **Soft diet:** weeks 2–6
- **Normal diet:** after 6–8 weeks, once healing confirmed
- Intermaxillary elastics (not rigid fixation) preferred for OSA patients — reduces airway compromise risk vs. wired shut MMF

### 9.3 PAP Therapy Post-Surgery
- **Do NOT use CPAP/PAP immediately postoperatively** (subcutaneous emphysema risk)
- Restart PAP therapy at **6 weeks postoperatively** (may use at reduced pressure)
- Continue PAP for 4–6 months until postoperative PSG confirms AHI reduction
- ~93% of patients no longer require CPAP after confirmed MMA success

### 9.4 Orthodontic Follow-Up
- Presurgical orthodontic appliances remain in place during healing
- Postsurgical orthodontic finishing begins ~6–8 weeks postoperatively
- Total postsurgical orthodontic phase: 6–12 months
- Final records: cephalometric analysis, CBCT, photographs, dental models

### 9.5 Sleep Study Follow-Up
- **Postoperative PSG:** at **3–6 months** after surgery
- Confirms AHI reduction and determines if CPAP can be discontinued
- If residual OSA persists (AHI >5): assess for weight gain, skeletal relapse, or incomplete correction at a specific airway level

### 9.6 Myofunctional Therapy
- Begin at 6–8 weeks postoperatively
- Tongue, soft palate, and pharyngeal muscle exercises
- Enhances neuromuscular adaptation to new skeletal position
- Reduces AHI an additional ~50% as adjunct; improves long-term outcomes

### 9.7 Weight Management and Long-Term Surveillance

Weight regain is the **primary cause of long-term OSA recurrence after MMA**. This is the single most important post-surgical lifestyle counselling point. MMA permanently enlarges the skeletal and bony airway framework — but soft tissue re-deposition around a larger pharyngeal space can re-collapse the airway even when the skeletal result is perfect. A patient who gains 15 kg in the 3 years following an otherwise successful MMA can return to pre-surgical AHI levels despite an intact 12 mm maxillary advancement.

**Post-MMA weight surveillance protocol:**

| Timepoint | Action | Threshold for Concern |
|-----------|--------|----------------------|
| Pre-op baseline | Record BMI; waist circumference; neck circumference | — |
| 3–6 months post-MMA | PSG + weight check | AHI ≥5 despite adequate advancement → check weight, review CBCT for relapse |
| 12 months post-MMA | Weight + AHI review | Weight gain >5% from surgical baseline → intensify counselling |
| Annually (years 1–5) | Weight + symptom review; PSG if symptomatic | Weight gain >10% from surgical baseline → repeat HSAT; consider GLP-1 referral |
| Annually (years 5+) | Symptom screen; weight check | Any recurrence of snoring or EDS → HSAT before assuming skeletal relapse |

**Weight gain → OSA recurrence: quantitative relationships:**

| Weight Change | Expected AHI Change | Evidence |
|-------------|-------------------|---------|
| +10% body weight | AHI ↑ ~32% | Wisconsin Sleep Cohort |
| +15 kg | Sufficient to fully negate a 10 mm MMA advancement in obese patients | Veasna et al. case series |
| −10% body weight | AHI ↓ ~26% | Wisconsin Sleep Cohort |
| Bariatric surgery post-MMA | AHI may fall to <1; combination highly effective | Case reports |

**Distinguishing weight-related recurrence from skeletal relapse:**

The clinical question after post-MMA AHI relapse is whether the cause is weight-related (soft tissue) or skeletal (hardware failure, condylar resorption). This distinction is critical because management differs completely:

```
Post-MMA AHI ≥10 on follow-up PSG
          ↓
CBCT review: compare to post-op planning CBCT
     ├── Skeletal position maintained → Weight-related recurrence
     │       → Weight management; GLP-1 referral if BMI >27
     │       → Myofunctional therapy intensification
     │       → CPAP/APAP trial if BMI gain >10 kg
     │       → Consider low-protrusion OAT adjunct
     │
     └── Skeletal relapse detected → Orthognathic reassessment
             → TMJ evaluation (rule out PCR)
             → Multidisciplinary conference
             → Revision MMA vs. CPAP long-term if relapse <3 mm
```

**GLP-1 receptor agonist referral (post-MMA):**

The emergence of semaglutide (Wegovy, 2.4 mg/week SC) as an obesity pharmacotherapy with documented AHI reduction (~51%, SURMOUNT-OSA 2024) creates a new adjunct option for post-MMA patients experiencing weight regain. Criteria for referral to endocrinology:

| Criterion | Threshold |
|-----------|-----------|
| BMI | ≥30 (or ≥27 with comorbidity: HTN, T2DM, OSA recurrence) |
| Weight gain since MMA | >10% of surgical baseline body weight |
| AHI trajectory | Increasing on annual review despite stable skeletal result |
| Patient preference | Declines CPAP re-initiation; motivated for pharmacological approach |

> **Clinical Pearl:** The most useful single post-MMA question at every annual follow-up is not "how is your breathing?" but "what is your current weight compared to your weight at the time of surgery?" A 10 kg gain in a patient with a perfect post-MMA CBCT is a high-probability explanation for a recurrent AHI of 12. Do not order a new CBCT or plan revision surgery until weight has been addressed and a follow-up HSAT performed after weight stabilisation.

> **Why This Matters:** MMA outcomes literature reports success rates at 6–12 months post-op. The literature on 5–10 year outcomes consistently shows gradual AHI drift upward, driven primarily by weight — not skeletal relapse. Counselling patients before MMA that the surgery creates a permanently larger airway framework *but not permanent immunity to obesity-related OSA* sets appropriate expectations and motivates long-term weight vigilance. This conversation should happen at the preoperative consent appointment, not after the AHI recurs.

---

## 10. OMFS Pearls and Controversies

### 10.1 Clinical Pearls
> **"Short of tracheostomy, MMA has become the most definitive, permanent treatment for OSA."** *(Movahed, 2021)*

- Always confirm with CBCT that the patient has a structurally narrow airway OR has a collapsible airway before recommending MMA — some patients have above-average airway dimensions but extreme collapsibility; MMA is still effective in these cases by altering the dynamic fluid mechanics
- Measure advancement at the **pterygoid plates** — the most reliable posterior landmark for maxillary advancement
- CCW rotation provides disproportionate airway gain per mm of advancement compared to simple anterior movement — consider in all hyperdivergent patients
- A **minimum axial area (Min-CSA) < 52 mm²** on CBCT strongly predicts surgical need; post-MMA values typically exceed 150–200 mm²
- Document **DISE findings** — concentric collapse pattern at velum predicts excellent MMA response; isolated tongue base collapse can sometimes be addressed with GA alone

### 10.2 Controversies

| Controversy | Perspectives |
|------------|-------------|
| **Phase I first vs. MMA first** | Stanford protocol favors Phase I → reassess → MMA if insufficient. Others argue Phase I failure causes palatal scarring that complicates MMA, and advocate MMA-first for moderate-severe OSA with craniofacial contributors |
| **Minimum advancement for efficacy** | Most studies support ≥10 mm; some evidence that smaller advancements (6–8 mm) may be effective in selected patients |
| **Role of CCW rotation** | Increases airway gain but adds PCR risk in susceptible patients; not universally adopted |
| **Surgery-first approach (SFA)** | Reduces total treatment time but requires precise planning; growing acceptance |
| **BMI threshold** | No absolute BMI cutoff; high BMI increases perioperative risk but does not preclude success; weight loss encouraged preoperatively |
| **Long-term skeletal stability** | Rigid fixation has improved but some relapse is universal; whether relapse compromises functional outcomes is debated |
| **VSP vs. traditional planning** | VSP is now near-universal standard of care; cost and learning curve remain barriers in some settings |

---

## 11. Wikilinks in This Page

| Link | Status |
|------|--------|
| [[Obstructive_Sleep_Apnea]] | ✅ Exists |
| [[Upper_Airway_Anatomy]] | ✅ Exists |
| [[Sleep_Disorders]] | ✅ Exists (MOC) |
| [[Cephalometric_Analysis_OSA]] | ✅ Exists |
| [[DISE_Drug_Induced_Sleep_Endoscopy]] | ✅ Exists |
| [[Genioglossus_Advancement]] | ✅ Exists |
| [[Total_Joint_Replacement_MMA]] | ✅ Exists |
| [[Polysomnography]] | ✅ Exists |
| [[Oral_Appliance_Therapy]] | ✅ Exists |
| [[Non_Surgical_Management_OSA]] | ✅ Exists |
| [[Pediatric_OSA]] | ✅ Exists |
| [[Myofunctional_Therapy]] | ✅ Exists |
| [[Craniofacial_Morphology_OSA]] | ✅ Exists |

---

## Key References

1. Berry RB, Wagner MH. *Sleep Medicine Pearls*, 3rd Edition. Saunders/Elsevier, 2015.
2. Kim KB, Movahed R, Malhotra RK, Stanley JJ (Eds.). *Management of Obstructive Sleep Apnea: An Evidence-Based, Multidisciplinary Textbook*. Springer Nature, 2021.
3. Salman SO (Ed.). *Modern Management of Obstructive Sleep Apnea*. Springer Nature, 2019.
