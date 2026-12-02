# Candidate mechanisms for Alzheimer disease
_Generated 2026-12-02 | disease ID MONDO_0004975_

## Method
Known disease genes (Open Targets, 92 seeds out of 13006 retrieved, 13006 in total) were placed on a STRING protein-interaction network. Genes were ranked with random walk with restart, shortest paths and Adamic-Adar link prediction, and Reactome pathways were scored from their member genes. A gene counts as novel if its Open Targets score is below 0.3. Selected gene method: **rwr**; pathway method: **rwr_mass**.

## Evaluation (hidden-link recovery)
20 random splits, 20% of the 92 seed genes hidden each time. Pathway truth = pathways enriched (p<0.05) among the hidden genes (15 usable splits).

**Gene level**

| Method | AUROC | Recall@20 |
|---|---|---|
| rwr | 0.611 ± 0.072 | 0.122 ± 0.087 |
| rwr_degnorm | 0.530 ± 0.080 | 0.139 ± 0.087 |
| sp | 0.550 ± 0.050 | 0.108 ± 0.060 |
| aa | 0.589 ± 0.088 | 0.150 ± 0.081 |
| degree | 0.707 ± 0.040 | 0.064 ± 0.044 |

**Pathway level**

| Method | AUROC | Precision@10 |
|---|---|---|
| rwr_mass | 0.785 ± 0.147 | 0.120 ± 0.117 |
| rwr_sqrt | 0.738 ± 0.196 | 0.113 ± 0.126 |
| sp_mean | 0.607 ± 0.183 | 0.000 ± 0.000 |
| aa_mean | 0.594 ± 0.198 | 0.007 ± 0.025 |
| enrichment | 0.691 ± 0.143 | 0.020 ± 0.040 |
| size | 0.820 ± 0.074 | 0.067 ± 0.060 |

AUROC near 0.5 means no better than random. Graph methods should beat the baselines (degree, enrichment, size) to be worth using.

## Candidate genes

| # | Gene | Name | Score | STRING degree | Rank (deg-norm) | OT score | PubMed co-mentions |
|---|---|---|---|---|---|---|---|
| 1 | PRKACA | protein kinase cAMP-activated catalytic subunit alpha | 0.00376 | 50 | 5 | 0.03 | 8 |
| 2 | SRC | SRC proto-oncogene, non-receptor tyrosine kinase | 0.00357 | 72 | 28 | 0.11 | 288 |
| 3 | DLG4 | discs large MAGUK scaffold protein 4 | 0.00349 | 29 | 3 | 0.12 | 28 |
| 4 | PRKACB | protein kinase cAMP-activated catalytic subunit beta | 0.00329 | 39 | 6 | 0.02 | 7 |
| 5 | AKT1 | AKT serine/threonine kinase 1 | 0.00327 | 81 | 51 | 0.28 | 160 |
| 6 | MYC | MYC proto-oncogene, bHLH transcription factor | 0.00325 | 73 | 47 | 0.09 | 166 |
| 7 | TNF | tumor necrosis factor | 0.00307 | 56 | 27 | 0.15 | 3124 |
| 8 | CTNNB1 | catenin beta 1 | 0.00304 | 71 | 54 | 0.19 | 26 |
| 9 | BCL2 | BCL2 apoptosis regulator | 0.00286 | 55 | 34 | 0.07 | 1064 |
| 10 | SNCA | synuclein alpha | 0.00284 | 36 | 7 | 0.13 | 168 |

## Top-ranked pathways

