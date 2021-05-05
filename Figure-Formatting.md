# Color Palette
General Color Palette = seaborn qualitative deep color palette: ``sns.color_palette('deep')``
## Color by Dataset
- ciona : blue : ``palette[0]``
- fafb : orange : ``palette[1]``
- c. elegans : green : ``palette[2]``
    - worm wiring : dark green : ``sns.color_palette('dark')[2]``
    - witvilet : bright green : ``sns.color_palette('bright')[2]``
- NeuPrint : red : ``palette[3]``

## Color by Synapse Type
I used bright (``sns.color_palette('bright')``) and transparent (``alpha=0.1``) colors for distinguishing between chemical and electrical synapses
- chemical : purple : ``palette[4]``
- electrical : yellow : ``palette[8]``

# Marker Shape
- Male : triangle : ``marker="^"``
- Hermaphrodite : circle : ``marker="o"``
- Female : pentagon : ``marker="p"``
- Unknown : square : ``marker="s"``