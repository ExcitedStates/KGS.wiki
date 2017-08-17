`kgs_explore` takes a prepared structure file (see [How to prepare KGS input](https://github.com/ExcitedStates/KGS/wiki/KGS-input#how-to-prepare-a-pdb-file-as-input-for-kgs)) and performs random sampling around it. 

# Example 1 - Multi-chain hybrid complex exploration

The following sequence of commands will download a protein/RNA complex, prepare the file, and generate 10 random perturbations. 
```bash
wget https://files.rcsb.org/view/2B6G.pdb   # Download VTS1/Sam domain
kgs_prepare.py 2B6G.pdb                     # Check integrity and add hbond constraints. Generates 2B6G.kgs.pdb
kgs_explore --initial 2B6G.kgs.pdb          # Perform random exploration 
pymol output/2B6G.kgs_new_*.pdb             # Open generated files in pymol
```

# Example 2 - DHFR loop sampling

To perform loop sampling instead of full-chain sampling, the `--residueNetwork` parameter can be set with a selection matching the relevant loop. The following sequence of commands fetches DHFR, strips it of ions and waters, adds hydrogens using [`reduce`](http://kinemage.biochem.duke.edu/software/reduce.php), prepares it for input to KGS, and samples the FG and M20 loops.
```bash
pymol -c -d 'fetch 3QL3, async=0; remove resn HOH+MN; save 3QL3.nohydro.pdb'
reduce 3QL3.nohydro.pdb > 3QL3.h.pdb
kgs_prepare.py 3QL3.h.pdb  # Outputs 3QL3.h.kgs.pdb
kgs_explore --initial 3QL3.h.kgs.pdb --residueNetwork "resi 16-24 + resi 115-128"
pymol output/3QL3.h.kgs_new_*.pdb             # Open generated files in pymol
```