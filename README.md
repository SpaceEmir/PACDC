# PACDC v0.1.0
The Programming Language PACDC is an Assembly powered language.
This programming language can write, remember and make choices.
There are the commands PIT, REG, STIT, STIF, dfn.
The PIT command is to write. An example for the PIT command:
Code:
```
PIT "Hello, World!"
```
Output:
```
Hello, World!
```

The REG command is to set a variable. An example for the REG command:
Code:
```
REG n, 5
REG hi, "hello"
REG pi, 3.14
REG bl, True
REG bo, False
PIT n
PIT "\n"
PIT hi
PIT "\n"
PIT pi
PIT "\n"
PIT bl
PIT "\n"
PIT bo
```
Output:
```
5
Hello
3.14
1
0
```

The STIT command is to set a variable. An example for the REG command:
