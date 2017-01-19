In the repository layer, there are two projects one to implement the repository pattern with the help of one ORM (Object relational mapping ) tool which name ends with "Infrastructure" and the second project to hold the multilingual resources for the backend of the solution. (the resources for the front end are associated with the front end layer implementation).

in the infrastructure project, there are 3 mainly concepts.

1. An App.config file with the connection configuration for the database's module.
1. A class to bootstrap the assemblies where is located the config file with the Unity of Work (UoW class file) for this module. The UoW is implemented with the ORM tool that you want to use.
1. A folder for every root aggregate, and only for the root aggregates because only the root aggregates can interact with the repository. (remember to keep the root aggregates as little and simple as you can).

The folder has two classes for every Root aggregate. 

First, the configuration of the mapping of the root aggregate and all the entities or value objects aggregated.
Second, the repository with all the operations with the database based on the UoW of the selected ORM.