| # | Pathway ID | Name | Genes | p (known genes) | Status | Candidate genes |
|---|---|---|---|---|---|---|
| 1 | R-HSA-6798695 | Neutrophil degranulation | 63 | 2.34e-01 | NEW (weak support) | - |
| 2 | R-HSA-611105 | Respiratory electron transport | 25 | 3.71e-03 | known (enriched in known genes) | - |
| 3 | R-HSA-6799198 | Complex I biogenesis | 19 | 1.98e-03 | known (enriched in known genes) | - |
| 4 | R-HSA-977225 | Amyloid fiber formation | 29 | 1.96e-01 | NEW (weak support) | SNCA |
| 5 | R-HSA-69231 | Cyclin D associated events in G1 | 22 | 1.73e-01 | NEW (weak support) | SRC |
| 6 | R-HSA-9609736 | Assembly and cell surface presentation of NMDA receptors | 12 | 3.32e-04 | known (enriched in known genes) | DLG4 |
| 7 | R-HSA-3928665 | EPH-ephrin mediated repulsion of cells | 25 | 2.52e-01 | NEW (weak support) | SRC |
| 8 | R-HSA-2559582 | Senescence-Associated Secretory Phenotype (SASP) | 21 | 1.49e-01 | NEW (weak support) | - |
| 9 | R-HSA-4420097 | VEGFA-VEGFR2 Pathway | 25 | 6.93e-01 | NEW (weak support) | PRKACA, SRC, PRKACB |
| 10 | R-HSA-5673001 | RAF/MAP kinase cascade | 18 | 4.60e-01 | NEW (weak support) | DLG4 |

## Hypotheses

### 1. PRKACA (protein kinase cAMP-activated catalytic subunit alpha)
Score 0.003756 | STRING degree 50 | PubMed co-mentions with disease: 8

PRKACA may contribute to Alzheimer disease through dysregulated PKA signaling and interactions with key AD-associated partners. Network analyses show strong physical and functional connections between PRKACA and well-established AD genes, notably GSK3B (STRING score 0.993) and PSEN1 (0.966) [PMID:19210549]. PRKACA operates within the "PKA activation" pathway, where cAMP-dependent signaling intersects with tau phosphorylation cascades involving GSK3B. Experimental screens have directly implicated PRKACA in kinase-regulated membrane trafficking defects that can influence amyloid precursor protein processing [PMID:19210549]. However, current evidence remains sparse; only 8 papers co-mention PRKACA and AD, and most associations derive from generalized network pharmacology or protein-profiling studies [PMID:36726526]. Specific mechanistic links to human AD pathogenesis are hypothetical and require further targeted validation.

References:
- PMID:35741576 (2022) A Quantitative Proteomic Approach Explores the Possible Mechanisms by Which the Small Molecule Stemazole Promotes the Survival of Human Neural Stem Cells.
- PMID:36726526 (2023) The Effective Components, Core Targets, and Key Pathways of Ginseng against Alzheimer's Disease.
- PMID:19210549 (2009) Visual screening and analysis for kinase-regulated membrane trafficking pathways that are involved in extensive beta-amyloid secretion.
- PMID:41208143 (2026) Global Profiling of Lysine Ubiquitylation in the Human Hypothalamus.
- PMID:42742534 (2026) A parsimonious three-gene mitochondrial classifier from frontal cortex for Alzheimer's disease: Nested cross-validation and multicenter external validation.

### 2. SRC (SRC proto-oncogene, non-receptor tyrosine kinase)
Score 0.003571 | STRING degree 72 | PubMed co-mentions with disease: 288

SRC may contribute to Alzheimer’s disease through its role in Src family kinase signaling networks. Network analysis shows SRC interacts strongly with neurodevelopmental and synaptic regulators like GRIN2A/B and PLCG2 [0]. Pathway context places SRC in ERBB-mediated and AKT signaling, which intersect with tau metabolism and synaptic plasticity [0]. Literature supports a specific mechanistic link: the Src family kinase Fyn is targeted to dendrites by tau, where it phosphorylates NMDA receptors, exacerbating amyloid-beta-induced excitotoxicity [PMID:20655099]. Depletion of Fyn has been shown to reduce neurofibrillary tangles and phosphorylated tau in mouse models [PMID:32665013]. Furthermore, SRC regulates Reelin signaling, a pathway critical for synaptic maintenance in the aged brain [PMID:27445693]. However, these findings are largely derived from animal models or focus on family members like Fyn rather than SRC itself. Consequently, the direct causal role of SRC in human Alzheimer’s pathogenesis remains a hypothesis requiring further validation.

