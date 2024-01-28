This will eventually be a matching decompilation of the PSY-Q 3.5 libraries. The goal is matching the original LIB and OBJ files that are in PSY-Q format. A tool has been built that allows extracting the assembly with symbols populated from these libraries. The tool can also diff OBJ files to determine if they are matching and print the differences if the are not.

Since these files haven't been linked, all the relocs point to address 0. However, since the objects have relocation data and symbols we can populate the asm with all these symbols. About 99% of the symbols are present with a couple of exceptions where symbols are automatically generated. These are:

```
R_XXXXXXXX rodata symbol
D_XXXXXXXX data symbol
B_XXXXXXXX bss symbol
```

The original DOS tooling is used to produce the OBJ files. I decided to not use the ELF-based tooling since it's not a 1:1 conversion https://github.com/grumpycoders/pcsx-redux/blob/a879d9e99f032053f96249c88c03a40193c9bdb9/tools/psyq-obj-parser/psyq-obj-parser.cc#L1329

The approach of creating a linked binary with all of the functions in it was investigated but abandoned since the generated splat yamls needed manual editing, and it didn't seem sustainable.

Currently it's only possible to match a whole object at a time. Most files in the libraries only have one function, so this isn't that problematic. The `INCLUDE_ASM` approach is hard since we have to use the original tooling to produce the files and ASPSX is picky in what it will take in. From my tests so far if you manage to produce an object with inline ASM, it won't match the original object because it has different relocs.

Extract the assembly:

```
sh extract.sh
```

You will get an `asm` folder populated with the files. 

Build the object (currently just NEXT) and check it:

```
sh build.sh
```

