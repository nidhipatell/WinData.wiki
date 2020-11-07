_Vision and Business Case_

Residents of City of Windsor can use this for access open data for research, application development or to improve their interaction with City of Windsor&#39;s services and facilities. The goal is to make the access as easy and convenient as possible.

_Use Cases_

| **Use Case Section** | **Comment** |
| --- | --- |
| **Use Case Name** | Visualize the dataset |
| **Scope** | Open Data Access Portal |
| **Level** | User goal |
| **Primary Actor** | System or the user|
| **Stakeholder and Interests** | The stakeholder is the user, and they want to graph or map of their chosen dataset to appear on the screen |
| **Preconditions** |<ul><li>The User must be using the application to select the option to visualize the dataset</li><li>The user must select this option for this process to happen</li><li>User must have their chosen dataset open</li></ul>|
| **Success Guarantee** | The visual representation of the dataset will be displayed, and the user will be able to see it on their screen |
| **Main Success Scenario** | <ol><li>User must be on the website</li><li>User will navigate/choose the dataset that they want to see</li><li>Depending on the type of data available they will have an option for table/map/graph</li><li>User chooses one of the options</li><li>The chosen visual is displayed on the screen</li></ol>|
| **Special Requirement** |<ul><li>UI or GUI application to interact with the application</li><li>Internet connection</li></ul>|
| **Frequency of Occurrence** | Occurs whenever the user requests for it |
| **Extensions** | Correct type of data may not be shown, size may vary depending on screen resolution |
| **Technology and Data Variation List** | Database to hold datasetsGUI/Web UI to interact with the application |
| **Miscellaneous** | N/A |

_Supplementary Requirement_

- Datasets should be updated frequently with more recent data
- APIs should be designed ASAP for developers for their applications
- Provide interactive graphs/maps/tables

_Glossary_

- Filter: A searching tool which distinguishes the datasets between the searched one and other
- API: Application programming interface is a computing interface which allows two applications to talk to each other
- Metadata: describes your dataset to others in a standardized way, such as tag, contact name, date created etc.

_Risk List and Management Plan_

- Business Risk: Since this is going to be an Access Dataset Portal, the datasets on the website need to be updated frequently. Delaying in updates to the dataset will result in us in having an old dataset which is not good for us since developers will be using our API for their application.
- Technical Risk: Developers and Users who are already used to the old website of City of Windsor&#39;s may have trouble using the new website and may take time getting used to it.
- Resource Risk: Because this website will be another version of the City of Windsor dataset one of the risks would be the cost which would be around $3000 to pay for servers and developers for the website. Another risk would be the fee of monthly maintenance which would be around $100/month. Another one would be developers would need to be designing APIs for other developers.

_Phase Plan &amp; Software Development Plan_

The things below will need to be accomplished:

Tools: To set up the website and the backend the following technologies will be needed:

- Front-end: HTML5, CSS, JavaScript
- Back-end: Python-Flask
- Database: MySQL
- Data visualization: Matplotlib, Folium

People: Hire 2-3 developers to set up the website and manage APIs for the datasets.

Resource: DNS to host the new website

Show a simple development case model.

_Iteration Plan_

First elaboration iteration, the open dataset access portal will have the front-end functionalities with an aim to have the data visualization set up as well. They will also have the ability to download the files if they want to.

_Prototype_

![Data Portal](https://user-images.githubusercontent.com/13652093/98433452-323ce680-2095-11eb-9d16-664e53d5a1ce.png)

Example showing how the list of datasets will look like

![Data Visualization](https://user-images.githubusercontent.com/13652093/98433462-4aad0100-2095-11eb-9d7a-dcb8378f2e82.png)

![Data Visualization - Map](https://user-images.githubusercontent.com/13652093/98433473-57c9f000-2095-11eb-9b1c-87f15fc59599.png)

Example of how data visualization will look like.