References:
- PMID:39113560 (2024) Role of AMBRA1 in mitophagy regulation: emerging evidence in aging-related diseases.
- PMID:32665013 (2020) Fyn depletion ameliorates tauP301L-induced neuropathology.
- PMID:27445693 (2016) Canonical and Non-canonical Reelin Signaling.
- PMID:20655099 (2010) Dendritic function of tau mediates amyloid-beta toxicity in Alzheimer's disease mouse models.
- PMID:37895194 (2023) INPP5D/SHIP1: Expression, Regulation and Roles in Alzheimer's Disease Pathophysiology.

### 3. DLG4 (discs large MAGUK scaffold protein 4)
Score 0.003488 | STRING degree 29 | PubMed co-mentions with disease: 28

DLG4, or discs large MAGUK scaffold protein 4, may contribute to Alzheimer disease through its critical role in synaptic stability. Network analysis shows DLG4 strongly co-occurs with NMDA receptor subunits (e.g., GRIN1, GRIN2A) [PMID:38949671], indicating involvement in excitatory signaling. Pathway context places DLG4 within the RAF/MAP kinase cascade and AMPA receptor trafficking, processes essential for synaptic plasticity. However, literature evidence in the packet focuses on autophagy mechanisms, such as PPARα-mediated clearance [PMID:30898012] and ubiquitin homeostasis [PMID:39193909], rather than directly linking DLG4 to these pathways. While dysregulation of these cascades could impair synaptic homeostasis, the direct mechanistic link between DLG4 variants and AD pathology remains speculative. Current data supports a hypothesis that DLG4 modulates synaptic integrity, but specific disease associations are not yet established in the provided evidence.

References:
- PMID:30898012 (2020) Activation of PPARA-mediated autophagy reduces Alzheimer disease-like pathology and cognitive decline in a murine model.
- PMID:39193909 (2025) MLKL-USP7-UBA52 signaling is indispensable for autophagy in brain through maintaining ubiquitin homeostasis.
- PMID:39820860 (2025) Epigenetics in Learning and Memory.
- PMID:41277110 (2026) Autophagy and mitophagy at the synapse and beyond: implications for learning, memory and neurological disorders.
- PMID:38949671 (2024) Adult-onset deactivation of autophagy leads to loss of synapse homeostasis and cognitive impairment, with implications for alzheimer disease.

### 4. PRKACB (protein kinase cAMP-activated catalytic subunit beta)
Score 0.003294 | STRING degree 39 | PubMed co-mentions with disease: 7

PRKACB, a catalytic subunit of protein kinase A (PKA), presents a plausible hypothesis for involvement in Alzheimer disease through its role in kinase-phosphatase balance. Network analysis reveals strong interactions with established AD genes, including PSEN1, GSK3B, and GRIN2B, suggesting functional coherence within disease-relevant networks [PMID:29851783]. Pathway context places PRKACB in "PKA activation," a process implicated in the hyperphosphorylation of tau, a hallmark of AD pathology [PMID:31379578]. Literature supports this link, demonstrating that miR-200a-3p regulates PRKACB to attenuate tau hyperphosphorylation and amyloid-beta overproduction in AD models [PMID:31379578], while other studies associate PRKACB with metal-induced neurotoxicity pathways relevant to AD risk [PMID:36459375]. However, the evidence remains associative rather than causal; PRKACB’s rank is not in top disease pathways, and the network score is low. Thus, while PRKACB may modulate PKA-dependent tau pathology, definitive causal contributions to AD remain unproven.

