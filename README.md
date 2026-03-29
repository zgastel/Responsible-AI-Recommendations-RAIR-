**Responsible Artificial Intelligence Recommendations (RAIR) Data**

This dataset contains 682 recommendations for responsible AI, from 37 documents dated between 2020-2025. Each recommendation has between one and five topical labels, with 1,480 labels overall in the data. The data is also tagged by its source type, for example government, academia, or international organizations. 

Acknowledgements
All of the data used in this work are from open-source reports, and contain their relevant citation information. The recommendations are unclassified, and approved for unlimited release. 

Code Book
Reference - contains the citation information for the source document. There are 37 documents represented in the data set.
FileName - represents a file locator, used by the author to help differentiate multiple documents from the same author.
UniqueID - unique identification code for each recommendation, which is comprised of a concatonation of the file name and a numeral. These are not continuous, due to some recommendations being deleted (duplicates).
Recommendation - recommendation text extracted from the original document.
SourceType - one of eight source types, representing the industry of the primary author.
Class1 - Class5 - topical labels. Each recommendation contains between one and five topical labels (of 40 label categories). 
