# locks

```
NAME
      locks - Locks information utilities.

DESCRIPTION
      A collection of methods to deal with MySQL Locks.

FUNCTIONS
      getAllLocks([limit][, session])
            Prints the locks held by threads.

      getLocks([limit][, session])
            Prints the locks held by threads.

      help([member])
            Provides help about this object and it's members
```


## Methods:

### getAllLocks 

Prints the locks held by threads.

![Selection_087](https://user-images.githubusercontent.com/609675/138308219-992f4f42-c264-4be5-8ae6-7d21a5a39244.png)

### getLocks

Print the lock information for a thread

![Selection_999(1191)](https://user-images.githubusercontent.com/609675/110634826-b1107000-81aa-11eb-9313-fe329ddcf126.png)

see https://lefred.be/content/mysql-lock-information-in-mysql-shell/