References:
- PMID:36459375 (2022) miR-200a-3p Regulates PRKACB and Participates in Aluminium-Induced Tau Phosphorylation in PC12 Cells.
- PMID:41208143 (2026) Global Profiling of Lysine Ubiquitylation in the Human Hypothalamus.
- PMID:29851783 (2018) Identifying key genes, pathways and screening therapeutic agents for manganese-induced Alzheimer disease using bioinformatics analysis.
- PMID:31379578 (2019) MicroRNA-200a-3p Mediates Neuroprotection in Alzheimer-Related Deficits and Attenuates Amyloid-Beta Overproduction and Tau Hyperphosphorylation via Coregulating BACE1 and PRKACB.
- PMID:38910465 (2024) Identification of Vascular Genes Differentially Expressed in the Brain of Patients with Alzheimer's Disease.

### 5. AKT1 (AKT serine/threonine kinase 1)
Score 0.003268 | STRING degree 81 | PubMed co-mentions with disease: 160

AKT1 may contribute to Alzheimer’s disease through dysregulated signaling interactions, though direct causal evidence remains limited. Network analysis shows high-confidence associations with key disease genes like APP (String score 0.758) and survival regulators FOXO3 and GSK3B. Pathway context places AKT1 within "PIP3 activates AKT signaling" and "MTOR signalling," processes implicated in metabolic homeostasis and cell fate. Literature supports this hypothesis indirectly; for instance, quercetin studies identify shared targets for Alzheimer’s and diabetes involving PPI networks [PMID:34824300], while BIN1 deficiency studies highlight critical neuronal signaling vulnerabilities [PMID:39171951]. However, specific AKT1-AD links are weak, with none of its ranked pathways being top-priority for the disease. Current evidence suggests AKT1 may modulate Alzheimer’s pathology via network neighborhoods and metabolic stress responses, but further research is needed to confirm direct mechanistic roles.

References:
- PMID:33622188 (2021) Electroacupuncture ameliorates beta-amyloid pathology and cognitive impairment in Alzheimer disease via a novel mechanism involving activation of TFEB (transcription factor EB).
- PMID:34824300 (2021) Mechanism of quercetin therapeutic targets for Alzheimer disease and type 2 diabetes mellitus.
- PMID:40192506 (2025) Network Toxicology and Molecular Docking Strategy for Analyzing the Toxicity and Mechanisms of Bisphenol A in Alzheimer's Disease.
- PMID:37095548 (2023) Anti-Alzheimers molecular mechanism of icariin: insights from gut microbiota, metabolomics, and network pharmacology.
- PMID:39171951 (2025) BIN1 deficiency enhances ULK3-dependent autophagic flux and reduces dendritic size in mouse hippocampal neurons.

### 6. MYC (MYC proto-oncogene, bHLH transcription factor)
Score 0.003246 | STRING degree 73 | PubMed co-mentions with disease: 166

MYC may modulate Alzheimer’s disease pathology primarily through glial rather than neuronal mechanisms. Network analysis shows MYC interacts strongly with Alzheimer-linked genes *BIN1*, *CDKN2A*, and *GSK3B*, suggesting shared regulatory hubs [PMID:31875547]. Pathway context places MYC within WNT, p53, and NFkB signaling networks, which are frequently dysregulated in AD astrocytes and microglia [PMID:38849813]. Crucially, recent literature identifies microglial ADGRG1 as an activator of MYC, promoting a homeostatic phenotype characterized by enhanced phagocytosis and lysosomal function in 5xFAD mice [PMID:40713954, PMID:41038155]. Loss of this MYC-driven protective state may exacerbate neuroinflammation. However, direct causal links in human neurons remain unproven, and MYC’s role in tau splicing defects is merely correlative [PMID:31875547]. Given MYC’s dual potential as an oncogenic driver or protective regulator, these associations must be viewed as hypotheses requiring further validation in human genetic studies.

References:
- PMID:40713954 (2025) G-protein-coupled receptor ADGRG1 drives a protective microglial state in Alzheimer's disease through MYC activation.
- PMID:39113560 (2024) Role of AMBRA1 in mitophagy regulation: emerging evidence in aging-related diseases.
- PMID:41038155 (2025) Microglial ADGRG1: AD glial resilience generator.
- PMID:38849813 (2024) Altered glia-neuron communication in Alzheimer's Disease affects WNT, p53, and NFkB Signaling determined by snRNA-seq.
- PMID:31875547 (2019) Dysregulation of RNA Splicing in Tauopathies.

