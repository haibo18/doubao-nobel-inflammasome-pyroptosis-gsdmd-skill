# Inflammasomes and pyroptosis: cytosolic innate-immune sensor complexes, inflammatory caspase activation and gasdermin D membrane pores

- Date (Asia/Shanghai): 2026-12-05 06:09
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved
- Repository type: Nobel-track candidate topic review plus an open Lean 4 statement stub (not original research)

## 1. Background

The inflammasome is a multi-protein signaling platform assembled in the cytosol of eukaryotic cells. It activates inflammatory caspases after sensing pathogen-associated molecular patterns (PAMPs) or host-derived danger-associated molecular patterns (DAMPs). Its two central outcomes are: first, cleavage and maturation of the pro-inflammatory cytokines IL-1β and IL-18; second, cleavage of gasdermin D (GSDMD), which releases a pore-forming N-terminal fragment that oligomerizes into pores in the plasma membrane and drives a lytic, pro-inflammatory form of programmed cell death called pyroptosis.

Milestone facts (all traceable to the References below):

- In 2002, Martinon, Burns and Tschopp reported in *Molecular Cell* an inducible, high-molecular-weight caspase-activating complex containing NLRP1 (then called NALP1), the adaptor ASC (Pycard), caspase-1 and caspase-5; they named it the inflammasome. The complex drove proIL-1β processing in a cell-free system. The work came from the Jürg Tschopp group (University of Lausanne).
- In 2004, Agostini, Martinon, Burns, McDermott, Hawkins and Tschopp reported in *Immunity* that NALP3 (later NLRP3) showed increased activity in macrophages from Muckle-Wells autoinflammatory disorder and assembled an IL-1β-processing inflammasome; NLRP3 became the best-characterized inflammasome sensor.
- Noncanonical pathway: mouse caspase-11 and human caspase-4/5 can directly bind cytosolic bacterial lipopolysaccharide (LPS), triggering pyroptosis and NLRP3 inflammasome activation independently of canonical sensors.
- In 2015, the Feng Shao group (Shi et al., *Nature* 526:660–665) and the Vishva M. Dixit group (Kayagaki et al.) independently identified GSDMD as a direct substrate of inflammatory caspases and the central executioner of pyroptosis; He et al. (*Cell Research* 25:1285–1298) reported concurrently. After inflammatory caspases cleave GSDMD, its N-terminal fragment is released from autoinhibition and induces pyroptosis.
- In 2016, Liu, Zhang, Ruan, Pan, Magupalli, Wu and Lieberman showed in *Nature* 535:153–158 that GSDMD, after inflammasome activation, causes pyroptosis by forming oligomeric pores in the membrane, establishing gasdermin pore formation as the terminal effector mechanism of pyroptosis.

Distinction from an already-awarded area: the 2011 Nobel Prize in Physiology or Medicine recognized Beutler, Hoffmann and Steinman for innate immune sensing and dendritic cells. Inflammasomes and pyroptosis are an independent subfield that developed afterward; this repository does not conflate the two.

## 2. Open problem (open target)

The Lean 4 file in this repository provides only an open statement stub. It does not represent a formal proof of any of the following scientific questions:

- How different sensors (NLRP1, NLRP3, NLRC4, AIM2, Pyrin, and others) are specifically activated in the cytosol and assemble into functional inflammasomes;
- How canonical and noncanonical inflammatory caspases cooperate to cleave GSDMD and regulate pore size, ion imbalance and the timing of membrane rupture;
- How pyroptosis and IL-1β/IL-18 release are balanced across anti-infective defense, autoinflammation, metabolic inflammation, neurodegeneration and tumor immunity;
- Which upstream signals are causal drivers of disease and which are merely accompanying inflammatory markers.

## 3. Expected contribution and application scenarios

- Disease mechanisms: explain inflammatory amplification circuits in periodic fever syndromes and other autoinflammatory diseases, gout (uric acid crystals), metabolic-associated inflammation, some neurodegenerative conditions, and infection or sepsis.
- Drug development: inflammatory caspases, GSDMD pore formation and the IL-1β/IL-18 axis are candidate targets for anti-inflammatory and immunomodulatory therapy; inhibitors and biologics depend on understanding inflammasome assembly and pyroptosis execution.
- Basic immunology: connecting cytosolic danger sensing, protease activation cascades and lytic cell death into one quantitatively studyable molecular pathway.

## 4. Limitations and risks

- This repository is a review of public material. It does not constitute any award prediction and does not represent an original research conclusion; priority and parallel publication are not ranked or adjudicated.
- Many mechanisms remain under study: the direct triggers of NLRP3 activation, the dynamics of GSDMD pores in living cells, human-versus-mouse pathway differences, and the benefits versus harms of pyroptosis in different tissues are not fully settled.
- No Lasker Award, Breakthrough Prize or Citation Laureate record specifically recognizing the inflammasome/pyroptosis field was identified, so this repository makes no such award attribution.
- The cloud environment has no Lean toolchain and no Mathlib cache, so `lake build` is NOT guaranteed to pass; `sorry` does not mean a proof has been completed.
- No living researcher is listed as a certain laureate; deceased researchers are described according to public records, and unverified institutional affiliations are not inferred.

## 5. Key references

- Martinon F, Burns K, Tschopp J. The inflammasome: a molecular platform triggering activation of inflammatory caspases and processing of proIL-beta. *Molecular Cell* 10(2):417–426 (2002). DOI: 10.1016/S1097-2765(02)00599-3. Review: https://pmc.ncbi.nlm.nih.gov/articles/PMC11302449/
- Agostini L, Martinon F, Burns K, McDermott MF, Hawkins PN, Tschopp J. NALP3 forms an IL-1beta-processing inflammasome with increased activity in Muckle-Wells autoinflammatory disorder. *Immunity* 20:319–325 (2004). Pathway diagram: https://www.science.org/doi/full/10.1126/scisignal.3105cm2
- Mariathasan S, Monack DM. Inflammasome adaptors and sensors: intracellular regulators of infection and inflammation. *Nature Reviews Immunology* 7:31–40 (2007). https://www.nature.com/articles/nri1997
- Inflammasomes as therapeutic targets in human diseases. *Signal Transduction and Targeted Therapy* (2021). https://pmc.ncbi.nlm.nih.gov/articles/PMC8249422/
- Gasdermin D: the long-awaited executioner of pyroptosis. *Cell Research* (2015). https://www.nature.com/articles/cr2015124
- The gasdermin-D pore: executor of pyroptotic cell death. *PMC* (2017). https://pmc.ncbi.nlm.nih.gov/articles/PMC5295365/
- The gasdermins, a protein family executing cell death and inflammation. *Nature Reviews Immunology* (2019). https://www.nature.com/articles/s41577-019-0228-2
- The NLRP3 inflammasome: molecular activation and regulation to therapeutics. *Nature Reviews Immunology* (2019). https://www.nature.com/articles/s41577-019-0165-0

## 6. Repository structure

- `README.md`: this Chinese abstract.
- `README.en.md`: English version aligned section by section with the Chinese README.
- `Topic.lean`: Lean 4 open statement stub (namespace `NobelDaily`; the theorem ends with `sorry`).
- `lakefile.toml`: Lake configuration; the default target and lean_lib are named `NobelDaily`.
- `lean-toolchain`: pinned toolchain `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore`: ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`, `/.lakebuild`.
- `CHANGELOG.md`: 0.1.0 initial entry (bilingual Chinese and English).

## 7. License

Content in this repository is provided under the Apache-2.0 license. The Lean stub and documentation are a formalization review skeleton; where other research is cited, the original papers listed in References take precedence.
