`kgs_explore` takes a prepared structure file (see [How to prepare KGS input](https://github.com/ExcitedStates/KGS/wiki/KGS-input#how-to-prepare-a-pdb-file-as-input-for-kgs)) and performs random sampling around it. 

# Example

```bash
wget https://files.rcsb.org/view/2B6G.pdb   # Download VTS1/Sam domain
kgs_prepare.py 2B6G.pdb                     # Check integrity and add hbond constraints
mkdir output                                # KGS can't figure out how to create a directory yet
kgs_explore --initial 2B6G.kgs.pdb          # Perform random exploration 
pymol output/2B6G.kgs_new_*.pdb             # Open generated files in pymol
```