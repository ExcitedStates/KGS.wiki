`kgs_rigidity` takes a prepared structure file (see [How to prepare KGS input](https://github.com/ExcitedStates/KGS/wiki/KGS-input#how-to-prepare-a-pdb-file-as-input-for-kgs)), performs rigidity analysis, and writes a pymol-file highlighting rigid clusters. 

# Example

```bash
wget https://files.rcsb.org/view/1BRP.pdb   # Download Beta barrel
reduce 1BRP.pdb > 1BRP.h.pdb                # Add hydrogens
kgs_prepare.py 1BRP.h.pdb                   # Check integrity and add hbond constraints
mkdir output                                # KGS can't figure out how to create a directory yet
kgs_rigidity --initial 1BRP.h.kgs.pdb       # Perform rigidity analysis
pymol output/1BRP.h.kgs_pyMol_1.pml         # Open generated files in pymol
```

# Related publications
* Budday, D., Leyendecker, S. & van den Bedem, H.  Geometric analysis characterizes molecular rigidity in generic and non-generic protein configurations. J. Mech. Phys. Solids 83:36-47 (2015)