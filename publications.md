---
layout: page
title: publications
permalink: /publications/
full-width: true
---
<br>

<div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start; margin-bottom: 3rem; padding-bottom: 3rem; border-bottom: 1px solid #e0e0e0;">

  <div style="flex: 1 1 250px;">
    <strong style="font-weight: 700;">
      <a href="https://www.biorxiv.org/content/10.64898/2026.05.08.722747v1.full" target="_blank" rel="noopener noreferrer">
        Heterogeneous reconstruction algorithms for cryoEM achieve limited particle classification accuracy on real benchmark datasets
      </a>
    </strong>
    <div style="margin-top: 0.5rem;">
      Laurel F. Kinman, Andrew V. Grassetti, Maria V. Carreira, Joseph H. Davis
    </div>
  </div>

  <!-- Right Column: Abstract -->
  <div style="flex: 2 1 320px;">
    <p style="margin-top: 0;">
      The emergence of single-particle cryoEM as a powerful method for structure determination has in large part been fueled by its ability to resolve both single static structures and complex conformational landscapes. Indeed, modern approaches to the heterogeneous reconstruction task can resolve 100s-1,000s of different maps from a single cryoEM dataset. How accurate these algorithms are, however, has proven difficult to rigorously assess, due to a lack of suitable benchmark datasets containing both realistic noise features and ground-truth labels. To address this obstacle, we recently developed a series of benchmark datasets that leverage the targeting power of Cas9 and the programmable heterogeneity of DNA to newly offer access to ground-truth per-particle structural labels in real data. Here, we challenged two popular heterogeneous reconstruction algorithms with mixed particle stacks resampled in silico from these datasets, finding that existing approaches resolve the encoded heterogeneity with limited accuracy. In particular, in realistic particle stacks with complex, multi-scale, and multi-axis heterogeneity, we observed that reconstruction of encoded heterogeneity depended strongly on the application of prior information about where heterogeneity was expected, and that individual particle assignments were made with significant error even when the correct structural states were reconstructed. Both molecular breathing motions and data collection features, such as defocus and projection angle, contributed to the observed particle assignment error. These results highlight important shortcomings of existing heterogeneous reconstruction methods and suggest new avenues for method development in both data collection strategies and in heterogeneous classification and reconstruction algorithms.
    </p>
  </div>

</div>


<div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start; margin-bottom: 3rem; padding-bottom: 3rem; border-bottom: 1px solid #e0e0e0;">

  <div style="flex: 1 1 250px;">
    <strong style="font-weight: 700;">
      <a href="https://www.biorxiv.org/content/10.64898/2026.05.04.721978v1.full" target="_blank" rel="noopener noreferrer">
        Engineered Cas9 complexes establish an experimentally grounded benchmark for heterogeneous cryoEM reconstruction methods
      </a>
    </strong>
    <div style="margin-top: 0.5rem;">
      Andrew V. Grassetti, Laurel F. Kinman, Joseph H. Davis
    </div>
  </div>

  <!-- Right Column: Abstract -->
  <div style="flex: 2 1 320px;">
    <p style="margin-top: 0;">
      Single-particle cryoEM is increasingly used to resolve conformational and compositional ensembles, yet objective evaluation of heterogeneous reconstruction methods remains limited by the scarcity of experimental benchmarks with per-particle ground-truth labels. Indeed, many widely used experimental”benchmark” datasets necessarily validate observed states retrospectively while purely synthetic datasets provide ground-truth labels but typically fail to capture experimentally realistic complexities including confounding structural heterogeneity, imaging noise, contaminants, and orientation biases, which dominate real-world analyses. Here we develop an experimentally grounded benchmark dataset for heterogeneous reconstruction using catalytically inactive Streptococcus pyogenes Cas9 bound to a constant sgRNA and to target DNA duplexes engineered to carry extensions of defined length. We assembled, purified, vitrified, and imaged thirteen complexes independently, such that the dataset-of-origin provides an unambiguous label for each particle’s encoded state while preserving the full experimental complexity of cryoEM data. Independent refinements of the pure datasets recover the engineered DNA-extension signal and define a simple quantitative readout, DNA-extension occupancy, that increases monotonically with designed extension length. The same reconstructions also reveal substantial non-encoded conformational variability within the Cas9 core, showing that this benchmark embeds a known structural signal within broader structural heterogeneity that methods must confront in practice. To separate these axes of variation, we used systematic deep classification to generate curated particle subsets depleted of selected domain motions while retaining the encoded labels. We further provide pooled particle stacks with standardized per-particle poses in a common reference frame and a lightweight framework for in silico particle pooling to generate challenge datasets with user-defined ground-truth distributions of encoded and non-encoded structural heterogeneity. Together, this resource supports robust benchmarking of heterogeneous reconstruction algorithms and provides a biochemically tractable model system for evaluating entire cryoEM pipelines, including alternative data-collection and preprocessing approaches, under experimentally realistic conditions.
    </p>
  </div>

