KGS takes PDB-files as input, but makes some assumptions on index-numbering (e.g. no two atoms have the same ID) and uses specially formatted REMARK records to indicate constraints. Also, when sampling non-standard molecules (ligands or other HETATM records) it is assumed that CONECT records accurately reflect non-standard topologies. 

# How to prepare a PDB file as input for KGS

The `Scripts/kgs_prepare.py` script takes a PDB-file with hydrogens added and performs the following operations:

1. Separates multi-model PDBs 
2. Optionally fail if no hydrogens are present (and instruct to use reduce)
3. Remove alt conformations
4. Optionally remove waters
5. Renumber atom ids
6. Warn if steric collisions are present
7. Compute covalent bonds for non-standard residues and HETATMs
8. Compute disulphide bonds
9. Compute hydrogen bonds
10. Write result to new PDB-file

The typical process for preparing a PDB-file (here 1CRN) is therefore to ensure you have the [`reduce`](http://kinemage.biochem.duke.edu/software/reduce.php) binary and run

```bash
wget https://files.rcsb.org/view/1CRN.pdb      # Download PDB-file
reduce 1CRN.pdb > 1CRN.h.pdb                   # Add hydrogens 
kgs_prepare.py 1CRN.h.pdb                      # Prepare for KGS
vim 1CRN.h.kgs.pdb                             # Manually verify constraints and CONECT records
```


