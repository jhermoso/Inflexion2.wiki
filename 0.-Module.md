#**Module architecture**

Every module has a DDD architecture where every project has a fixed set of responsibilities. The diagram shows the architecture design, every module where the cross cutting layers are soported by the framework.

![](https://github.com/jhermoso/Inflexion2/blob/master/00-Assets/Inflexion2Architecture.png)
The most common order to write the artifacts of every "bounded context"/"module" is:
##Layer 03. Domain

  This layer is for the business classes. The project Domain is for common classes and services. The project Domain.Data is for enums and any kind of business data so would be possible to reference from Front End projects avoiding the duplication.

    Layer Projects:
    [Company].[Product].[BoundedContext].Domain
    [Company].[Product].[BoundedContext].Domain.Data

##Layer 04. Infrastructure

This layer is for the repository classes is divided in two projects Infrastructure where are the classes to access to the Databases or any other system to save data. the Acces to the databases is made with an ORM always in mode Code first independently of the ORM chosen (Entity Framework or NHibernate). The second project is for language resources so the modules can be used with different languages.

    Layer Projects:
    [Company].[Product].[BoundedContext].Infrastructure
    [Company].[Product].[BoundedContext].Infrastructure.Resources
    
##Layer 02. Application

This Layer implements the communications with the frontends with WCF. 
The application project holds the mappers and the wrapper classes for services. The mappers convert the object info from the business classes into DTOs these DTOs are used only to move info from domain to the front end.
The Application.Dtos project holds the transport classes.
The Application.WcfService project publishes the services implemented by the Application project.
The Application.WcfService.Contracts holds the contracts services.
The Application.WcfClient project holds the WCF client to communicate with WCF service.

    Layer Projects:
    [Company].[Product].[BoundedContext].Application
    [Company].[Product].[BoundedContext].Application.Dtos
    [Company].[Product].[BoundedContext].Application.WcfClient
    [Company].[Product].[BoundedContext].Application.WcfService
    [Company].[Product].[BoundedContext].Application.WcfService.Contracts
    
##Layer 01. FrontEnd
  In the front end layer there is one implementation for WPF based on Prism. The project Wpf startup holds the bootstraper from PRISM. WPF Resources Project has multilanguage resources only for the front end. WPfModule holds a PRISM module. The dll from this project is read dynamically on run time like a plugin.

      WPF Layer Projects:
      [Company].[Product].[BoundedContext].FrontEnd.WpfModule
      [Company].[Product].[BoundedContext].FrontEnd.WpfResources
      [Company].[Product].[BoundedContext].FrontEnd.WpfStartUp
      

    