</div>


<div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start; margin-bottom: 3rem; padding-bottom: 3rem; border-bottom: 1px solid #e0e0e0;">

  <div style="flex: 1 1 250px;">
    <strong style="font-weight: 700;">
      <a href="https://www.sciencedirect.com/science/article/pii/S0969212625000577?via%3Dihub" target="_blank" rel="noopener noreferrer">
        Automated model-free analysis of cryo-EM volume ensembles with SIREn
      </a>
    </strong>
    <div style="margin-top: 0.5rem;">
      Laurel F. Kinman, Maria V. Carreira, Barrett M. Powell, Joseph H. Davis
    </div>
  </div>

  <!-- Right Column: Abstract -->
  <div style="flex: 2 1 320px;">
    <p style="margin-top: 0;">
      Cryogenic electron microscopy (cryo-EM) has the potential to capture snapshots of proteins in motion and generate hypotheses linking conformational states to biological function. This potential has been increasingly realized by the advent of machine learning models that allow 100s-1,000s of 3D density maps to be generated from a single dataset. How to identify distinct structural states within these volume ensembles and quantify their relative occupancies remain open questions. Here, we present an approach to inferring variable regions directly from a volume ensemble based on the statistical co-occupancy of voxels, as well as a 3D convolutional neural network that predicts binarization thresholds for volumes in an unbiased and automated manner. We show that these tools recapitulate known heterogeneity in a variety of simulated and real cryo-EM datasets and highlight how integrating these tools with existing data processing pipelines enables improved particle curation.
    </p>
  </div>

</div>


<div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start; margin-bottom: 3rem; padding-bottom: 3rem; border-bottom: 1px solid #e0e0e0;">

  <div style="flex: 1 1 250px;">
    <strong style="font-weight: 700;">
      <a href="https://www.nature.com/articles/s41467-023-43145-x" target="_blank" rel="noopener noreferrer">
        A closed translocation channel in the substrate-free AAA+ ClpXP protease diminishes rogue degradation
      </a>
    </strong>
    <div style="margin-top: 0.5rem;">
      Alireza Ghanbarpour, Steven E. Cohen, Xue Fei, Laurel F. Kinman, Tristan A. Bell, Jia Jia Zhang, Tania A. Baker, Joseph H. Davis, Robert T. Sauer
    </div>
  </div>

  <!-- Right Column: Abstract -->
  <div style="flex: 2 1 320px;">
    <p style="margin-top: 0;">
      AAA+ proteases degrade intracellular proteins in a highly specific manner. E. coli ClpXP, for example, relies on a C-terminal ssrA tag or other terminal degron sequences to recognize proteins, which are then unfolded by ClpX and subsequently translocated through its axial channel and into the degradation chamber of ClpP for proteolysis. Prior cryo-EM structures reveal that the ssrA tag initially binds to a ClpX conformation in which the axial channel is closed by a pore-2 loop. Here, we show that substrate-free ClpXP has a nearly identical closed-channel conformation. We destabilize this closed-channel conformation by deleting residues from the ClpX pore-2 loop. Strikingly, open-channel ClpXP variants degrade non-native proteins lacking degrons faster than the parental enzymes in vitro but degraded GFP-ssrA more slowly. When expressed in E. coli, these open channel variants behave similarly to the wild-type enzyme in assays of filamentation and phage-Mu plating but resulted in reduced growth phenotypes at elevated temperatures or when cells were exposed to sub-lethal antibiotic concentrations. Thus, channel closure is an important determinant of ClpXP degradation specificity.
    </p>
  </div>