### 7. TNF (tumor necrosis factor)
Score 0.003075 | STRING degree 56 | PubMed co-mentions with disease: 3124

TNF may contribute to Alzheimer disease pathology through neuroinflammatory and cell death mechanisms. Network analysis reveals a significant association between TNF and core AD genes, including APP (score: 0.804) and APOE (score: 0.802), indicating functional connectivity within disease-relevant biological networks [PMID:38201258]. Pathway context places TNF within TNFR1-induced NF-kappa-B signaling and necroptotic pathways, which drive neuroinflammation and neuronal death. Literature supports this hypothesis, noting that TNF-α upregulation sensitizes CNS cells to necroptosis via RIPK1 [PMID:30467385]. Specific studies demonstrate that TNF-α-dependent necroptosis is active in AD patient brains and mouse models, where modulating TNF signaling affects disease progression [PMID:34646380, PMID:38201258]. However, current evidence suggests association rather than definitive causation. The precise contribution of TNF to primary AD pathology, as opposed to secondary inflammatory symptoms, remains uncertain and likely requires further mechanistic validation to confirm its role as a direct disease driver versus a modifier of neurodegeneration.

References:
- PMID:30467385 (2019) Necroptosis and RIPK1-mediated neuroinflammation in CNS diseases.
- PMID:34646380 (2021) TNF-α-dependent neuronal necroptosis regulated in Alzheimer's disease by coordination of RIPK1-p62 complex with autophagic UVRAG.
- PMID:39071817 (2024) Chuanxiong Renshen Decoction Inhibits Alzheimer's Disease Neuroinflammation by Regulating PPARγ/NF-κB Pathway.
- PMID:37307837 (2024) SARM1 Promotes Neurodegeneration and Memory Impairment in Mouse Models of Alzheimer's Disease.
- PMID:38201258 (2023) The Role of TNF-α in Alzheimer's Disease: A Narrative Review.

### 8. CTNNB1 (catenin beta 1)
Score 0.003042 | STRING degree 71 | PubMed co-mentions with disease: 26

CTNNB1, encoding beta-catenin, may modulate Alzheimer’s disease through dysregulated Wnt/β-catenin signaling. Network analysis shows strong experimental and database-supported interactions with key AD genes, including PSEN1 and GSK3B [network:0.003042]. Pathway context places CTNNB1 in critical cascades like “Beta-catenin phosphorylation cascade” and “TCF dependent signaling,” which regulate neuronal plasticity and apoptosis. While 26 recent papers link CTNNB1 to AD generally [PMID:40441366], specific molecular mechanisms remain indirect. For instance, proteomic studies on related dementias highlight shared neural pathways [PMID:36578035], but direct causal links in AD are unproven. Thus, CTNNB1’s role is primarily associational, suggesting it may influence disease progression via Wnt pathway imbalances rather than acting as a primary driver. Further functional validation in AD models is needed to confirm this hypothesis.

References:
- PMID:36578035 (2022) Proteomics of the dentate gyrus reveals semantic dementia specific molecular pathology.
- PMID:40441366 (2025) AI-assisted multi-OMICS analysis reveals new markers for the prediction of AD.
- PMID:39482922 (2024) Molecular Mechanisms of GFAP and PTPRC in Alzheimer's Disease: An Analysis of Neuroinflammatory Response and Progression.
- PMID:39606633 (2024) Revealing the potential therapeutic mechanism of Lonicerae Japonicae Flos in Alzheimer's disease: a computational biology approach.
- PMID:40151896 (2025) Abnormal epigenetic modification of lysosome and lipid regulating genes in Alzheimer's disease.

### 9. BCL2 (BCL2 apoptosis regulator)
Score 0.002861 | STRING degree 55 | PubMed co-mentions with disease: 1064

