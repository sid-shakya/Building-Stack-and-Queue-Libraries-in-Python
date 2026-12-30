# Building Stack and Queue Libraries in Python

## Objective
This project builds reusable Stack and Queue libraries in Python, each in three versions: fixed capacity, dynamic capacity, and linked list. Each version follows a shared abstract interface, so the code can be swapped without changing how it is used. Every version is tested with unit tests, and the Stack includes a custom peek_top_n(n) method that reads the newest items without removing them. These data structures are the basis for many real systems, such as request queues and undo features, so understanding how they work at the array and pointer level is important for writing efficient code.

## Skills Learned
- Designing a shared interface with Python's ABC and abstractmethod
- Implementing a LIFO Stack with fixed, dynamic, and linked list storage
- Implementing a FIFO Queue with a circular buffer that wraps around using the modulo operator
- Writing unit tests with unittest for normal use, full and empty cases, and wraparound
- Adding and testing a custom extension method without changing the stored data
- Explaining the difference between how a Stack and a Queue manage their ends

## Tools Used
- Python 3.13.14
- IDLE, used to run the code and view the test output
- unittest, used to write and run the test files
- Claude and ChatGPT, used for debugging, explaining concepts, and checking logic, with my own review of every change

## Steps

### Part 1: Stack Library Implementation
I wrote four Stack files, including the commented source code. The base file, stack_abc.py, defines the abstract methods every Stack must provide, including my custom peek_top_n(n) method. The fixed capacity Stack uses an array with a set size and returns False when it is full. The dynamic capacity Stack doubles its array when it fills up and halves it when it is mostly empty. The linked list Stack stores each item in a node, with the head as the top of the stack.

![Ref 1: Source code for stack_abc.py, showing the abstract Stack class with push, pop, peek, size, is_empty, peek_top_n, and __str__ methods.](images/ref1.png)
*Ref 1: Source code for stack_abc.py, showing the abstract Stack class with push, pop, peek, size, is_empty, peek_top_n, and __str__ methods.*

![Ref 2: Source code for fixed_capacity_stack.py, showing the constructor, push, and pop methods.](images/ref2.png)
*Ref 2: Source code for fixed_capacity_stack.py, showing the constructor, push, and pop methods.*

![Ref 3: Source code for fixed_capacity_stack.py, showing peek, size, is_empty, peek_top_n, and __str__.](images/ref3.png)
*Ref 3: Source code for fixed_capacity_stack.py, showing peek, size, is_empty, peek_top_n, and __str__.*

![Ref 4: Source code for dynamic_capacity_stack.py, showing the constructor, the _resize method, and push.](images/ref4.png)
*Ref 4: Source code for dynamic_capacity_stack.py, showing the constructor, the _resize method, and push.*

![Ref 5: Source code for dynamic_capacity_stack.py, showing pop, which halves the capacity when the stack is mostly empty, plus peek, size, is_empty, and peek_top_n.](images/ref5.png)
*Ref 5: Source code for dynamic_capacity_stack.py, showing pop, which halves the capacity when the stack is mostly empty, plus peek, size, is_empty, and peek_top_n.*

![Ref 6: Source code for dynamic_capacity_stack.py, showing the __str__ method.](images/ref6.png)
*Ref 6: Source code for dynamic_capacity_stack.py, showing the __str__ method.*

![Ref 7: Source code for linked_list_stack.py, showing the Node class, the constructor, push, and pop.](images/ref7.png)
*Ref 7: Source code for linked_list_stack.py, showing the Node class, the constructor, push, and pop.*

![Ref 8: Source code for linked_list_stack.py, showing peek, size, is_empty, and peek_top_n.](images/ref8.png)
*Ref 8: Source code for linked_list_stack.py, showing peek, size, is_empty, and peek_top_n.*

![Ref 9: Source code for linked_list_stack.py, showing the __str__ method.](images/ref9.png)
*Ref 9: Source code for linked_list_stack.py, showing the __str__ method.*

