
##Domain Design Principals

The inflexion2 framework is designed to divide one or several applications into Bounded Contexts or modules.
(from this point the word module and bounded context are used with the same meaning )

Every module is divided also into 4 layers and every layer is divided again into a fixed set of projects depending on the responsibilities and the type of artifacts that has to hold.

From a technical point of view the domain layer is the easiest layer but from a DDD perspective, this layer drives the construction of the whole application.

The kinds of artifacts for this layer are "Entities", "Business Entities", "Value objects" and "Services". Where an Entity is a class with a unique Identification (ID). This ID gives the only way of identity to the entity. The main difference between an entity and a value object is that the identity of the value object depends on the value of all their attributes. So if you change one attribute your are chanching the identity of the value object. This is forbidden is not possible to change the identity of any object, (entities or value objects) this means that the entities are able to change their attributes with an update operation except the ID (the ID of an entity is an object value), but the object values should not be modified never. This means that an object value can't be updated never, only can be created and deleted. These rules avoid problems with identity, and so, avoid problems also with parallel programming. 

## What is "Business Entities" 

Below an "Entity" is defined like a class with an object value that works like unique identification for the whole live cycle of their objects. A business entity is something more complex is an entity which has common business necessities like security. But, this security is divided on tracebility, auditing, security and monitoring. These concepts are translated to the class by their owns object values. And the framework is designed to help in their implementation.

## anemic model 
inflexion2 is designed to avoid the anemic model, this means that the entities are classes that hold all the functionality through methods. So the classes are not only data holders, the domain classes are only responsible for the manipulation of their own data/attributes.

## writing the first entity


