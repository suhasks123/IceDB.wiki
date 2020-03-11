Here, we describe the backbone of our database engine, the **hash-table** itself.

The hash-table takes in a value provided by the user (a string for example) and applies the **hash function** on it to get an index in the table.
Every element of the table would be a **struct** containing  the value entered by the user and all other information related to that value. It will also contain a pointer to the next element in the same index for the purpose **chaining**, in case of **collisions**.

(**Chaining** is the process of making a linked list at each hash-table element since the hash function may map multiple values to the same index. The idea is to have a hash functions in which these linked lists are of minimal size, i.e, minimal collisions.) 

The main **functionality** of our hash-table is the following : 

* **Get/Search** : This function will take the value given by the user and transform it into an index using the                 hash function and look directly into the linked list at that index. This greatly increases speed as even with large data, only a small bucket of data has to be looked through, whose time complexity can be considered negligible.

* **Set** : This function is used to insert a new value in the hash table or update the data existing in the hash table. 

* **Delete** : This function is used to delete the data related to a particular value in the hash table.

These 3 functions comprise of the main functionality of the key value store. It is a very simple model as the main goal here is to increase it's efficiency and speed rather than the ease of use.

Proper selection of a hash function is of high importance. For now, the hash function just calculates the sum of the ASCII values of the key. This sum modulus (size of the hash table) gives the index of the element. 

Further iterations of IceDB will consist of better hash functions so as to maximize efficiency.