### Part 2: Queue Library Implementation
I wrote four Queue files. The base file, queue_abc.py, defines the abstract methods for enqueue, dequeue, peek, size, is_empty, and __str__. The fixed capacity Queue uses a circular array with a front index and a count. Its rear position is calculated with the modulo operator, so the queue can reuse open space at the start of the array. The dynamic capacity Queue uses the same circular design, but doubles its array when full and halves it when mostly empty. The linked list Queue keeps a head pointer for the front and a tail pointer for the back.

![Ref 10: Source code for queue_abc.py, showing the abstract Queue class with enqueue, dequeue, peek, size, is_empty, and __str__.](images/ref10.png)
*Ref 10: Source code for queue_abc.py, showing the abstract Queue class with enqueue, dequeue, peek, size, is_empty, and __str__.*

![Ref 11: Source code for fixed_capacity_queue.py, showing the constructor and enqueue, where the rear position uses the modulo operator.](images/ref11.png)
*Ref 11: Source code for fixed_capacity_queue.py, showing the constructor and enqueue, where the rear position uses the modulo operator.*

![Ref 12: Source code for fixed_capacity_queue.py, showing dequeue, peek, size, is_empty, and __str__.](images/ref12.png)
*Ref 12: Source code for fixed_capacity_queue.py, showing dequeue, peek, size, is_empty, and __str__.*

![Ref 13: Source code for dynamic_capacity_queue.py, showing the constructor and the _resize method.](images/ref13.png)
*Ref 13: Source code for dynamic_capacity_queue.py, showing the constructor and the _resize method.*

![Ref 14: Source code for dynamic_capacity_queue.py, showing enqueue and dequeue.](images/ref14.png)
*Ref 14: Source code for dynamic_capacity_queue.py, showing enqueue and dequeue.*

![Ref 15: Source code for dynamic_capacity_queue.py, showing size, is_empty, and __str__.](images/ref15.png)
*Ref 15: Source code for dynamic_capacity_queue.py, showing size, is_empty, and __str__.*

![Ref 16: Source code for linked_list_queue.py, showing the Node class, the constructor with head and tail pointers, and enqueue.](images/ref16.png)
*Ref 16: Source code for linked_list_queue.py, showing the Node class, the constructor with head and tail pointers, and enqueue.*

![Ref 17: Source code for linked_list_queue.py, showing dequeue, peek, size, and is_empty.](images/ref17.png)
*Ref 17: Source code for linked_list_queue.py, showing dequeue, peek, size, and is_empty.*

![Ref 18: Source code for linked_list_queue.py, showing the __str__ method.](images/ref18.png)
*Ref 18: Source code for linked_list_queue.py, showing the __str__ method.*

#### Library Self-Reflection
The hardest part of the Queue was the circular buffer in the fixed and dynamic versions. A Stack removes items from one end, but a Queue has to remove items from the front while tracking both the front and the rear. Working through the "% capacity" math helped me understand what happens when the rear reaches the end of the array and wraps back to the beginning. That is why a Queue needs a different approach from a Stack.

### Part 3: Stack Unit Testing
I wrote one test file for each Stack implementation. The fixed capacity and linked list tests check push, pop, and the behavior when the stack is full or empty. The dynamic capacity tests check that the stack grows past its starting size and shrinks after many items are removed. Each test file prints a header with my name, section, and run date, and each run passed.

![Ref 19: test_fixed_capacity_stack.py, showing push tests that check success within capacity and failure when full.](images/ref19.png)
*Ref 19: test_fixed_capacity_stack.py, showing push tests that check success within capacity and failure when full.*

![Ref 20: test_fixed_capacity_stack.py, showing the peek_top_n extension test, the LIFO pop test, and the empty-stack error test.](images/ref20.png)
*Ref 20: test_fixed_capacity_stack.py, showing the peek_top_n extension test, the LIFO pop test, and the empty-stack error test.*

