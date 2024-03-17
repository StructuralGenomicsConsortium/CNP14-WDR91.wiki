### Starting Point

As described on the Origins page, the starting point was the work behind [this 2023 paper](https://pubs.acs.org/doi/abs/10.1021/acs.jmedchem.3c01471). The aim was to understand the data, design new binders and (through purchase, synthesis, modelling and testing) identify a chemical probe for WDR91, which would allow us to understand the protein and hence assess the suitability of this target for therapeutic applications such as antiviral medicines.

### Round 1 of SAR Guided Synthesis/Purchase

In February 2022, [the SPR data on the initial set of 243 compounds](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/blob/main/File%20Diary/2023/March%202023/Binding%20list%20and%20new%20analogues.xlsx) was examined and [a plan was made](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/blob/main/File%20Diary/2023/March%202023/Analog%20selection%20v1.pptx) to evaluate commercially-available analogs of the most promising compounds. The structure of the molecule in the crystal structure is shown below, along with some targets for exploration. It was known at the time that a covalent variant with a quinoline-based arylamide in the southwest was found to bind to a cysteine, and there was another cysteine available at the other end of the binding pocket.

<img width="1016" alt="Screenshot 2023-12-22 at 09 38 10" src="https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/assets/4386101/0f1fd8b9-099f-4e23-a6f0-61c5451309b8">

SPR binding data were obtained for these additional compounds [1st Purchased SPR.pptx](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/files/13757880/1st.purchase.May.2023.pptx)
 and, in combination with the original data, provided a number of instructive [matched pairs](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/files/13349087/matching.pairs.pptx). A summary of SAR at this stage is shown below.
![SAR](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/assets/105892699/4e2c8d87-429b-4b42-889d-a5b485bd43da)

### Round 2 of SAR Guided Synthesis

During Oct-Dec 2023, @KangpingL synthesised a new set of molecules for evaluation in the SPR assay and shipped these to Toronto in Dec 2023 for evaluation in the SPR assay. [Slides for targets](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/files/13872931/Dec.2023.shipments.1.pptx) Compounds in red square are add-ons after FEP studies(see section Computational Modelling).


![page 1](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/assets/105892699/5034e275-fadb-40cb-afbe-672dd79aad39)
![page 2](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/assets/105892699/7a817c5a-c417-4b33-937b-5bcaec9d3a16)


### Computational Modelling

To understand the binding data and provide better rationale for compound design, @Mohamadshahir15 [deleted and re-docked the original ligand from the crystal structure](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/issues/3) to verify the approach and then started to analyse the matched pairs, [starting with a pair differing in one of the para-aromatic substituents](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/issues/4). Another contributor @sherifelsabbagh also [re-docked the original](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/issues/7).

It seems the central phenyl is situated in a [hydrophobic pocket](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/issues/6#issuecomment-1975770324) and is [not easily altered](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/issues/6#issuecomment-1975770388). The role of the terminal hydroxyl group of the original compound is not yet clear, e.g. [here](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/issues/6#issuecomment-1975798391). 

Compounds with very similar predicted binding poses have quite different experimental binding energies, e.g. [here](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/issues/6#issuecomment-1979539198). 

Separately, Prof. Matthieu Schapira and Dr. Conrad Simoben Veranso (UofT) conducted free energy perturbation (FEP) calculations first on the known actives and inactives to test the validity of the algorithm. The results showed that [the ranking of compounds by FEP aligns well with the experimental data](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/blob/main/File%20Diary/2023/Oct%202023/231031_FEP_WDR91_prelim.pptx). Subsequently, the set of molecules designed in December 2023 [were ranked](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/blob/main/File%20Diary/2023/Nov%202023/WDR91_predictions.pptx) and two showed comparable potency to the crystallised hit compound and 1 (a sulfone designed by @Santha-SGC) showed better potency.

![predictions](https://github.com/StructuralGenomicsConsortium/CNP14-WDR91/assets/105892699/508cd00e-57af-47f2-9313-ca0845b4eb6c)

At the time of writing (Dec 2023) we are waiting on the SPR data for these compounds.