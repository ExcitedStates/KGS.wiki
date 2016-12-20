`kgs_relative_transition` takes one prepared structure files (see [How to prepare KGS input](https://github.com/ExcitedStates/KGS/wiki/KGS-input#how-to-prepare-a-pdb-file-as-input-for-kgs)) and performs directed sampling from the initial based on distances between couples of atoms. 

# Example

```bash
wget https://files.rcsb.org/view/1A60.pdb   # Download RNA pseudoknot NMR bundle
kgs_prepare.py 1A60.pdb                     # Add hbonds and split models
mkdir output                                # KGS can't figure out how to create a directory yet
kgs_relative_transition --initial 1A60_0.kgs.pdb \   # Sampling from model 0
                        --samples 100  \  # Number of conformation generated
                        --relativeDistances distances.txt \  # Text file containing the goal distances
pymol output/1A60*path.pdb             # Open generated files in pymol
```

# Related publications
* TODO: Fill out