![Ref 21: IDLE output for the fixed capacity Stack tests, showing 5 tests run and OK.](images/ref21.png)
*Ref 21: IDLE output for the fixed capacity Stack tests, showing 5 tests run and OK.*

![Ref 22: test_dynamic_capacity_stack.py, showing the push test that grows past the starting capacity and the pop test that shrinks capacity.](images/ref22.png)
*Ref 22: test_dynamic_capacity_stack.py, showing the push test that grows past the starting capacity and the pop test that shrinks capacity.*

![Ref 23: test_dynamic_capacity_stack.py, showing the peek_top_n extension test and the main block.](images/ref23.png)
*Ref 23: test_dynamic_capacity_stack.py, showing the peek_top_n extension test and the main block.*

![Ref 24: IDLE output for the dynamic capacity Stack tests, showing 3 tests run and OK.](images/ref24.png)
*Ref 24: IDLE output for the dynamic capacity Stack tests, showing 3 tests run and OK.*

![Ref 25: test_linked_list_stack.py, showing the push test and the peek_top_n extension test.](images/ref25.png)
*Ref 25: test_linked_list_stack.py, showing the push test and the peek_top_n extension test.*

![Ref 26: test_linked_list_stack.py, showing the LIFO pop test and the empty-stack error test.](images/ref26.png)
*Ref 26: test_linked_list_stack.py, showing the LIFO pop test and the empty-stack error test.*

![Ref 27: IDLE output for the linked list Stack tests, showing 4 tests run and OK.](images/ref27.png)
*Ref 27: IDLE output for the linked list Stack tests, showing 4 tests run and OK.*

### Part 4: Queue Unit Testing
I tested the three Queue implementations in separate files. The fixed capacity test includes a wraparound test that enqueues, dequeues, and enqueues again to confirm the circular buffer reuses the open space at the start of the array. The dynamic capacity tests check growth and shrinking. The linked list tests check FIFO order and confirm that the tail pointer is reset correctly after the queue becomes empty. Each file passed when run.

![Ref 28: test_fixed_capacity_queue.py, showing the enqueue tests that check success within capacity and failure when full.](images/ref28.png)
*Ref 28: test_fixed_capacity_queue.py, showing the enqueue tests that check success within capacity and failure when full.*

![Ref 29: test_fixed_capacity_queue.py, showing the FIFO dequeue test and the wraparound test.](images/ref29.png)
*Ref 29: test_fixed_capacity_queue.py, showing the FIFO dequeue test and the wraparound test.*

![Ref 30: IDLE output for the fixed capacity Queue tests, showing 4 tests run and OK.](images/ref30.png)
*Ref 30: IDLE output for the fixed capacity Queue tests, showing 4 tests run and OK.*

![Ref 31: test_dynamic_capacity_queue.py, showing the enqueue test that grows past the starting capacity and the start of the dequeue test that shrinks capacity.](images/ref31.png)
*Ref 31: test_dynamic_capacity_queue.py, showing the enqueue test that grows past the starting capacity and the start of the dequeue test that shrinks capacity.*

![Ref 32: test_dynamic_capacity_queue.py, showing the rest of the shrink test, the empty-queue error test, and the main block.](images/ref32.png)
*Ref 32: test_dynamic_capacity_queue.py, showing the rest of the shrink test, the empty-queue error test, and the main block.*

![Ref 33: IDLE output for the dynamic capacity Queue tests, showing 3 tests run and OK.](images/ref33.png)
*Ref 33: IDLE output for the dynamic capacity Queue tests, showing 3 tests run and OK.*

![Ref 34: test_linked_list_queue.py, showing the enqueue test and the start of the FIFO dequeue test.](images/ref34.png)
*Ref 34: test_linked_list_queue.py, showing the enqueue test and the start of the FIFO dequeue test.*

