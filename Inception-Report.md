
1. The developer will need to get the API key of their chosen dataset
2. Then in development the developer can use the API key
 |
| **Special Requirement** |
- UI or GUI application to interact with the application
- A valid file with the extension .txt
 |
| **Frequency of Occurrence** | API key is given once, but the key may be used multiple times |
| **Extensions** | API may not be ready for a particular dataset |
| **Technology and Data Variation List** | API keyGUI/Web UI to interact with the application |
| **Miscellaneous** | N/A |

_Supplementary Requirement_

- Datasets should be updated frequently with more recent data
- APIs should be designed ASAP for developers for their applications
- Provide interactive graphs/maps/tables

_Glossary_

- Filter: A searching tool which distinguish the datasets between the searched one and other
- API: Application programming interface is a computing interface which allows two applications to talk to each other
- Metadata: describes your dataset to others in a standardised way, such as tag, contact name, date created etc.

_Risk List and Management Plan_

- Business Risk: Since this is going to be an Access Dataset Portal, the datasets on the website need to be updated frequently. Delaying in updates to dataset will result us in having old dataset which is not good for us since developers will be using our API for their application.
- Technical Risk: Developers and Users who are already used to the old website of City of Windsor&#39;s may have trouble using the new website and may take time getting used to it.
- Resource Risk: Because this website will be another version of City of Windsor dataset one of the risks would be the cost which would be around $3000 to pay for server and developers for the website. Another risk would be the fee of monthly maintenance which would be around $100/month. Another one would be developers would need to be designing APIs for other developers.

_Phase Plan &amp; Software Development Plan_

The things below will need to be accomplished:

Tools: To set up the website and the backend the following technologies will be needed:

- Front-end: HTML5, CSS, JavaScript
- Back-end: Python-Flask
- Database: MySQL
- Data visualization: Matplotlib, Folium

People: Hire 2-3 developers to set up the website and manage APIs for the datasets.

Resource: DNS to host the new website

_Development Case_

| **Discipline** | **Practice** | **Artifact** | **Incep.** | **Elab.** | **Const.** | **Trans.** |
| --- | --- | --- | --- | --- | --- | --- |
|
 |
 | Iteration  | I1 | E1..En | C1..Cn | T1..T2 |
| Business Modeling | Agile modeling req. workshop | Domain Model |
 | s |
 |
 |
| Requirements | Req. workshop vision box exercise dot voting | Use-Case Model | s | r |
 |
 |
| Vision | s | r |
 |
 |
| Supplementary Specification | s | r |
 |
 |
| Glossary | s | r |
 |
 |
| Design | Agile modeling test-driven dev. | Design Model |
 | s | r |
 |
| SW Architecture Document |
 | s |
 |
 |
| Data Model |
 | s | r |
 |

Show simple development case model.

_Iteration Plan_

First elaboration iteration, the open dataset access portal will have the front-end functionalities with an aim to have the data visualization set up as well. They will also have the ability to download the files if they want to.

_Prototype_

![](RackMultipart20201107-4-c5ies3_html_55b938b2e0a7677d.png)

Example showing how the list of datasets will look like

![](RackMultipart20201107-4-c5ies3_html_61c63468eefc205f.png)

![](RackMultipart20201107-4-c5ies3_html_7ec5701c1ade16e0.png)

Example of how data visualization will look like.