A linked list is an ordered collection of data elements.
A data element can be represented as a node in a linked list. 
Each node consists of two parts: data & pointer to the next node.
Unlike arrays, data elements are not stored at contiguous locations. 
The data elements or nodes are linked using pointers, hence called a linked list.
A linked list has the following properties:
   Successive nodes are connected by pointers.
   The last node points to null.
   A head pointer is maintained which points to the first node of the list.
   A linked list can grow and shrink in size during execution of the program.
   It can be made just as long as required.
   It allocates memory as the list grows. Unlike arrays, which have a fixed size. Therefore, the upper limit on the number of elements must be known in advance. 


Generally, the allocated memory is equal to the upper limit irrespective of the usage. This is one the key advantages of using a linked list over an array.