</div>


<div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start; margin-bottom: 3rem; padding-bottom: 3rem; border-bottom: 1px solid #e0e0e0;">

  <div style="flex: 1 1 250px;">
    <strong style="font-weight: 700;">
      <a href="https://www.nature.com/articles/s41594-023-01078-5" target="_blank" rel="noopener noreferrer">
        KsgA facilitates ribosomal small subunit maturation by proofreading a key structural lesion
      </a>
    </strong>
    <div style="margin-top: 0.5rem;">
      Jingyu Sun, Laurel F. Kinman, Dushyant Jahagirdar, Joaquin Ortega, Joseph H. Davis 
    </div>
  </div>

  <!-- Right Column: Abstract -->
  <div style="flex: 2 1 320px;">
    <p style="margin-top: 0;">
      Ribosome assembly is orchestrated by many assembly factors, including ribosomal RNA methyltransferases, whose precise role is poorly understood. Here, we leverage the power of cryo-EM and machine learning to discover that the E. coli methyltransferase KsgA performs a ‘proofreading’ function in the assembly of the small ribosomal subunit by recognizing and partially disassembling particles that have matured but are not competent for translation. We propose that this activity allows inactive particles an opportunity to reassemble into an active state, thereby increasing overall assembly fidelity. Detailed structural quantifications in our datasets additionally enabled the expansion of the Nomura assembly map to highlight rRNA helix and r-protein interdependencies, detailing how the binding and docking of these elements are tightly coupled. These results have wide-ranging implications for our understanding of the quality-control mechanisms governing ribosome biogenesis and showcase the power of heterogeneity analysis in cryo-EM to unveil functionally relevant information in biological systems.
    </p>
  </div>

</div>


<div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start; margin-bottom: 3rem; padding-bottom: 3rem; border-bottom: 1px solid #e0e0e0;">

  <div style="flex: 1 1 250px;">
    <strong style="font-weight: 700;">
      <a href="https://www.nature.com/articles/s41596-022-00763-x" target="_blank" rel="noopener noreferrer">
        Uncovering structural ensembles from single-particle cryo-EM data using cryoDRGN
      </a>
    </strong>
    <div style="margin-top: 0.5rem;">
      Laurel F. Kinman, Barrett M. Powell, Ellen D. Zhong, Bonnie Berger, Joseph H. Davis
    </div>
  </div>

  <!-- Right Column: Abstract -->
  <div style="flex: 2 1 320px;">
    <p style="margin-top: 0;">
      Single-particle cryogenic electron microscopy (cryo-EM) has emerged as a powerful technique to visualize the structural landscape sampled by a protein complex. However, algorithmic and computational bottlenecks in analyzing heterogeneous cryo-EM datasets have prevented the full realization of this potential. CryoDRGN is a machine learning system for heterogeneous cryo-EM reconstruction of proteins and protein complexes from single-particle cryo-EM data. Central to this approach is a deep generative model for heterogeneous cryo-EM density maps, which we empirically find is effective in modeling both discrete and continuous forms of structural variability. Once trained, cryoDRGN is capable of generating an arbitrary number of 3D density maps, and thus interpreting the resulting ensemble is a challenge. Here, we showcase interactive and automated processing approaches for analyzing cryoDRGN results. Specifically, we detail a step-by-step protocol for the analysis of an existing assembling 50S ribosome dataset, including preparation of inputs, network training and visualization of the resulting ensemble of density maps. Additionally, we describe and implement methods to comprehensively analyze and interpret the distribution of volumes with the assistance of an associated atomic model. This protocol is appropriate for structural biologists familiar with processing single-particle cryo-EM datasets and with moderate experience navigating Python and Jupyter notebooks. It requires 3–4 days to complete. CryoDRGN is open source software that is freely available.
    </p>
  </div>

</div>










 
