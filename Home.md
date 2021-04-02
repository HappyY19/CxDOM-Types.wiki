Welcome to the CxDOM-Types wiki!

Notices: This repo has been migrated to the Checkmarx-TS organization.

Please go to [checkmarx-ts/CxDOM-Types](https://github.com/checkmarx-ts/CxDOM-Types/wiki)



How to draw the DOM Tree of the Sample Code:

Tools: 

* CxAudit
* https://app.diagrams.net/

Queries:

* FindByFathers
* GetFathers
* GetAncOfType
* GetByAncs

We use queries "FindByFathers" and "GetFathers" to find out the direct parent child relationship between two DOM nodes.

We use queries "GetAncOfType" and "GetByAncs" to find out the ancesters and decendants relationship between two DOM nodes.


An example of the DOM Node in the DOM tree.

We have the sign "|" in middle, on the left, it is the source code element, on the right, it is the DOM Type of the source code element.

Example:

![DOM Node](https://github.com/HappyY19/CxDOM-Types/blob/main/JavaSampleCodeAndItsCxDOMStructure/DomNode.PNG)