Welcome to the gluex_root_analysis wiki!
This is a documentation for usage of the DSelector and gluex_root_analysis, along with examples of analysis code.
The original LaTeX source is kept on [Overleaf](https://www.overleaf.com/project/5ca37385d3a0d471b3c1a430), authored by [Alexander Austregesilo](https://halldweb.jlab.org/doc-private/DocDB/ListBy?authorid=327),
[Sean Dobbs](https://halldweb.jlab.org/doc-private/DocDB/ListBy?authorid=289),
[Beni Zihlmann](https://halldweb.jlab.org/doc-private/DocDB/ListBy?authorid=168),
and others in the GlueX Collaboration.

For HOW-TO on downloading, building and enviroment setup, please check [GlueX wiki](https://halldweb.jlab.org/wiki/index.php/DSelector).
 
---**The GlueX Software Group**

***


## Table of Content
- [Home](Home)
- [Introduction](Introduction)
- [The DSelector class structure](Class_structure#the-dselector-class-structure)
  - [The Header File](Class_structure#the-header-file)
  - [How to Run the DSelector](Class_structure#how-to-run-the-dselector)
  - [The Wrapper concept](Class_structure#the-wrapper-concept)
  - [`Init(TTree *locTree)` Method](Class_structure#initttree-loctree-method)
    - [Histogram definitions](Class_structure#histogram-definitions)
  - [Analysis Actions](Class_structure#analysis-actions)
    - [Histogram Actions](Class_structure#histogram-actions)
    - [Cut Actions](Class_structure#cut-actions)
    - [Analyze Cut Actions](Class_structure#analyze-cut-actions)
    - [KinFit Comparison between different reactions](Class_structure#kinfit-comparison-between-different-reactions)
    - [Analysis Utilities](Class_structure#analysis-utilities)
  - [`Process(Long64_t locEntry)` Method](Class_structure#processlong64_t-locentry-method)
    - [Dealing with Combinatorics Background](Class_structure#dealing-with-combinatorics-background)
    - [Pre-sorting combos using Kinfit $\chi^2$](Class_structure#pre-sorting-combos-using-kinfit-chi2)
    - [Looping over combos in an event](Class_structure#looping-over-combos-in-an-event)
    - [Handling Accidental Beam Photon Contributions](Class_structure#handling-accidental-beam-photon-contributions)
    - [Histogram Filling with Uniqueness Tracking](Class_structure#histogram-filling-with-uniqueness-tracking)
    - [Kinematic Fit Quality](Class_structure#kinematic-fit-quality)
    - [Long-Lived Particles](Class_structure#long-lived-particles)
    - [Analyzing Thrown Information](Class_structure#analyzing-thrown-information)
  - [ROOT Tree Output](Class_structure#root-tree-output)
  - [DSelector Data Classes](data_classes#dselector-data-classes)
    - [Variable names prefixes and suffixes](#variable-names-prefixes-and-suffixes) 
    - [`DBeamParticle.h`](data_classes#dbeamparticleh)
    - [`DChargedTrackHypothesis.h`](data_classes#dchargedtrackhypothesish)
    - [`DNeutralParticleHypothesis.h`](data_classes#dneutralparticlehypothesish)
    - [`DParticleCombo.h`](data_classes#dparticlecomboh)
    - [`DParticleComboStep.h`](data_classes#dparticlecombosteph)
