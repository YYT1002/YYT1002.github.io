---
layout: academic
permalink: /research/
title: "Research"
subtitle: "Interpretable AI for cancer vaccines, immune recognition and multimodal biology across scales."
---

My future research programme uses interpretable AI to address two connected biological problems: understanding immune recognition to inform cancer immunotherapy and vaccine development, and building an integrated understanding of cells in the context of tissues, organs and individuals. The directions below describe the programme I aim to develop.

## Cancer vaccine design and TCR–pMHC recognition

The central translational focus is therapeutic cancer vaccine development. I aim to connect the selection of tumour-derived neoantigen peptides with antigen presentation by major histocompatibility complex (MHC) molecules and recognition of peptide–MHC (pMHC) complexes by T-cell receptors (TCRs).

Planned questions include how TCR sequence diversity relates to antigen specificity, how the three-dimensional structures of TCRs, peptides and MHC molecules shape their interactions, and how TCR–pMHC complex structures can help explain molecular recognition. A further goal is to connect these molecular observations with immune receptor repertoires and cellular responses.

On the AI side, I plan to investigate protein language models for TCR and peptide sequence representation, and deep geometric learning and structure prediction for peptide–MHC and TCR–pMHC complexes. Sequence models would support the analysis of immune receptor diversity and candidate binding specificity; structural models would provide hypotheses about molecular interfaces and contacts that may explain recognition.

For peptide and neoantigen discovery, I aim to combine tumour sequence and expression data with predictions of antigen presentation and TCR recognition. Interpretable, uncertainty-aware models would help rank candidates for cancer vaccine research and identify the sequence residues, structural features and cellular context contributing to each prediction.

The aim is to support the prioritisation of candidate neoantigens and vaccine targets for experimental investigation. Assessing antigen presentation, TCR recognition and downstream cellular responses as connected questions would help frame testable hypotheses for cancer immunotherapy.

## An integrated understanding of cells

I aim to understand how gene regulation, molecular state, metabolism and cellular morphology together describe a cell's identity and behaviour. This requires connecting measurements that capture different aspects of the same biological process.

The planned scope includes single-cell RNA sequencing (RNA-seq) for gene expression, ATAC-seq for chromatin accessibility, and CITE-seq for joint measurements of transcripts and surface proteins. Metabolic and metabolomic measurements, cell images and immune receptor sequences would add complementary information about cellular function and diversity.

I also plan to integrate biological knowledge and text: descriptions of gene regulatory mechanisms, metabolic processes and cell states, alongside clinical narratives and other patient information where available. The objective is to relate quantitative measurements to biological meaning and disease context.

Multimodal representation learning and generative AI would provide a framework for aligning these measurements and descriptions. I aim to investigate models that represent cellular identity and state, infer regulatory and metabolic relationships, and generate hypotheses about how cells change during differentiation, disease or experimental perturbation. Single-cell foundation models are one methodological direction I plan to explore, with evaluation grounded in biological questions and experimental evidence.

## From cells to tissues, organs and individuals

Spatial transcriptomics and histology are important parts of this future direction. I aim to link molecular and cellular measurements with cell location, tissue architecture and interactions between neighbouring cells, then investigate how these local processes relate to organ function and an individual's disease.

This multiscale view would connect mechanisms within cells with tissue organisation, organ-level changes and clinical phenotypes. A key objective is to identify explanations for differences between individuals that can be examined through experiments and clinical collaboration.

I plan to explore graph-based models of cell–cell relationships, spatial models that combine molecular profiles with tissue images, and multimodal models that connect these representations with clinical information. A central challenge is to preserve interpretable links between molecular mechanisms, cellular interactions and patient-level observations as the scale of modelling changes.

## Immune digital twins, virtual cells and agentic AI

A long-term direction is to develop immune digital twins and virtual cell models that connect multimodal measurements of immune cells with molecular recognition and cellular responses. I aim to explore models of how immune cell states change following antigen exposure, regulatory perturbations or changes in the tissue environment. Where suitable data are available, digital twins could be linked to a particular biological state or individual and revised as additional observations become available.

Multi-agent and agentic AI would provide a framework for coordinating specialist models, scientific tools and biological evidence. Planned roles include curating and analysing single-cell data, retrieving relevant knowledge, interpreting TCR sequences, calling peptide–MHC and TCR–pMHC structure prediction tools, and comparing candidate peptides and neoantigens. These agents would organise the analysis and reasoning; predictive cell and molecular models would provide the biological representations and response hypotheses.

The aim is to connect immune cell modelling with TCR–pMHC recognition and cancer vaccine design in an iterative workflow. Agents could help identify disagreements between models, track uncertainty and evidence, propose informative experiments, and incorporate experimental results into subsequent analyses. Computational hypotheses and candidate rankings would be assessed through biological validation as the programme develops.

## Disease mechanisms and translation

Cancer immunotherapy and cancer vaccines are the primary focus. The broader programme would also address infectious diseases, including influenza and COVID-19, and autoimmune diseases. I am interested in how immune recognition, cell differentiation, gene regulation and metabolism contribute to protective responses, immune dysfunction and variation in disease course.

The long-term goal is to connect computational hypotheses with experimental validation and, through clinical collaboration, explore their relevance to patient stratification, vaccine design and treatment response.

## Interpretable AI linked to experimental validation

Across these directions, I aim to develop models whose predictions can be related to specific sequence residues, molecular contacts, genes, pathways and tissue features. Manifold learning, deep geometric learning, multimodal integration and scalable algorithms would support this work. Model evaluation would examine generalisation across biological settings, uncertainty in predictions and agreement with experimental observations.

An important objective is to use model explanations to identify informative experiments, refine candidate vaccine targets and improve biological models as new evidence becomes available. This connects AI development with the biological questions and translational goals that motivate the programme.

## Foundations in previous work

My published work provides methodological and biological foundations for this future programme. It includes [FeatureMAP for feature-preserving analysis of single-cell data](https://doi.org/10.1038/s43588-026-00970-6), [hypergraph-based gene regulatory network inference](https://doi.org/10.1016/j.crmeth.2025.101026), and [UMAP for analysing transcriptomic heterogeneity](https://doi.org/10.1016/j.celrep.2021.109442), alongside contributions to collaborative immunology studies. The [Publications page]({{ '/publications/' | relative_url }}) contains the publication record.
