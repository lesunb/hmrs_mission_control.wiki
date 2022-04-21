The mission_control runtimes is divided in 6 high-level modules (i.e., Packages in Python): 
- **data_model** - contains common data structures to represent missions and algorithms to operate on these data structures.
- **coordination** - contains the processes for realizing mission, coordination, i.e., receive mission requests and realize coalition formation.
- **estimating** - is a submodule of coordinator, responsible for creating estimatives that will support assignment of tasks.
- **execution** - contains the processes abstractions concerned with the execution of local missions by robots.
- **deeco_integration** - creates the runtime organization using the deeco abstractions. The code in this package instantiates components from the other packages in ensemble based system abstractions, e.g., ensemble components, with knowledge base and processes, and ensemble definitions. 
- **utils** - simple common functions such as logging and constants lookup.


Furthermore, an application using mission_control will provide Environment Description Servicees, Skill Descriptors and Skill Implementations and independent modules. 

After iterations of refactoring, we believe that this modules have sets of cohesive responsibililties and the project would not benefit of further spliting the modules.