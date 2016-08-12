# [July 2016] Delegate
A programming pattern used on OOP that allows object composition to achieve the same code reuse as inheritance. In delegation, the object handles a request by delegating to a second object (a helper object with the original context). This is accomplished by explicitly passing the original object to the delegate as an argument to a method. This promotes decoupling of the client and the service through abstraction. The Business Delegate pattern is associated with J2EE and uses business delegate objects as adaptors to invoke business objects from the presentation tier using a lookup service.

# [August 2016] Service Locator
A programming pattern strongly associated with J2EE used to encapsulate the processes involved in obtaining a service with a strong abstraction layer.

# [August 2016] Data Access Object
An abstraction pattern strongly associated with J2EE which uses an object to provide an abstract interface to some type of database or other persistence mechanism, which allows specific data operations without exposing the details of the database. Supports the single responsibility principle for objects.

# [August 2016] Value Object
A small object that represents a simple identity (ex. date range, money, name) whose equality is not based on identity (equal based on values of their fields, not being the same object reference). Value objects should be immutable, since two value objects created equal should remain equal. Value objects may also be immutable to prevent them from being put in an invalid state. In summary, objects are mutable while value objects are immutable, and objects are referenced (obj1=obj2 assigns obj1 a reference to obj2) while value objects are copied by value (valobj1=valobj2 makes a copy of the attributes of valobj2 to valobj1). Native support in C#, emulated in Java by making object immutable (since if state of object does not change, passing reference is semantically equivalent to copying value object).