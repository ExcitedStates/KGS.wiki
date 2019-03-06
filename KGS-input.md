KGS takes PDB-files as input and uses specifically formatted REMARK records to indicate constraints and CONECT records to accurately reflect non-standard topologies. 

# How to prepare a PDB file as input for KGS

The typical process for preparing a PDB-file (here 1CRN) is to ensure you have the [reduce](http://kinemage.biochem.duke.edu/software/reduce.php) binary installed and then run

```bash
wget https://files.rcsb.org/view/1CRN.pdb   # Download PDB-file
reduce 1CRN.pdb > 1CRN.h.pdb                # Add hydrogens 
kgs_prepare.py 1CRN.h.pdb                   # Prepare for KGS
vim 1CRN.h.kgs.pdb                          # Manually check constraints and connectivity
```

The `Scripts/kgs_prepare.py` script takes a PDB-file with hydrogens added and performs the following operations:

1. Separate multi-model PDBs 
2. Fail if no hydrogens are present
3. Remove alternative conformations
4. Optionally remove waters
5. Renumber atom IDs
6. Warn if steric collisions are present
7. Compute covalent bonds for non-standard residues and HETATMs
8. Compute disulphide bonds
9. Compute hydrogen bonds
10. Identify hydrophobic interactions (optionally deactivated)
11. Write result to new KGS prepared PDB-file

When the script is invoked on a file named `input.pdb` the result will be stored in `input.kgs.pdb`. 