# Analysis modules

- [`[alascan]` module](#alascan-module)
- [`[caprieval]` module](#caprieval-module)
- [`[clustfcc]` module](#clustfcc-module)
- [`[clustrmsd]` module](#clustrmsd-module)
- [`[contactmap]` module](#contactmap-module)
- [`[dnascan]` module](#dnascan-module)
- [`[filter]` module](#filter-module)
- [`[caprifilter]` module](#caprifilter-module) 
- [`[ilrmsdmatrix]` module](#ilrmsdmatrix-module)
- [`[rmsdmatrix]` module](#rmsdmatrix-module)
- [`[rnascan]` module](#rnascan-module)
- [`[seletop]` module](#seletop-module)
- [`[seletopclusts]` module](#seletopclusts-module)

## `[alascan]` module

HADDOCK3 module for alanine scanning.

This module is responsible for the alanine scan analysis of the models
generated in the previous step of the workflow. For each model, the module
will mutate the interface residues and calculate the energy differences
between the wild type and the mutant, thus providing a measure of the impact
of such mutation.

If cluster information is available, the module will also calculate the
average energy difference for each cluster of models.



#### Notable parameters

The most important parameters for the ``[alascan]`` module are:

- `scan_residue`: the probe residue used for the scanning (alanine by default)
- `resdic_`: list of residues to be mutated (by default all the interface residues). For example, to mutate only residues 2 and 3 of chain A, add resdic_A = [2,3]
- `plot`: plot scanning data (default: False)

More information about ``[alascan]`` parameters can be accessed [here](https://bonvinlab.org/haddock3/src/modules/analysis/haddock.modules.analysis.alascan.html#default-parameters) or retrieved by running
```bash
haddock3-cfg -m alascan
```

Here is an example configuration file snapshot performing glycine scanning on some residues after Molecular Dynamics refinement:

```toml
# ...
[mdref]
ambig_fname = "ambiguous_restraints.tbl"
[alascan]
scan_residue = "GLY"
resdic_A = [2, 3]
resdic_B = [24, 25]

# ...
```
<hr>

## `[caprieval]` module

Calculate CAPRI metrics for the input models.

By default the following metrics are calculated:

- FNAT (fraction of native contacts), namely the fraction of
 intermolecular contacts in the docked complex that are also
 present in the reference complex.
- IRMSD (interface root mean square deviation), namely the RMSD
 of the interface of the docked complex with respect
 to the reference complex.
- LRMSD (ligand root mean square deviation), namely the RMSD of the
 ligand of the docked complex with respect to the
 reference complex upon superposition of the receptor.
- DOCKQ, a measure of the quality of the docked model obtained
 by combining FNAT, I-RMSD and L-RMSD (see
 Basu and Wallner 2016,  11 (8), e0161879).
- ILRMSD (interface ligand root mean square deviation), the RMSD of the
 ligand of the docked complex with respect to the reference complex
 upon superposition of the interface of the receptor.
- GLOBAL_RMSD, the full RMSD between the reference and the model.

The following files are generated:

- **capri_ss.tsv**: a table with the CAPRI metrics for each model.
- **capri_clt.tsv**: a table with the CAPRI metrics for each cluster of models (if clustering information is available).

These files are at the core of the [analysis report produced by HADDOCK3](../clis.md#the-report).

#### Notable parameters

The most important parameters for the ``[caprieval]`` module are:

- `allatoms`: whether to use all the atoms for the analysis (default: False)
- `reference_fname`: the reference structure to compare the models to. It can be the reference structure of the complex or another model (for example, an Alphafold model). It must not contain residues with an insertion code (see [PDB format](../structure_requirements.md#pdb-format)).
- `receptor_chain`: the chain to be considered as the receptor (default: A)
- `ligand_chains`: the chains to be considered as the ligands (default: all but the receptor chain)
- `keep_hetatm`: when set to `true`, this parameter allows to keep HETATM from the input reference file. Otherwise they are removed.

More information about `[caprieval]` parameters can be accessed [here](https://bonvinlab.org/haddock3/src/modules/analysis/haddock.modules.analysis.caprieval.html#default-parameters) or retrieved by running
```bash
haddock3-cfg -m caprieval
```

<hr>

## `[clustfcc]` module

Cluster modules with Fraction of Common Contacts (FCC) similarity.

The module takes the models generated in the previous step and calculates the
contacts between them. Then, the module calculates the FCC matrix and clusters
the models based on the calculated contacts.

For more details please check *Rodrigues, J. P. et al. Proteins: Struct. Funct. Bioinform. 80, 1810–1817 (2012)*.

Typically, the module is run at the end of the docking protocol to cluster the
models and identify the best clusters. Alternatively, ``[clustfcc]`` can also be
used to cluster models generated in a sampling step (such as ``[rigidbody]``) to 
perform a [cluster-based selection](#seletopclusts-module) before proceeding to the next steps (e.g. [refinement modules](./refinement.md)).

#### Notable parameters

The most important parameters for the ``[clustfcc]`` module are:
- `clust_cutoff`: Minimum fraction of common contacts to be considered in a cluster (default: 0.6). *Tip* In case you retrieve only one cluster with the default value, try to increase this value.
- `min_population`: Threshold employed to exclude clusters with less than this number of members (default: 4)
- `plot_matrix`: whether to plot the FCC matrix (default: False)


<hr>

## `[clustrmsd]` module

RMSD clustering module.

This module takes in input the [RMSD](#rmsdmatrix-module) (or the [ILRMSD](#ilrmsdmatrix-module)) matrix **calculated in the previous step** and
performs a hierarchical clustering procedure on it, leveraging [scipy routines](https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html) for this purpose.

Essentially, the procedure amounts at lumping the input models in a
progressively coarser hierarchy of clusters, called the dendrogram.

Typically, the module is run at the end of a protein-small molecule docking protocol to cluster the
models and identify the best clusters. In these workflows, ``[clustrmsd]`` is more appropriate than ``[clustfcc]`` 
as most models will share a consistent fraction of contacts, while still being structurally different.
In [this paper](https://pubs.acs.org/doi/10.1021/acs.jcim.4c01372)([BioRxiv](https://www.biorxiv.org/content/10.1101/2024.07.31.605986v1)),
we show that, in the context of protein-glycan docking, RMSD clustering performed after ``[rigidbody]`` docking increases the success rate.
A detailed tutorial on this specific case is available [here](https://www.bonvinlab.org/education/HADDOCK3/HADDOCK3-protein-glycan/).

Example application of the ``[clustrmsd]`` module:
- after performing rigid-body docking
- compute the RMSD matrix, focusing on a particular set of residues from chains A and B
- apply RMSD-based clustering to the matrix to obtain **50** clusters

Here is the corresponding configuration file example that corresponds to the above sequence of modules:

```toml
# ...
[rigidbody]
ambig_fname = "ambiguous_restraints.tbl"
[rmsdmatrix]
resdic_A = [1,2,3,4]
resdic_B = [2,3,4,5]
[clustrmsd]
n_clusters = 50
# ...
```

#### Notable parameters

The most important parameters for the ``[clustrmsd]`` module are:
* `linkage`: governs the way clusters are merged together in the creation of
 the dendrogram
* `criterion`: defines the prescription to cut the dendrogram and obtain the
 desired clusters
* `n_clusters`: number of desired clusters (if `criterion` is `maxclust`).
* `clust_cutoff`: value of distance that separates distinct clusters (if `criterion` is
  ``distance``)
* `min_population`: analogously to the `clustfcc` module, it is the minimum number
 of models that should be present in a cluster to consider it. If criterion is
  `maxclust`, the value is ignored.
- `plot_matrix`: whether to plot the matrix of cluster members (default: False)

<hr>

## `[contactmap]` module

Compute contacts between chains in complexes.

The `[contactmap]` module aims at generating heatmaps and chordcharts of
the contacts observed in the input complexes.

If complexes are clustered, the analysis of contacts will be performed
based on all structures from each cluster.

**Heatmaps** are describing the probability of contacts (<5A) between two
residues (both intramolecular and intermolecular).

**Chordcharts** are describing only intermolecular contacts in circles,
connecting with *chords* the two residues that are contacting.

<hr>

## `[caprifilter]` module

Filter models based on any combination of CAPRI metrics, calculated with respect to the reference structure. 

This module calculates docking quality metrics (RMSD, iRMSD, lRMSD,
ilRMSD, Fnat and DockQ) for each input model using provided by user structure as
a reference, then discards models that do not meet the specified thresholds.
All active filters are applied simultaneously, i.e. a model must pass every one
of them to be kept (AND logic). By default, models are filered using RMDS with threshold of 10A. 

If no models survive filtering, the workflow will stop with an error message.

If models were clustered before using `[caprifilter]`, cluster information 
is stripped away. 

The following files will appear in the module\'s folder among the others: 
* caprifilter.tsv, the primary results table that lists every model that survived filtering with its score and the metrics that were used for filtering. 
* caprifilter_ss.tsv, a caprieval-style ranked table covering ALL input models regardless of filter outcome. 

#### Notable parameters

* `reference_fname`: Path to the reference PDB structure - mandatory! It must not contain residues with an insertion code (see [PDB format](../structure_requirements.md#pdb-format)).
* `filter_by`: List of metrics to filter on. Valid values: `rmsd`, `irmsd`,
  `lrmsd`, `ilrmsd`, `fnat`, `dockq`. (default: `["rmsd"]`).
* `{metric}_filter_cutoff`: Threshold value for the corresponding metric,
  e.g. `rmsd_filter_cutoff` (default: `10.0` Å), `fnat_filter_cutoff`
  (default: `0.3`), `dockq_filter_cutoff` (default: `0.23`).
* `{metric}_filter_out`: Direction of filtering — `above` removes models
  exceeding the cutoff (used for RMSD-type metrics), `below` removes models
  falling under the cutoff (used for Fnat/DockQ). Defaults match convention.
* `caprifilter_full`: Set to `true` to write `caprifilter_all_models.tsv`
  containing every model with a `kept`/`filtered` status column (default:
  `false`).

One use case for this module is within the scoring pipeline, namely, removing AI-generated models that violate known structural pattern for a given type of a molecule. For example, when modelling antibody-antigen complexes, AI methods occasionally place the antigen between the heavy and light chains of the Fv domain, effectively breaking the antibody structure. By providing a reference antibody model and filtering on RMSD, such structurally invalid poses can be discarded automatically.

<hr>

## `[dnascan]` module

HADDOCK3 module for DNA base pair scanning.

This module is responsible for scanning all possible DNA base pairs mutations at the interface
of the models generated in the previous step of the workflow. The DNA is assumed to be double helix, defined as a single chain 
and the interface is detected between the DNA and other molecules. For each model, the module
will mutate the interface base pairs and calculate the energy differences
between the wild type and the various mutants (all base pair possibilities are tested (DA-DT, DC-DG, DG-DC, DT-DA), 
thus providing a measure of the impact of such mutation.

Each base pair is mutated in two steps, each followed by a CNS energy minimisation: first the
purine of the original base pair is mutated and the structure is minimised, then its partner is
mutated in that minimised structure and the model is minimised and scored again. The energies
reported are those of this second step. All mutants of a model are compared with the same
wild-type reference, the wild type minimised twice, so that the mutant and the wild type go
through the same protocol.

If cluster information is available, the module will also calculate the
average energy difference for each cluster of models.



#### Notable parameters

The most important parameters for the ``[dnascan]`` module are:

- `scan_bases`: the target bases used for the scanning (DA, DC, DG, DT by default)
- `resdic_`: list of residues to be mutated (by default all the interface residues). For example, to mutate only residues 2 and 3 of chain A, add resdic_A = [2,3]
- `plot`: plot scanning data (default: False)

More information about ``[dnascan]`` parameters can be accessed [here](https://www.bonvinlab.org/haddock3/src/modules/analysis/haddock.modules.analysis.dnascan.html#default-parameters) or retrieved by running
```bash
haddock3-cfg -m dnascan
```

Here is an example configuration file snapshot performing DNA scanning on all DNA interface base pairs detected using a 3.9Å distance cutoff.
In this particular example all minimised, mutated models are saved (`output_mutants = true`).

```toml
# ...
[dnascan]
output_mutants = true
plot=true
int_cutoff = 3.9
# ...
```

<hr>

## `[filter]` module

Filter models based on their score.

This module filters the input models based on their score using a threshold
value. Models having higher score than the threshold value are filtered out.

The number of models to be selected is unknown, and is the set of models that
have a score below the defined threshold.
For this module to be functional, a score must be first computed. This can be
performed by running a CNS module or a [scoring module](./scoring.md). If scores are not
accessible, the workflow will terminate with an error message.

If the threshold value is too stringent, resulting in no models passed to the
next module, the workflow will stop with an error message.

#### Notable parameters

The most important parameters for the `[filter]` module is:

- `threshold`: The score threshold value above which models will be filtered out. Models with score equal or lower than the threshold value will be forwarded to the next module. (default: 0.0).


<hr>

## `[ilrmsdmatrix]` module

Calculate the Interface Ligand Root Mean Square Deviation (ILRMSD) matrix.

This module calculates of the interface-ligand RMSD (ilRMSD) matrix between all
the models generated in the previous step.

As all the pairwise ilRMSD calculations are independent, the module distributes
them over all the available cores in an optimal way.

**IMPORTANT**:
- the module assumes coherent numbering for all the receptor and ligand chains,
as no sequence alignment is performed. The user must ensure that the numbering
is coherent (same chains, same sequences and residue ids accross all models).
- this module is **only** computing the interface-ligand-RMSD matrix, but does not
perform any kind of clustering. To perform RMSD clustering, one should first run
this module, then use the [`[clustrmsd]` module](#clustrmsd-module).

#### Notable parameters

The most important parameters for the ``[ilrmsdmatrix]`` module are:

- `contact_distance_cutoff`: the distance cutoff to consider a contact (default: 5.0)
- `allatoms`: whether to use all the atoms for the ILRMSD calculation (default: False)
- `receptor_chain`: the chain to be considered as the receptor (default: A)
- `ligand_chains`: the chains to be considered as the ligands (default: all but the receptor chain)

More information about ``[ilrmsdmatrix]`` parameters can be accessed [here](https://bonvinlab.org/haddock3/src/modules/analysis/haddock.modules.analysis.ilrmsdmatrix.html#default-parameters) or retrieved by running
```bash
haddock3-cfg -m ilrmsdmatrix
```

Here an example configuration file snapshot using ILRMSD-based clustering after flexible refinement:

```toml
# ...
[flexref]
ambig_fname = ambiguous_restraints.tbl
[ilrmsdmatrix]
[clustrmsd]
clust_cutoff = 2.5
# ...
```

<hr>

## `[rmsdmatrix]` module

RMSD matrix module.

This module calculates of the RMSD matrix between all the models
generated in the previous step.

As all the pairwise RMSD calculations are independent, the module distributes
them over all the available cores in an optimal way.

**IMPORTANT**:
- the module assumes coherent numbering for all the receptor and ligand chains,
as no sequence alignment is performed. The user must ensure that the numbering
is coherent (same chains, same sequences and residue ids accross all models).
- this module is **only** computing the RMSD matrix, but does not
perform any kind of clustering. To perform RMSD clustering, one should first run
this module, then use the [`[clustrmsd]` module](#clustrmsd-module).

#### Notable parameters

- `allatoms`: whether to use all the atoms for the ILRMSD calculation (default: False)
- `resdic_` : an expandable parameter to specify which residues must be
 considered for the alignment and the RMSD calculation. If there are
 two proteins denoted by chain IDs A and B, then the user can operate
 such selection in the following way inside the configuration file

```toml
resdic_A = [1,2,3,4]
resdic_B = [2,3,4]
```

thus telling the module to consider residues from 1 to 4 of chain A and from 2
to 4 of chain B for the alignment and RMSD calculation.

More information about ``[rmsdmatrix]`` parameters can be accessed [here](https://bonvinlab.org/haddock3/src/modules/analysis/haddock.modules.analysis.rmsdmatrix.html#default-parameters) or retrieved by running
```bash
haddock3-cfg -m rmsdmatrix
```

Here an example configuration file snapshot using RMSD-based clustering after energy minimization refinement:

```toml
# ...
[emref]
ambig_fname = ambiguous_restraints.tbl
[rmsdmatrix]
resdic_A = [1,2,3,4]
resdic_B = [2,3,4]
[clustrmsd]
clust_cutoff = 3.0
# ...
```

<hr>

## `[rnascan]` module

HADDOCK3 module for RNA base scanning.

This module is responsible for scanning all possible RNA mutations at the interface
of the models generated in the previous step of the workflow. By default, for each model, the module
will mutate the interface residues and calculate the energy differences
between the wild type and the various mutants (all possibilities are tested (A,C,G,U), 
thus providing a measure of the impact of such mutation.
User can adjust which residue(s) are scanned and which probe residue(s) are used - see details in "Notable parameter” below.
If cluster information is available, the module will also calculate the
average energy difference for each cluster of models.



#### Notable parameters

The most important parameters for the ``[rnascan]`` module are:

- `scan_residue`: the probe residue used for the scanning (A,C,G,U by default)
- `resdic_`: list of residues to be mutated (by default all the interface residues). For example, to mutate only residues 2 and 3 of chain A, add resdic_A = [2,3]
- `plot`: plot scanning data (default: False)

More information about ``[rnascan]`` parameters can be accessed [here](https://bonvinlab.org/haddock3/src/modules/analysis/haddock.modules.analysis.rnascan.html#default-parameters) or retrieved by running:
```bash
haddock3-cfg -m rnascan
```

Here is an example configuration file snapshot performing RNA scanning on all RNA interface residues detected using a 3.9Å distance cutoff.
In this particular example, all mutated and minimised models are saved (`output_mutants = true`).

```toml
# ...
[rnascan]
output_mutants = true
plot=true
int_cutoff = 3.9
# ...
```

<hr>

## `[seletop]` module

Select a number of models.

This module selects a number of models from the input models. By default, the
selection is based on the HADDOCK score of the models.

The number of models to be selected is defined by the parameter `select`.
In the standard HADDOCK protocol, this number is 200, but this number can be increased if more models should be refined (which is the recommended approach when limited experimental information is available).

```toml
# ...
[topoaa]
[rigidbody]
ambig_fname = "ambiguous_restraints.tbl"
[seletop]
select = 400
# ...
```


<hr>

## `[seletopclusts]` module

Select models from the top clusters.

This module selects a number of models from a number of clusters.
By default, the selection is based on the score of the models within the clusters.
PDB files are renamed based on their cluster rank and model rank within each cluster (e.g: second best model from cluster rank 5 will be named `cluster_5_model_2.pdb`).

In the last analysis made in HADDOCK2.X webservice, the top 4 models of the top 10 clusters are shown.

While often used to select best culster, the `[seletopclusts]` module can be used after a sampling module (e.g.: `[rigidbody]`), hence allowing to keep a few models from all the clusters to have more diversity at the refinement stage(s).

It is important to note that the `[seletopclusts]` module can only be used once models have been clustered (after a clustering module).

#### Notable parameters

The most important parameters for the ``[seletopclusts]`` module are:
- `top_clusters`: the number of top clusters to consider
- `top_models`: the number of top models to select from each cluster

Here an example selection of the top 10 models of the top 50 clusters after ``[rigidbody]`` docking:

```toml
run_dir = "example_seletopclusts"
molecules = ["protein1.pdb", "protein2.pdb"]
[topoaa]
[rigidbody]
ambig_fname = "ambiguous_restraints.tbl"
[clustfcc]
[seletopclusts]
# Selecting the top 50 best (score based) clusters
top_clusters = 50
# Extracting only the top 10 models from each selected clusters
top_models = 10
# ...
```
