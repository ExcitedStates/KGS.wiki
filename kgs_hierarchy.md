`kgs_hierarchy` takes a prepared structure file (see [How to prepare KGS input](https://github.com/ExcitedStates/KGS/wiki/KGS-input#how-to-prepare-a-pdb-file-as-input-for-kgs)), performs hierarchical analysis of motion modes, and potentially samples modes (a) sorted by singular value or (b) modal free-energy. Some post-processing script and larger data-set analysis can be found in the separate Hierarchy repository.

# Example (provided in examples folder/ADK via Makefile)

```bash
wget https://files.rcsb.org/view/4ake.pdb   # Download ADK
reduce 4ake.pdb > 4ake.h.pdb                # Add hydrogens
kgs_prepare.py 4ake.h.pdb                   # Check integrity, add hbond/hydrophobic constraints
mkdir output                                # KGS can't figure out how to create a directory yet
kgs_hierarchy --initial 4ake.h.kgs.pdb --sampleFree true --samples 10 # Perform hierarchy analysis and sample 10 modes with lowest free energy
```
You can manually load the generated pdb files into PyMol, perform an alignment, and analyze the ensemble.
