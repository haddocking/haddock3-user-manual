# Sampling modules

- [`[rigidbody]` module](#rigidbody-module)
- [`[lightdock]` module](#lightdock-module)
- [`[gdock]` module](#gdock-module)
- [`[disvis]` module](#disvis-module)

## `[rigidbody]` module

The `[rigidbody]` module does a **randomization of orientations and rigid-body minimization.**
It corresponds to the classical `it0` step in the HADDOCK2.x series.

In this module, the interacting partners are treated as rigid bodies, meaning that all geometrical parameters such as bond lengths, bond angles, and dihedral angles are frozen.
The partners are first separated in space and randomly rotated around their respective centers of mass. This is controlled by two parameters which, by default, are true: `separate` for separating the molecules and `randrot` for the random rotations about the center of mass.
Afterward, the molecules are brought together by rigid-body energy minimisation with rotations and translation as the only degrees of freedom.

The driving force for this energy minimization is the energy function, which consists of the intermolecular van der Waals and electrostatic energy terms and the restraints defined to guide the docking.
The restraints are distance-based and can consist of unambiguous or ambiguous interactions restraints (AIRS).
In _ab-initio_ docking mode those restraints can be automatically defined in various ways; e.g. between the center of masses ([CM restraints](../abinitio_docking.md#center-of-mass-restraints)) or between randomly
selected patches on the surface (random AIRs).

The definition of those restraints is particularly important as they effectively guide the minimization process.
For example, with a stringent set of AIRs or unambiguous distance restraints, the solutions of the minimization will converge much better and the sampling can be limited.
In _ab-initio_ mode, however, very diverse solutions will be obtained and the sampling should be increased to make sure to sample enough the possible interaction space.

<details >
<summary style="bold">
<b><i>See animation of the rigidbody protocol:</i></b>
</summary>
<figure align="center">
  <img src="../images/haddock_mini.gif" alt="">
</figure>
</details>
<br>

The default HADDOCK scoring function in the rigid-body module is the following:

![equ](https://latex.codecogs.com/gif.latex?HS=0.01E_{vdw}+1.0E_{elec}+0.01E_{air}+1.0E_{desolv}-0.01BSA)

For a detailed explanation of the components of the scoring function, please have a look [here](../haddocking.md#haddock-scoring-function).

Throughout the years, the weights of the scoring function have been optimized for various systems.
For example, when dealing with small molecules or glycans, it is recommended to scale up the van der Waals term from 0.1 to 1:

```toml
# ...
[rigidbody]
w_vdw = 1.0
# ...
```

![equ](https://latex.codecogs.com/gif.latex?HS_{small}=1.0E_{vdw}+1.0E_{elec}+0.01E_{air}+1.0E_{desolv}-0.01BSA)

Please refer to the [different docking scenarios](../docking_scenarios.md) for more information about how to tune the scoring function for your specific system.

### Notable parameters

The most important parameters for the `[rigidbody]` module are:

- `ambig_fname`: file containing the ambiguous interaction restraints (AIRs)
- `unambig_fname`: file containing the unambiguous interaction restraints
- `randremoval`: whether or not to activate the random removal of restraints (default: True)
- `cmrest`: whether or not to use center of mass restraints (default: False)
- `sampling`: number of rigid body models to generate (default: 1000)

More information about `[rigidbody]` parameters can be accessed [here](https://www.bonvinlab.org/haddock3/src/modules/sampling/haddock.modules.sampling.rigidbody.html#default-parameters) or retrieved by running:

```bash
haddock3-cfg -m rigidbody
```

Here an example configuration file snapshot of a typical execution of the
`[rigidbody]` module:

```toml
# ...
molecules = [
 "1abc.pdb",
 "2xyz.pdb"
]

[topoaa]
[rigidbody]
ambig_fname = "ambig.tbl"
unambig_fname = "unambig.tbl"
sampling = 2000 # higher sampling if information is limited
[caprieval]
# ...
```

<hr>

## `[lightdock]` module

<hr>

## `[gdock]` module

The `[gdock]` module is a **third-party, genetic algorithm-based rigid-body docking engine**, an alternative to `[rigidbody]` for the initial sampling stage.
It is written in Rust and exposed to HADDOCK3 through thin Python bindings (`gdock-py`), shipped as a required dependency, so no separate installation step is needed to use it.

Like `[rigidbody]`, `[gdock]` treats the interacting partners as rigid bodies and accepts the same `ambig_fname` ambiguous interaction restraints (AIRs) file, converting it internally into residue-pair restraints (including support for the `OR` logic used in HADDOCK TBL files).
It also handles ensembles the same way, respecting the `crossdock` setting to dock all receptor-ligand combinations or pair models by index.

Internally, each candidate docking pose is encoded as a chromosome of 6 genes: 3 Euler rotation angles and 3 translation values placing the ligand relative to the receptor.
A population of these poses is evolved over generations using tournament selection, uniform crossover, Gaussian ("creep") mutation for local refinement, and elitism, with early stopping once the population converges.
Each pose is scored with a physics-based energy function combining van der Waals, electrostatics, desolvation, and a flat-bottom harmonic AIR restraint term modeled after HADDOCK's own ambiguous restraints.

On the Protein-Protein Docking Benchmark v5, `[gdock]` reaches a 95.9% success rate (DockQ ≥ 0.23) with typical runs completing in a matter of seconds. For a full description of the algorithm, scoring function, and benchmarks, see [gdock.org](https://gdock.org).

`[gdock]` has a narrower scope than `[rigidbody]`: it only supports the 20 standard amino acids, and only two-body docking. Restraints are limited to plain ambiguous/unambiguous distance restraints; center of mass restraints, symmetry restraints, and other NMR-derived restraint types (RDCs, PCSs, etc.) supported by `[rigidbody]` are not available in `[gdock]`.

### Notable parameters

The most important parameters for the `[gdock]` module are:

- `ambig_fname`: file containing the ambiguous interaction restraints (AIRs), converted to residue pairs for `gdock`
- `max_generations`: maximum number of genetic algorithm generations (default: 250)
- `number_of_individuals`: genetic algorithm population size (default: 150)
- `sampling`: maximum number of unique models collected per input pair, i.e. the Hall-of-Fame capacity (default: 1000)
- `seed`: random seed, for reproducibility (default: 42)
- `crossdock`: whether to dock all receptor x ligand combinations of the input ensembles (default: True)

More information about `[gdock]` parameters can be accessed [here](https://www.bonvinlab.org/haddock3/src/modules/sampling/haddock.modules.sampling.gdock.html#default-parameters) or retrieved by running:

```bash
haddock3-cfg -m gdock
```

Here an example configuration file snapshot of a typical execution of the
`[gdock]` module, used as a drop-in replacement for `[rigidbody]`:

```toml
# ...
molecules = [
 "e2aP_1F3G.pdb",
 "hpr_ensemble.pdb"
]

[topoaa]
[gdock]
ambig_fname = "e2a-hpr_air.tbl"
sampling = 1000
[caprieval]
# ...
```

<hr>

## `[disvis]` module

The `[disvis]` module generates the complexes of two molecules with [DisVis](https://github.com/haddocking/disvis), by a full 6D search of rotations and translations.
It keeps the complexes consistent with most of the ambiguous restraints and, by default, passes on the centers of their clusters.
It is an alternative to `[rigidbody]` for the initial sampling stage.

Unlike `[rigidbody]`, `[disvis]` requires an `ambig_fname` restraints file.

When the input molecules are ensembles, a separate search is run for each combination of their models (all combinations with `crossdock = true`, else models paired by index).
Their complexes are pooled: the threshold of consistent restraints is taken over all searches, and they are clustered together, so that up to `sampling` models are passed on in total.

The models are written largest cluster first, and their score is minus the number of restraints their complex (the cluster center) is consistent with.
When there are fewer clusters than `sampling`, `fill_clusters = true` adds other members of the clusters after the centers, up to `sampling`: the second member of each cluster, then the third, and so on.
On the HADDOCK3 examples with fewer clusters than `sampling`, this improved the top-ranked final cluster in four of five cases (not for protein-peptide); it needs more benchmarking.

A `[seletop]` step directly after `[disvis]` therefore selects the models consistent with the most restraints and, among those (often many with the same number), the largest clusters first.
This number of restraints says little about the quality of a model.
To rank the models on the HADDOCK score before `[seletop]`, add a short `[emref]` with the restraints and few minimisation steps (see the example below).
On one test case (E2A-HPR, with a 10-model HPR ensemble) this ranked more near-native models at the top than the disvis score did (4 instead of 2 of the top 10), while `[emscoring]`, without the restraints, ranked fewer.
This needs more benchmarking.

For a small molecule, such as a ligand of a few tens of atoms, lower `min_interaction` (e.g. to 100): the default minimum volume of interaction (300 A<sup>3</sup>) may not be reached, and then no complex is found.

### Installation

DisVis is an optional dependency of haddock3 and requires Python >= 3.11. Install haddock3 with the `disvis` extra, in your haddock3 virtual environment:

```bash
# from PyPI
pip install 'haddock3[disvis]'

# or from the haddock3 source code directory
pip install '.[disvis]'
```

The search runs on `ncores` processes. To run it on an OpenCL GPU (`gpu = true`), also install the `gpu` extra of DisVis (`pip install 'disvis[gpu]'`; `pyvkfft` is built from source, see the [DisVis installation instructions](https://github.com/haddocking/disvis/blob/main/INSTALLATION.md)).

### Notable parameters

The most important parameters for the `[disvis]` module are:

- `ambig_fname`: file containing the ambiguous interaction restraints (required)
- `sampling`: maximum number of models passed on to the next module (default: 1000)
- `percentage`: keep the complexes consistent with at least this percentage of the most restraints found (default: 75)
- `angle`: rotational sampling interval, in degrees, of the 6D search (default: 9.72)
- `voxelspacing`: voxel spacing, in Å, of the translational search (default: 2.0)
- `min_interaction`: minimum volume, in Å<sup>3</sup>, of interaction required for a complex (default: 300)
- `crossdock`: whether to dock all combinations of the input ensembles (default: True)
- `cluster`: pass on the centers of the clusters of the complexes, instead of all complexes (default: True)
- `cluster_target`: largest RMSD, in Å, between the complexes of a cluster (default: 6.0)
- `fill_clusters`: with fewer clusters than `sampling`, also pass on other members of the clusters (default: False)
- `gpu`: run the DisVis search on an OpenCL GPU (default: False)

More information about `[disvis]` parameters can be retrieved by running:

```bash
haddock3-cfg -m disvis
```

Here an example configuration file snapshot of the `[disvis]` module, followed by a short `[emref]` to rank its models on the HADDOCK score before selecting them:

```toml
# ...
molecules = [
 "e2aP_1F3G.pdb",
 "hpr_ensemble.pdb"
]

[topoaa]
[disvis]
ambig_fname = "e2a-hpr_air.tbl"
[emref]
ambig_fname = "e2a-hpr_air.tbl"
nemsteps = 50
[seletop]
select = 200
[flexref]
ambig_fname = "e2a-hpr_air.tbl"
# ...
```

The HADDOCK3 examples include configuration files using `[disvis]` instead of `[rigidbody]` (`examples/*/*-disvis-*.cfg`).

<hr>
