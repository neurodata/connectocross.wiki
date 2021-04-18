# WormWiring
## Graph Attributes
- 'Title' : Contains info about graph 
    - ex. "Connectome Adjacency Matrices  These sheets give the whole-animal connectomes for the two adult sexes of C. elegans.  They provide the amount of connectivity between each pair of cells.  For chemical connections, rows give the pre-synaptic cell, columns give the post-synaptic cell.  Weights in the body of the matrices are the total number of EM serial sections of connectivity, taking into account both the number of synapses and the sizes of synapses.  To provide complete coverage of the entire nervous system, the data are assembled from multiple animals and include connections added by extrapolation in gaps where no data were available.  The data in these tables is used in the figures of Cook et al.  July, 2019\nCorrections, July 2020  The attempt is made here to remove all inconsistencies and errors in the published tables.  In particular, for the gap junction tables, values across the diagonal should match and be consistent with the values in the asymmetric tables."
- 'Sex' : Describes sex of animal 
    - ex. 'Male' or 'Hermaphrodite'
- 'Synapse Type' : Describes types of synapses contained in the graph
    - ex. 'Chemical', 'Asymmetric Gap Junction', or 'Symmetric Gap Junction'

## Node Attributes
- node index : Unique identifier for each node - standardized across different graphs as much as possible
    - ex. 'dBWMR1' 
- 'original_id' : Original ID used in the source data (not standardized and may be different from node index)
    - ex. 'BWM-DR01'
- 'cell_type0' : Most general cell type
    - ex. 'SENSORY NEURONS'
- 'cell_type1' : Second-most general cell type
    - ex. 1
- 'hemisphere' : Hemisphere of the brain where node is located
    - ex. 'left' or 'right'
- 'dorsoventral' : Anatomical location information along dorsal/ventral axis
    - ex. 'dorsal' or 'ventral'

## Edge Attributes
- '(continNum, EMseries)' : Unique tuple identifier for each edge
    - ex. (920, 'N2W')
- 'sections' : Number of sections that the edge traverses
    - ex. 1
- 'synapse_type' : Gives the type of synapse for a particular edge
    - ex. 'chemical' or 'electrical'

# Witvilet2020

## Graph Attributes
- 'microscopy_method' : type of microscopy used
    - ex. 'sem' or 'tem'
- 'age' : age of organism (hours)
    - ex. 5
- 'developmental_stage' : stage of development
    - ex. 'L1'
- 'Sex' : Describes sex of animal 
    - all animals are 'Hermaphrodite'

## Node Attributes
See Wormwiring node attributes

## Edge Attributes
- 'weight' : Number of synapses for a given edge between two neurons
    - ex. 2
- 'synapse_type' : Gives type of synapse for a particular edge
    - ex. 'chemical' or 'electrical'

