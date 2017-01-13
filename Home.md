**Module architecture**

Every module has a DDD architecture based where every project has a set of responsibilities. 

  Layer 03. Domain
  This layer is for the business classes. The project Domain is for common classes and services. The project Domain.Data is for enums and any kind of business data so would be possible to reference from Front End projects avoiding the duplication.
    Projects
    [Company].[Product].[BoundedContext].Domain
    [Company].[Product].[BoundedContext].Domain.Data

  04. Infrastructure
this layer is for the repository classes is divided in two projects Infrastructure where are the classes to access to the Databases or any other system to save data. the Acces to the databases is made with an ORM always in mode Code first independently of the ORM chosen (Entity Framework or NHibernate). The second project is for language resources so the modules can be used with different languages.
    [Company].[Product].[BoundedContext].Infrastructure
    [Company].[Product].[BoundedContext].Infrastructure.Resources
    

    

