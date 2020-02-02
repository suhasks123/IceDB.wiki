### Welcome to the Key-Value-Store-DBMS wiki!

This wiki is to document the design and the code of the database management application. The aim is to build a functional Key-Value Store Database Management System. Some fundamental design decisions are:

- The application is heavily influenced by the architecture and design of popular Key-Value store DBM systems like Redis, LevelDB, Kyoto Cabinet and Berkeley DB. These systems have existed for several years which have given them enough time to mature and be refined.

- A Hash-Table implementation is preferred over other solutions like B-Trees due to the simplicity and access speed of hash tables.

- A shell based implementation i.e, a command-line interface is the primary focus for the initial phases of development. This is because it is easier to demonstrate the features and functionalities of an application using an interactive command-line application than using it as a library.

- A good amount of emphasis is placed upon leveraging the Object-Oriented programming functionalities provided by C++ as well as the plethora of libraries that come along with it.