![Ref 35: test_linked_list_queue.py, showing the end of the FIFO test and the test that confirms the tail pointer resets after the queue empties.](images/ref35.png)
*Ref 35: test_linked_list_queue.py, showing the end of the FIFO test and the test that confirms the tail pointer resets after the queue empties.*

![Ref 36: IDLE output for the linked list Queue tests, showing 3 tests run and OK.](images/ref36.png)
*Ref 36: IDLE output for the linked list Queue tests, showing 3 tests run and OK.*

#### Testing Self-Reflection
The hardest test was the wraparound test for the fixed capacity Queue. Enqueuing, dequeuing, and enqueuing again forced me to think about how the front and rear positions move through the array. Once I saw the Queue reuse the open space at the beginning, the circular design made sense.

### Part 5: Extension, peek_top_n(n)
My extension is peek_top_n(n). It returns up to n items from the top of a Stack, newest first, without removing them. For example, if I store recent stock price movements in a Stack, peek_top_n(3) shows the last three movements while leaving the data unchanged. This could support a simple momentum check in an investment program, where the newest movements are reviewed before a buy or sell decision. I added it as an abstract method in stack_abc.py so every Stack type must include it, and I implemented it in all three Stack versions.

I tested peek_top_n(n) with all three Stack implementations. Each test pushes four items, checks that peek_top_n(3) returns the newest three in order, and confirms the stack still holds all four items.

![Ref 37: Test of peek_top_n(n) for the fixed capacity Stack, showing the test code.](images/ref37.png)
*Ref 37: Test of peek_top_n(n) for the fixed capacity Stack, showing the test code.*

![Ref 38: IDLE output for the fixed capacity Stack tests, showing 5 tests run and OK.](images/ref38.png)
*Ref 38: IDLE output for the fixed capacity Stack tests, showing 5 tests run and OK.*

![Ref 39: Test of peek_top_n(n) for the dynamic capacity Stack, showing the test code.](images/ref39.png)
*Ref 39: Test of peek_top_n(n) for the dynamic capacity Stack, showing the test code.*

![Ref 40: IDLE output for the dynamic capacity Stack tests, showing 3 tests run and OK.](images/ref40.png)
*Ref 40: IDLE output for the dynamic capacity Stack tests, showing 3 tests run and OK.*

![Ref 41: Test of peek_top_n(n) for the linked list Stack, showing the test code.](images/ref41.png)
*Ref 41: Test of peek_top_n(n) for the linked list Stack, showing the test code.*

![Ref 42: IDLE output for the linked list Stack tests, showing 4 tests run and OK.](images/ref42.png)
*Ref 42: IDLE output for the linked list Stack tests, showing 4 tests run and OK.*

![Ref 43: Abstract peek_top_n(n) method in stack_abc.py.](images/ref43.png)
*Ref 43: Abstract peek_top_n(n) method in stack_abc.py.*

![Ref 44: peek_top_n(n) implementation in the fixed capacity Stack, which walks backward from the top using the item count.](images/ref44.png)
*Ref 44: peek_top_n(n) implementation in the fixed capacity Stack, which walks backward from the top using the item count.*

![Ref 45: peek_top_n(n) implementation in the dynamic capacity Stack, which reads the newest items from its internal storage.](images/ref45.png)
*Ref 45: peek_top_n(n) implementation in the dynamic capacity Stack, which reads the newest items from its internal storage.*

![Ref 46: peek_top_n(n) implementation in the linked list Stack, which starts at the head and moves through the nodes.](images/ref46.png)
*Ref 46: peek_top_n(n) implementation in the linked list Stack, which starts at the head and moves through the nodes.*

### Part 6: Conclusion
I completed the four Stack files and four Queue files using the required data structures, wrote and ran unit tests for all six implementations, and added and tested the peek_top_n(n) extension. Building the Queue showed me why its front and rear pointers make it different from a Stack, which only needs one end.
