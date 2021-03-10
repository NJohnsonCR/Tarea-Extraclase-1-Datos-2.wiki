
## Code Used for Testing
This was the code used in the main method for doing tests.

```c++
int main() {
    LinkedList *list = new LinkedList();
    list->addData(1);
    list->addData(2);
    list->addData(3);
    list->deleteFirst();
    list->deleteFirst();
    list->addData(4);
    list->addData(5);
    return 0;
}
```

## Code and Executions


1. First the linked list instance was created, so this way we can add elements to the list and delete them.
```c++
LinkedList *list = new LinkedList();
```
2. The node containing "1" gets added at the end of the linked list, since there are no memory addresses it can reuse, it gets created from a brand new memory address, and the collector list remains empty. 
```c++
list->addData(1);
```
![Add node 1](https://user-images.githubusercontent.com/60128330/110691895-54fa1b80-81ab-11eb-99a6-2f58588bafe1.png)

3. The node containing "2" at the end of the linked list, there are no memory addresses it can reuse, so the collector list remains empty.
```c++
list->addData(2);
```
![Add node 2](https://user-images.githubusercontent.com/60128330/110692100-9b4f7a80-81ab-11eb-8a9b-f858aae52604.png)

4. The node containing "3" at the end of the linked list, there are no memory addresses it can reuse, so the collector list remains empty.
```c++
list->addData(3);
```
![Add node 3](https://user-images.githubusercontent.com/60128330/110692116-9db1d480-81ab-11eb-9746-805ee6908241.png)

5. The first node of the list, the one that contains "1" gets deleted from the linked list, and the memory address from that node gets added to the collector list, so it can get recycled, and reused later when a new node gets created.
```c++
list->deleteFirst();
```
![Delete node 1](https://user-images.githubusercontent.com/60128330/110692137-a1455b80-81ab-11eb-93d2-8072ca9084ee.png)

6. The first node of the list, the one that contains "2" gets deleted from the linked list, and the memory address from that node gets added to the collector list, so it can get recycled, and reused later when a new node gets created.
![Delete node 2](https://user-images.githubusercontent.com/60128330/110692151-a60a0f80-81ab-11eb-9936-87d988132fb9.png)

7. The collector list gets shown so we can see the memory addresses stored on the list and there are 2 memory addresses left, then proceeds to add the node containing "4" to the linked list, but reusing a memory address that was contained in the collector list, in this case it deletes the first position of the collector list, so there is only one remaining memory address.
```c++
list->addData(4);
```
![Add node 4](https://user-images.githubusercontent.com/60128330/110692196-b3bf9500-81ab-11eb-91d0-d14be2199748.png)

8. The collector list gets shown so we can see the memory addresses stored on the list and there is only one memory address left, then proceeds to add the node containing "5" to the linked list, but reusing a memory address that was contained in the collector list, in this case it deletes the first position of the collector list, so there are no more memory addresses it can reuse.
```c++
list->addData(5);
```
![Add node 5](https://user-images.githubusercontent.com/60128330/110692203-b7531c00-81ab-11eb-8120-762a1d88628c.png)
