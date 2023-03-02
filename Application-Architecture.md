## Architectural Diagrams
As the BastCastle team began this project, it was imperative to organize the process by developing an architectural framework and baseline. This ensured structured collaboration and provided concurrent views specific to various stakeholders, including end-users, developers, engineers, and project managers. In implementing a 4+1 view model, the team created physical, logical, development, process, and scenario views.

### Physical View
The physical view was made from a system engineer’s POV and indicates the physical connections between software components and the physical layer. It was used to guide BastCastle system engineers as they built out the code base.

![rough1 drawio](https://user-images.githubusercontent.com/73506948/212238110-1613d72f-df4a-4cd1-aea8-280b6a5b82a5.png)


### Logical View
The logical view of the BastCastle system deals with the functionality provided to the end user. The team used it to influence and test how the user interacts with the various systems.

![image](https://user-images.githubusercontent.com/46425585/213957292-ab277d91-77d9-42b2-9ab2-ba3f4a4b9e91.png)

### Development View
Also known as the implementation view, the development view depicts a system from the programmer’s POV in relation to software administration and management. The BastCastle team used it to guide various programming decisions.

![image](https://user-images.githubusercontent.com/38815390/212482991-94134288-f375-4ba1-9a77-d460640cdfc0.png)

### Process View
The process view deals with issues such as performance, scalability, concurrency, and distribution. It focuses on runtime behavior including the system’s processing flow, and how the system communicates between processes.

![Sequence diagram ](https://user-images.githubusercontent.com/97656581/213963123-3c2ab0e8-a7b2-4d4d-b91c-85b9d40b52fc.png)

### Scenario View
The scenario, or use case view, was used to define the BastCastle architecture and characterize the series of interactions between objects and processes. Employing a use case diagram, this view helps to validate the design while also serving as a baseline to begin testing the “beta” version of code.

[![Screen-Shot-2023-01-12-at-12-52-01-PM.png](https://i.postimg.cc/mD795TQD/Screen-Shot-2023-01-12-at-12-52-01-PM.png)](https://postimg.cc/tZC71QvQ)