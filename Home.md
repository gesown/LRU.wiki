Least recently used (LRU) caches take many forms.  Rather than implementing .Net specific namespaces this project implements an LRU cache using three object arrays:  
* A Key array
* An Item array
* A timestamp array
to enable ready implementation in other contexts.

Each array contains an identical number of elements null initialized to the requested  
count. Through a static Façade class, the generically typed static "Set" method adds  
an item to either the next available location in the Item array or replaces the  
one with the earliest timestamp.

The companion "Get" method, also generically typed and static, functions using a switch  
statement based on the type name of the key object passed to the method.  To achieve arbitrary 
typing of keys and values, types named KeyObjectType and ValueObjectType combined with 
ObjCombos enums provide indices for the switch cases.

Since the program uses null values initially, the first use of the cache checks for a 
null value of KeyLastUsedLocation obtained through a Model object.  the Model also tracks
the count of CacheLocationsUsed.   

For support of readability, maintainability and testability, the solution employs classes implemented
using interfaces to instantiate objects through the façade and a factory class.  The Model and Factory 
objects instantiate through the Façade. 

The solution includes initial randomization and unit tests.  Running the program shows the results
generated using a random number of KeyValue pairs ranging from 100 to 1000 exercising a cache
having 10 positions.  The KeyObjectType and ValueObjectType each contain a new Guid object for 
demonstration purposes.  These objects provide means for caching any type of object key and object value.

The ValueGetterTest validates retrieval of values for a cache of 700 positions and validates use of 
all values randomly generated.

The GetValueTestMethod demonstrates use of randomized integer key/value pairs to validate proper operation
of the cache program.

This project employs MS VS 2015 and ReSharper 9.1.









