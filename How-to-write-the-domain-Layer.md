
##Domain Design Principals

The inflexion2 framework is designed to divide one or several applications into Bounded Contexts or modules.
(from this point the word module and bounded context are used with the same meaning )

Every module is divided also into 4 layers and every layer is divided again into a fixed set of projects depending on the responsibilities and the type of artifacts that has to hold.

From a technical point of view, the domain layer is the easiest layer but from a DDD perspective, this layer drives the construction of the whole application.

The kinds of artifacts for this layer are "Entities", "Aggregate roots" "Business Entities", "Value objects" and "Services". Where an Entity is a class with a unique Identification (ID). This ID gives the only way of identity to the entity. The main difference between an entity and a value object is that the identity of the value object depends on the value of all their attributes. So if you change one attribute your are **changing **the **identity **of the value object. This is forbidden is not possible to change the identity of any object, (entities or value objects) this means that the entities are able to change their attributes with an update operation except the ID (the ID of an entity is an object value), but the object values should not be modified never. This means that an object value can't be updated never, only can be created and deleted. These rules avoid problems with identity, and also, avoid problems with parallel programming. 

## What is an aggregate root.
this is a DDD concept that means that if you have several entities with a composition relationship between them all the repository operations have to star only from the main entity this main entity is called "root aggregate". 
for more information you can consult:
[https://vaughnvernon.co/?p=926](https://vaughnvernon.co/?p=926)


## What is a "Business Entity" 

Below an "Entity" is defined like a class with an object value that works like unique identification for the whole live cycle of their objects. A business entity is something more complex is an entity which has common business necessities like security. But, this security is divided on traceability, auditing, security and monitoring. These concepts are translated to the class by their owns object values. And the framework is designed to help in their implementation.

## anemic model 
inflexion2 is designed to avoid the anemic model, this means that the entities are classes that hold all the functionality through methods. So the classes are not only data holders, the domain classes are only responsible for the manipulation of their own data/attributes.

## writing the first entity
These examples are written following the principal to write the code interface oriented. in this way is easy to implement testing o even to have different implementations of one concept.

To simplify the first Entity will be also an Aggregate root.
Then our first entity and root aggregate will be "Person". and will have a property with "name"
for this entity we have to write first their interface in the file "IPerson". 

` 
   namespace Atento.Suite.Shared.Domain  
   {  
      using System;  
      public interface IPerson : Inflexion2.Domain.IAggregateRoot<IPersona, Int32>  
      {  
         string Name{ get; set; }  
      }  
   } 
` 

note: the code is without remarks to simplify, the real example can have more remarks and members.

This interface is a marking interface that is telling:
1. This entity is a root aggregate.
1. Their interface is using a generic interface from Inflexion2.Domain.IAggregateRoot<>
1. The parameters of this generic interface are the own interface and the type of Id that we want to use for this entity. In this case, the type of id is "int" but would be better to use always "guid".

   NOTE: the reason because inflexion2 use the own reference in the generics is to facilitate the reflexion operations.

After that, we have to write the repository contract wich is even more simple.

`
    namespace Atento.Suite.Shared.Domain
   {
       using System;
       using Inflexion2.Domain;

       public interface IPersonaRepository : IRepository<Persona, Int32>
       {
       } 
   } 
`

The next step is to implement the entity interface.
`
   namespace Atento.Suite.Shared.Domain
   {
    using System;   
    using Atento.Suite.Shared.Infrastructure.Resources;
    using System.ComponentModel.DataAnnotations;

    [Serializable]
    public partial class Persona : Inflexion2.Domain.AggregateRoot<Persona, Int32>, IPersona
    {
        protected internal Persona()                
        {
        } 

        protected internal Persona( string nombre ) :  this()
        {
            this.Nombre = nombre;
        }

        [Required(ErrorMessageResourceType = typeof(Inflexion2.Resources.FrameworkResource), 
                  ErrorMessageResourceName = "FieldIsMandatory" )]
        [StringLength( 80, MinimumLength=3, ErrorMessageResourceType = typeof(SharedResources), ErrorMessageResourceName = "Persona_NombreRangeStringLengthError" )]
        public virtual string Nombre 
        {
             get;
             set;
        }
    }
 }
`

What does mean this code?
First, the class is **partial **and **serializable**. Is partial to allow code generation in the future. Is serializable because the domain has value when "travel".
Second, the entity inheritance from the generic object "Inflexion2.Domain.AggregateRoot<Persona, Int32>" and from the beloved interface "IPersona". you can observe that the object AggregateRoot is very similar to the interface IAggregateRoot for obvious reasons.
thread, there are implemented at least 2 constructors and all of them are always "protected internal" because the responsibility of the creation of any entity lays on the "factory" (consult factory pattern and their relationship with DDD for more information). The first constructor is a parameterless constructor and the second has like parameter only those attributes whose can't be null.




