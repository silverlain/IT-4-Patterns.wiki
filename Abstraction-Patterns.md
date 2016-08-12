# [July 2016] Delegate
A programming pattern used on OOP that allows object composition to achieve the same code reuse as inheritance. In delegation, the object handles a request by delegating to a second object (a helper object with the original context). This is accomplished by explicitly passing the original object to the delegate as an argument to a method. This promotes decoupling of the client and the service through abstraction, but adds an additional layer. The 'business delegate' pattern is associated with J2EE and uses business delegate objects as adaptors to invoke business objects from the presentation tier using a lookup service.

# [August 2016] Service Locator
A programming pattern associated with J2EE used to encapsulate the processes involved in obtaining a service with a strong abstraction layer through the use of a service locator object

# [August 2016] Data Access Object
A programming pattern associated with J2EE which uses an object to provide an abstract interface to some type of database or other persistence mechanism, which allows specific data operations without exposing the details of the database. Supports the single responsibility principle for objects.