In an x-84-64 proccessor, there are two main familities of registers you will need to deal with:
1. General- Purpose Registers (RAX, RBX, RCX, etc) they are used for arithemtic and holding points, each is 64 bits wide.
2. Control Registers(CR0, CR2, CR3, CR4) they are special 64 bit hardware registers that dictate how the CPU operates:
  - For example: CR0 contains invidual control bigs where bit 0 enables Protected Mode, and bit 31 enables paging
