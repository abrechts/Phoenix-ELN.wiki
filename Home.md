
# Phoenix ELN Help Documentation

## Introduction

To get started, this help documentation currently just consists of a few quick tips. The idea is to build it up in the future.

***


## Quick Tips

### Reaction Sketch

A _Phoenix ELN_ reaction sketch typically consists of _one_ reactant and one or several products - the leftmost product being the reference product for reaction yield calculation. Additional products are defined as side products. Please note that the reaction sketch is not meant for drawing _reagents_. When inserting a reference reactant or product into the experiment protocol, it already contains the molecular weight of its parent  sketch component.

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/ReactionSketch.png" alt="drawing" width=600/> 


While drawing _additional_ reactants is possible, e.g. for better illustration of an otherwise not obvious reaction, these don't have a functional meaning to the protocol area.

 >`Important` The reaction sketch is **not** meant for drawing the _reagents_ utilized in the reaction. Instead, add reagents directly to the protocol using the addition toolbar located at its bottom.  
 

### Find Reactions

_Phoenix ELN_ allows searching for reactions via reaction substructure searches. For illustration, assume you want to find all experiments in which an aldehyde is reduced to an alcohol. To do this, open the Search dialog from the main toolbar and enter the reaction substructure query shown below:

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/RSS-QueryPart.jpg" alt="drawing" width=600/> 

>A reaction substructure query describes the relevant parts of reactant and product which effectively change during the conversion, plus substituents in their nearest neighborhood relevant for restricting the query towards specific molecular environments (e.g. for distinguishing a primary, secondary or tertiary alcohol). Please note that in _Phoenix ELN_ there’s no need to explicitly assign reaction centers.

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/RSS-ResultsPart.jpg" alt="drawing" width=600/> 


### Experiment Tree

_Phoenix ELN_ lets you organize your experiments into custom project folders. Once created within a specific project folder, an experiment can be moved to another project via a drag & drop operation. Just drop the dragged experiment onto the destination project title area until a drop rectangle around the project header and its contained experiments appears. 

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/ExperimentMove.png" alt="drawing" width=250/> 