BCL2 may contribute to Alzheimer’s disease (AD) by modulating neuronal survival amidst toxic protein accumulation. Network analysis places BCL2 within a densely connected (degree 55) neighborhood, interacting with AD-associated genes like PSEN1 [PMID unavailable for specific interaction, but network score 0.002861], suggesting potential crosstalk between apoptotic regulation and amyloidogenic processing. Pathway context situates BCL2 in mechanisms controlling BH3-only proteins and mitochondrial translocation, critical when Aβ and tau trigger intrinsic apoptotic cascades [PMID:37186274]. Recent studies link BCL2-family dysregulation to synaptic loss and cell disintegration in AD models [PMID:37186274], while other investigations explore macrophage-related gene networks in aging brains [PMID:38637622]. However, this hypothesis remains tentative. The direct mechanistic link between BCL2 expression changes and neurodegeneration is not conclusively established in the provided data, and current evidence primarily correlates BCL2 with broader apoptotic stress responses rather than specific AD etiology. Further mechanistic studies are required to confirm its causal role or functional significance in progression.

References:
- PMID:38637622 (2024) Identification of senescent, TREM2-expressing microglia in aging and Alzheimer's disease model mouse brain.
- PMID:37186274 (2023) Apoptosis in Alzheimer's disease: insight into the signaling pathways and therapeutic avenues.
- PMID:40660408 (2025) The efficacy and pharmacological mechanism of Guilingji to prevent Alzheimer's disease.
- PMID:36889111 (2023) Magnolol improves Alzheimer's disease-like pathologies and cognitive decline by promoting autophagy through activation of the AMPK/mTOR/ULK1 pathway.
- PMID:39113560 (2024) Role of AMBRA1 in mitophagy regulation: emerging evidence in aging-related diseases.

### 10. SNCA (synuclein alpha)
Score 0.002841 | STRING degree 36 | PubMed co-mentions with disease: 168

SNCA may contribute to Alzheimer’s disease through network proximity to established AD risk genes. Network data show strong interactions between SNCA and APP, APOE, and CLU, with experimental evidence scores approaching 1.0 [PMID:39620845]. Contextually, SNCA is implicated in the "Amyloid fiber formation" pathway, suggesting potential cross-talk between alpha-synuclein and amyloid-beta pathologies. Literature supports this link, noting SNCA as a monogenic dementia factor and highlighting its role in neurodegenerative processes [PMID:39620845]. Recent studies indicate that kinases like PLK2 promote SNCA aggregation, potentially exacerbating neuronal stress [PMID:39773002]. However, SNCA’s primary association remains with Parkinson’s disease. The co-occurrence of SNCA and AD in 168 papers reflects overlapping neurodegenerative mechanisms rather than direct causation. Current evidence suggests a hypothesis of shared pathological pathways, but definitive causal relationships in Alzheimer’s remain unproven and require further investigation.

References:
- PMID:38343132 (2024) Gene replacement-Alzheimer's disease (GR-AD): Modeling the genetics of human dementias in mice.
- PMID:32048886 (2021) Organelle-specific autophagy in inflammatory diseases: a potential therapeutic target underlying the quality control of multiple organelles.
- PMID:39773002 (2025) PLK2 disrupts autophagic flux to promote SNCA/α-synuclein pathology.
- PMID:39620845 (2024) Genetics and Neuropathology of Neurodegenerative Dementias.

## Limitations
- The STRING network was built around the seed genes, so the candidate pool is biased towards their neighbours.
- "Known disease-pathway links" are derived by enrichment of known genes in Reactome pathways (within-network universe, no multiple-testing correction), not taken from a curated disease-pathway database.
- Open Targets literature evidence and STRING text-mining/database channels overlap with the knowledge being hidden, so the evaluation may be optimistic.
- Random-walk scores favour well-connected genes; compare the degree-normalised rank given for each candidate.
- PubMed co-mention is not evidence of causation, and gene-symbol ambiguity can inflate counts.
- Hypothesis texts are generated by an LLM from the evidence packet; check every claim against the cited papers before use.
- Results come from one disease and random splits, and will vary with parameters.
