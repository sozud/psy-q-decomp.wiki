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

# Adding a new file
We have a decent amount of the SDK decompiled here: https://github.com/sozud/sotn-decomp/tree/master/src/main/psxsdk

Copy a finished file to `src/snd`

Add commands to build and check it to `build.sh` for `my_new_obj`

```
# build
cd $BUILD_DIR && dosemu -quiet -dumb -f ./dosemurc -K . -E "ccpsx.exe -v -O2 -g0 -G0 -funsigned-char -c -I. my_new_obj.c -omy_new_obj.obj"

# check
cd $HOME_DIR && cargo run --release --manifest-path ./tools/psy-q-splitter/splitter/Cargo.toml diff_obj_with_lib ./psy-q/3.5/PSX/LIB/LIBSND.LIB MY_NEW_OBJ ./build/my_new_obj.obj
```

Run `build.sh` and you should get an `objs matched` message if it's correct. Otherwise a diff will be printed.

# Discord

See #psy-q-decomp at the SOTN Decomp discord for discussion

[![Join to our Discord server](https://discord.com/api/guilds/1079389589950705684/widget.png?style=banner2)](https://sotn-discord.xee.dev/)

# Fixing Reloc problems
Since we have the reloc information and we are comparing the output objects, matching is more stringent than the splat/decomp.me approach. Here's an example of taking an incorrect splat/decomp.me match and getting it matching for this project.

We have this excerpt that is matching on decomp.me: https://decomp.me/scratch/N9Af7

```
extern s32 VBLANK_MINUS;
extern s32 snd_seq_tick_env;

void SsSetTickMode(s32 tick_mode) {
    s32 videoMode;
    s32 var_v0;

    videoMode = GetVideoMode();
    if (tick_mode & 0x1000) {
        D_80032EF4 = 1;
        snd_seq_tick_env = tick_mode & 0xFFF;
```

When we add it to the project, we see a couple of mismatches:
```
+ {                               {
+   "Command14": {                  "Command14": {
+     "number": 12,                   "number": 13,
+     "len": 17,                      "len": 16,
+     "name": "_snd_seq_tick_env"     "name": "snd_seq_tick_env"
+   }                               }
+ }                               }
```
For this one we need to fix the variable name and add the underscore.

```
+ {                               {
+   "Command10": {                  "Command10": {
+     "type_": 44,                    "type_": 2,
+     "offset": 36,                   "offset": 36,
+     "expr": {                       "expr": {
+       "Expr2C": {                     "Expr2": {
+         "left": {                       "idx": 12
+           "Expr0": {                  }
+             "value": 4              }
+           }                       }
+         },                      }
```

This mismatch shows a reloc difference. This is an "Add" reloc, which means there should be something that is a base address + an offset. If we look at the extracted asm we see:

```
/* 00000024 3C010000 */ lui         $at, %hi(_snd_seq_tick_env+4)
/* 00000028 AC220000 */ sw          $v0, %lo(_snd_seq_tick_env+4)($at)
/* 0000002C 32020FFF */ andi        $v0, $s0, 0xFFF
/* 00000030 3C010000 */ lui         $at, %hi(_snd_seq_tick_env)
/* 00000034 AC220000 */ sw          $v0, %lo(_snd_seq_tick_env)($at)
```

So _snd_seq_tick_env needs to be an array or struct. Doing this gives a match:

```
extern s32 _snd_seq_tick_env[2];

void SsSetTickMode(long tick_mode) {
    s32 videoMode;
    s32 var_v0;

    videoMode = GetVideoMode();
    if (tick_mode & 0x1000) {
        _snd_seq_tick_env[1] = 1;
        _snd_seq_tick_env[0] = tick_mode & 0xFFF;
```

# Static Variables

We'll look at this example: https://decomp.me/scratch/QPGXq

We have two variables that don't have any symbol name information associated with them:

```
extern s32 D_00000000;
extern s16 D_00000004;
```

When we try matching we see that there is a missing bytes section with 6 bytes of info.

```
+ {                               {
+   "Command2": {                   "Command2": {
+     "len": 6,                       "len": 352,
+     "bytes": [                      "bytes": [
+       0,                              216,
+       0,                              255,
+       0,                              189,
+       0,                              39,
+       255,                            32,
+       255                             0,
+     ]                                 180,
+   }                                   175,
+ }                                     33,
```

This means that there must be some data associated with this file. Since there's no symbols for these two, we can guess that they are static variables. This change includes the data in the file, and since they are static inside the function, they don't get symbols. 

```
short SsVabTransBodyPartly(unsigned char* addr, unsigned long bufsize, short vabid) {
    static s32 D_00000000 = 0;
    static s16 D_00000004 = 0xffff;
```
The function is now matching.

# Symbol numbers

The symbols have to be in the same order in the header file for the symbol numbers to match. 

For example we see this match in the following PR: https://github.com/sozud/psy-q-decomp/pull/2

```
{                               {
  "Command48": {                  "Command48": {
    "number": 22,                   "number": 22,
    "section_id": 6,                "section_id": 6,
    "size": 2,                      "size": 2,
    "len": 9,                       "len": 9,
    "name": "GsORGOFSY"             "name": "GsORGOFSY"
  }                               }
}                               }
```

If I rearrange the header like this
```
extern s16 GsORGOFSX; /* 21 */
extern s16 PSDGPU; /* 23 */
extern s16 GsORGOFSY;  /* 22 */
```

I get:
```
+ {                               {
+   "Command48": {                  "Command48": {
+     "number": 22,                   "number": 23,
+     "section_id": 6,                "section_id": 6,
+     "size": 2,                      "size": 2,
+     "len": 9,                       "len": 9,
+     "name": "GsORGOFSY"             "name": "GsORGOFSY"
+   }                               }
+ }                               }
mismatch
```

Which doesn't match. Also see this PR https://github.com/sozud/psy-q-decomp/pull/1/files

# Local functions
The following mismatch is caused by a function not being declared static. Command18 is a local symbol, while Command12 is an xdef. Note that this will also cause symbol number issues, obscuring the actual mismatch.
```
+ {                               {
+   "Command18": {                  "Command12": {
+     "section_id": 2,                "number": 10,
+     "offset": 0,                    "section_id": 2,
+     "len": 8,                       "offset": 0,
+     "name": "_SsClose"              "len": 8,
+   }                                 "name": "_SsClose"
+ }                                 }
mismatch
```

Making the function static fixes the issue:

```
void _SsClose(s16 seq_sep_num) {
...

static void _SsClose(s16 seq_sep_num) {
...
```

See https://github.com/sozud/psy-q-decomp/blob/master/src/snd/ssclose.c

# Data section relocs

A reloc in the data section can be like this:

```
{                               {
  "Command10": {                  "Command10": {
    "type_": 2,                     "type_": 2,
    "offset": 8,                    "offset": 8,
    "expr": {                       "expr": {
      "Expr2": {                      "Expr2": {
        "idx": 13                       "idx": 13
      }                               }
    }                               }
  }                               }
}                               }
```

Which becomes:

```
struct SndSeqTickEnv _snd_seq_tick_env = {
    0x3c,           
    0x1,            
    SsSeqCalledTbyT, /* reloc represents this */
    0,             
    0,             
    0,             
    0xff,          
    0,             
    0              
};

```

# Compiler Versions
|Psy-Q | GCC | Reason |
|------|-----|--------|
|3.0 |2.6.0 | Proven by https://decomp.me/scratch/QXbyO (addiu _ss_score part)|
|3.3 |2.6.3 |Proven by https://decomp.me/scratch/a1Vqa|
|3.5 |2.6.3 |Proven by https://decomp.me/scratch/yDZyc|
