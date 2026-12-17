## Chirality in HADDOCK3

<p align="right">
  <img src="./chirality.png" />
</p>

<p style='text-align: right; font-family: "PT Sans"; font-weight: 600;'> <font  size="6" color="RED" >Best practice guide</font></p>

HADDOCK supports the docking of proteins and peptides containing D-amino acids.
This includes mixed L/D peptides, as well as the docking of an L-molecule to a D-molecule.
The chirality of each amino acid is detected automatically during topology generation (`[topoaa]` module).
D-amino acids do not need specific residue names or topologies, and apart from backbone dihedral angle restraints (see [below](#dihedral-angle-restraints-for-d-amino-acids)), a docking run containing D-amino acids does not differ from a regular HADDOCK run.
<hr>

### How chirality is detected

1. During topology generation, HA atoms are automatically rebuilt based on the positions of the N, C, CB and CA atoms (existing HA coordinates are ignored).
2. For each amino acid, the improper torsion angle **HA – N – C – CB** is measured.
3. If the value is positive, the residue is identified as an L-amino acid; if the value is negative, it is identified as a D-amino acid.

If the geometry of the input molecules is poor, chirality can be misidentified. The `.psf` file lists all amino acids identified as D at the very beginning of the file.
This file can be generated with:
```bash
haddock3-score --outputpsf file.pdb
```
Or, in the context of a stand-alone HADDOCK run, `.psf` file per each input molecule can be found in `0_topoaa/`. It looks as follows:
```
data_cns_mtf

_cns_mtf.title
; FILENAME="file_haddock.psf"
  D-amino acid detected for LEU 3 of chain B
  D-amino acid detected for ASP 4 of chain B
...
```
If you expect the input PDB model does not have clean geometry, it's a good idea to run a short `mdref` on it (in isolation, without a docking partner) to resolve minor clashes and make sure the geometry is correct.
<hr>

### Dihedral angle restraints for D-amino acids

During the refinement stage (`flexref`, `mdref` or `emref`), when working with L-molecules, you can use the automatic secondary structure restraints (`ssdihed = "alpha"` or `ssdihed = "alphabeta"`) to preserve the secondary structure of the restrained region. D-amino acids are not recognised by these parameters, and to restrain them, one can supply a dihedral angle restraints file. Here a workflow example:
```toml
...
[flexref]
dihedrals_on = true
dihe_fname = "data/D-dihedrals.tbl"
...
```
The format of a dihedral angle restraint is:
```assign <atom selection> <atom selection> <atom selection> <atom selection> <force constant> <target dihedral angle> <error range> <exponent>```.

For example:
```
! beta strand, residue 3, phi in range +105 to +145, and psi in range −145 to −105 
assign (segid B and resid 2 and name C ) (segid B and resid 3 and name N )
       (segid B and resid 3 and name CA) (segid B and resid 3 and name C )  1.0   125.0  20.0 2
assign (segid B and resid 3 and name N ) (segid B and resid 3 and name CA)
       (segid B and resid 3 and name C ) (segid B and resid 4 and name N )  1.0  -125.0  20.0 2

! left-handed helix, residue 6, phi in range +37 to +77, and psi in range +27 to +67
assign (segid B and resid 5 and name C ) (segid B and resid 6 and name N )
       (segid B and resid 6 and name CA) (segid B and resid 6 and name C )  1.0    57.0  20.0 2
assign (segid B and resid 6 and name N ) (segid B and resid 6 and name CA)
       (segid B and resid 6 and name C ) (segid B and resid 7 and name N )  1.0    47.0  20.0 2
```
<hr>

### Visualization of D-amino acids

Some visualisation programs do not recognise the secondary structure of D-amino acids by default.
For example, PyMOL assigns secondary structure (`dss` command) based on the backbone dihedral angles of L-amino acids.
For D-amino acids, it is possible to mirror the target angles and assign the secondary structure to a specific chain, while keeping the display of all other chains unchanged:

```
set ss_helix_phi_target, 57
set ss_helix_psi_target, 48
set ss_strand_phi_target, 129
set ss_strand_psi_target, -124
dss chain B
```

These `dss` values are taken from PyMOL, version 3.0.2.
Remember to set them back to their default L-values afterwards:
```
set ss_helix_phi_target, -57
set ss_helix_psi_target, -48
set ss_strand_phi_target, -129
set ss_strand_psi_target, 124
```

<hr> 

### [FAQ](../faq.md)

Any more questions about chirality in HADDOCK?
Have a look at:
- [F.A.Q](../faq.md)
- [Ask for help / find support](../info.md)
