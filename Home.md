
### Quick Tips

***

### Reaction Sketch

A _Phoenix ELN_ reaction sketch typically consists of _one_ reactant and one or several products - the leftmost product being the reference product for reaction yield calculation. Additional products are defined as side products. Please note that the reaction sketch is not meant for drawing _reagents_. When inserting a reference reactant or product into the experiment protocol, it already contains the molecular weight of its parent  sketch component.

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/ReactionSketch.png" alt="drawing" width=600/> 


While drawing _additional_ reactants is possible, e.g. for better illustration of an otherwise not obvious reaction, these don't have a functional meaning to the protocol area.

 >`Important` The reaction sketch is **not** meant for drawing the _reagents_ utilized in the reaction. Instead, add reagents directly to the protocol using the addition toolbar located at its bottom.  

***

### Find Reactions

_Phoenix ELN_ allows searching for reactions via reaction substructure searches. For illustration, assume you want to find all experiments in which an aldehyde is reduced to an alcohol. To do this, open the Search dialog from the main toolbar and enter the reaction substructure query shown below:

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/RSS-QueryPart.jpg" alt="drawing" width=600/> 

A reaction substructure query describes the relevant parts of reactant and product which effectively change during the conversion, plus substituents in their nearest neighborhood relevant for restricting the query towards specific molecular environments (e.g. for distinguishing a primary, secondary or tertiary alcohol). Please note that in _Phoenix ELN_ there’s no need to explicitly assign reaction centers.

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/RSS-ResultsPart.jpg" alt="drawing" width=600/> 

After performing the query, the Results panel combines all matching experiments into distinct groups sharing the same reaction, sorted by yield. These groups in turn are sorted by their maximum yield item. This provides a result list with the most relevant items first.
 
_**Explicit substituents**_

You may have noticed the explicit hydrogens bonds in above query example: 

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/Explicit_Hydrogens.jpg" alt="drawing" width=350/> 

In substructure queries, explicit substituents are essential for restricting the results to what you want. As a rule, no specified substituent means that any substituent is allowed for a match. In our example, without the explicit hydrogen bonds specified, also e.g. the conversion of a ketone to an ether also would be part of the results. The illustration below explains the role of explicit substituents in more detail (of course, explicit substituents generally are not restricted to hydrogen):

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/ExplicitBond_Table.jpg" alt="drawing" width=400/> 

  
_**Local and server search**_

There are two search modes available:

* **Local search**: Searches across your own experiments, no matter if finalized or unfinalized. 
* **Server search**: If optionally connected to an in-house ELN server database, this mode searches across all **finalized** experiments of all users within your organization, including your own ones. _Unfinalized_ experiments, however, are ignored since considered work in progress. Experiment hits of other users can be opened locally and subsequently cloned as an own experiment for repetition or modification.

_**Query Features**_

* While explicitly drawn stereochemical centers in a query are recognized, cis/trans geometry is ignored in queries.
* Side products present in experiment reaction sketches currently are ignored. Only reference reactant and reference product are considered.

***

### Experiment Tree

_Phoenix ELN_ lets you organize your experiments into custom project folders. Once created within a specific project folder, an experiment can be moved to another project via a drag & drop operation. Just drop the dragged experiment onto the destination project title area until a drop rectangle around the project header and its contained experiments appears. 

<img src="https://github.com/abrechts/Phoenix-ELN/blob/master/GitHub_Assets/HelpDoc_Assets/ExperimentMove.png" alt="drawing" width=250/> 