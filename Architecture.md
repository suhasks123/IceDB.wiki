# Architecture:

Here we briefly describe high-level architecture used as a road map for building the application. The main aspect to consider while designing such an application is modularity, in the logical design as well as the actual code. Hence, we will divide the system into self contained modules, each containing several sub-modules. The main systems to implement in the application is:
- **Interface:** An API. This also includes Parametrization, for handling options and arguments.
- **Data storage:** The interface used to access the memory where data is stored.
- **Data Structure:** As discussed before, hash tables are used here.
- **Memory Management:** For handling low level memory management operations like allocation and reallocation.
- **Iteration:** Implemented using C++ iterator objects. Can also be considered to be a part of Data Storage.
- **Lock Management:** Since non-volatile memory is used for data storage, synchronization problems might arise. This should be handled using mutexes and semaphores. Can also be used to handle multithreading issues.
- **Error Management:** Error handling mechanisms.

With these systems in mind, we can come up with a list of modules required for the implementation and their dependencies:

- **Core:** This is the module containing the interface. This will be the pivot for every other module, the central hub for the application. For the sake of compactness, it will also contain the Memory management system.

- **Data Storage:** This will handle the data storage system and the iteration system.

- **Lock Management:** This will handle the synchronization issues using mutexes.

- **Error Management:** This is concerned with error handling.

This is the basic road map. In the future sections, each of these modules will be explained in detail, along with plans for implementation. Apart from this, a shell could be built which utilize the API to enable full command-line control of the database.