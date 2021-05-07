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

# neuPrint

## Graph Attributes
- 'Title' : Contains info about graph
    - "This neuPrint data is based on the FlyEM hemibrain dataset v1.2. The source data is abtained from the semibrain sample of sigle felmale fly. It produces a connectome consisting of reconstructed neuron morphologies and the chemical synapses between them. For more information, please check on the source website(https://www.janelia.org/project-team/flyem/hemibrain). In this file, we set unique bodyId as different nodes. For more information about the attributes in this file, please see the instruction file or check Graph Attributes on wiki."
- 'Sex' : Describes sex of animal 
    - The animal is 'Female'
- 'Synapse Type' : Describes types of synapses contained in the graph
    - All are 'Chemical' synapes.

## Node Attributes
- node index : Unique identifier for each node - In this graph, each node refer to bodyId in the source dataset. bodyId is the unique number for each distinct segment in neuPrint. A body is a segmentation piece with at least 1 synapse. type = int.
    - ex. 106979579
- 'instance' : String identifier for a neuron (if provided).
    - ex. 'Franken1'
- 'type' : Cell type name for given neuron (if provided).
    - ex. 'CL304'
- 'pre' : Number of pre-synaptic sites on the segment.
    - ex. 3
- 'post' : Number of post-synaptic sites on the segment.
    - ex. 6
- 'size' : Number of voxels in the body.
    - ex. 97628357
- 'status' : Reconstruction status for a neuron. By convention, we broadly consider proofread neurons as being “Traced”.
    - ex. ‘Traced’
- 'cropped' : Since datasets often involve a portion of a larger brain, cropped indicates that a significant portion of a neuron is cut-off by the dataset extents. By convention, all “Traced” neurons should be explicitly noted whether they are cropped or not.
    - ex. 'True'
- 'statusLabel' : A string indicating the status of the body in a previous version of the data.
    - ex. 'Leaves'
- 'cellBodyFiber' : Information on which cell body tract the neuron belongs to.
    - ex. 'ADM04'
- 'somaRadius' : Radius of cell body in pixels.
    - ex. 301.0
- 'somaLocation' : x, y, z coordinates in center of cell body.
    - ex. [18418, 11024, 11376]
- 'inputRois' : The name list of presynaptic sites.
    - ex. ['AMMC', 'PENP', 'SAD']
- 'outputRois' : The name list of postsynaptic sites.
    - ex. ['AMMC', 'PENP', 'SAD']
- 'roiInfo' :  A string in json format ({"roiA":{"pre":1,"post":2},...}) containing the number of presynaptic and postsynaptic sites in each brain region.
    - ex. {'PENP': {'pre': 3, 'post': 4, 'downstream': 17, 'upstream': 4, 'mito': 2, 'mitotype1': 2}, 'SAD': {'pre': 3, 'post': 4, 'downstream': 17, 'upstream': 4, 'mito': 2, 'mitotype1': 2}, 'AMMC': {'pre': 3, 'post': 4, 'downstream': 17, 'upstream': 4, 'mito': 2, 'mitotype1': 2}}
- 'roicounts_name' : The name of ROI that the node(segment) is in.
    - ex. 'PENP'
- 'roicounts_pre' : The number of presynaptic sites (t-bar) on a body.
    - ex. 3
- 'roicounts_post' : the number of postsynaptic sites (PSD) on a body.
    - ex. 4
- 'type_pre' : The type of the presynaptic site.
    - ex. 'CL141'
- 'instance_pre' : The instance of the presynaptic site.
    - ex. 'CL141_L'
- 'type_post' : The type of the postsynaptic site.
    - ex. 'CL304'
- 'instance_post' : The instance of the postsynaptic site.
    - ex. 'CL304_R'

## Edge Attributes
- 'weight' : Indicates the number of synapese in a connection between two neurons.
    - ex. 1
- 'ROI' : There are 64 regions of interest (ROI). It indicates the ROI the synapese is in.
    - ex. 'SAD'