# Glulxercise Unit Test Results #

_Last tested on commit `10ad9d`._

Add a link to the table when you open a bug based on a text failure. If you type in `#5` that will automatically turn into a link to bug number 5.

## Glulxercise ##

This suite tests the Glulx interpreter for compliance to the Glulx virtual machine specification, and doesn't have much to do with Glk code.

| **Test name** | **Glulxe** | **Git** |
|---------------|------------|---------|
| Operand | PASS | PASS |
| Arith | PASS | PASS |
| Comvar | PASS | PASS |
| Comarith | PASS | PASS |
| Bitwise | PASS | PASS |
| Shift | PASS | PASS |
| Trunc | PASS | PASS |
| Extend | PASS | PASS |
| Aload | PASS | PASS |
| Astore | PASS | PASS |
| Arraybit | PASS | PASS |
| Call | PASS | PASS |
| Callstack | PASS | PASS |
| Jump | PASS | PASS |
| Jumpform | PASS | PASS |
| Compare | PASS | PASS |
| Stack | PASS | PASS |
| Gestalt | PASS | PASS |
| Throw | PASS | PASS |
| Strings | PASS | PASS |
| Iosys | PASS | PASS |
| Iosys2 | PASS | PASS |
| Filter | PASS | PASS |
| Nullio | PASS | PASS |
| Glk | PASS | PASS |
| Gidispa | PASS | PASS |
| Random | PASS | PASS |
| Nonrandom | PASS | PASS |
| Search | PASS | PASS |
| Mzero | PASS | PASS |
| Mcopy | PASS | PASS |
| Undo | PASS | PASS |
| Multiundo | PASS | PASS |
| Verify | PASS | PASS |
| Protect | PASS | PASS |
| Memsize | PASS | PASS |
| Undomemsize | PASS | PASS |
| Undorestart | PASS | PASS |
| Heap | PASS | PASS |
| Undoheap | PASS | PASS |
| Acceleration | PASS | PASS |
| Floatconv | PASS | PASS |
| Floatarith | PASS | PASS |
| Floatmod | PASS | PASS |
| Floatround | PASS | PASS |
| Floatexp | PASS | PASS |
| Floattrig | PASS | PASS |
| Floatatan2 | PASS | PASS |
| Fjumpform | PASS | PASS |
| Fjump | PASS | PASS |
| Fcompare | PASS | PASS |
| Fprint | PASS | PASS |
| Safari5 | PASS | PASS |

## AccelFuncTest ##

This suite tests that the results of the standard and accelerated Glulx opcodes are the same. Nothing to do with Glk. To test `core` for example, type `slow core` then `fast core` and verify that the results are the same.

| **Test name** | **Glulxe** | **Git** |
|---------------|------------|---------|
| Core | PASS | PASS |
| Zregion | PASS | PASS |
| Cptab | PASS | PASS |
| Rapr | PASS | PASS |
| Rlpr | PASS | PASS |
| Occl | PASS | PASS |
| Rvpr | PASS | PASS |
| Oppr | PASS | PASS |

## ArrayLimitTest ##

This test performs an illegal operation. An interpreter should either issue a fatal error, or print a certain output twice and issue a warning. Again, nothing to do with Glk.

| **Glulxe** | **Git** |
|------------|---------|
| PASS (prints twice, warning) | **FAIL** (prints twice, no warning) |

## DateTimeTest ##

This is not a unit test, but a testing area for the Glk date-time functions. I propose to test a certain sequence of commands to see if they produce sensible output.

| **Command** | **Glulxe** | **Git** |
|-------------|------------|---------|
| look at blue clock | PASS | PASS |
| look at green clock | PASS | PASS |
| look at meter | PASS | PASS |
| look at sign | PASS | PASS |
| look at calendar | PASS | PASS |

## ExternalFile ##

This tests the file I/O of Glk.

| **Glulxe** | **Git** |
|------------|---------|
| **18 failures** (#29) | **18 failures** (#29) |

## FloatConstTest ##

This tests floating point constants in Glulx. Nothing to do with Glk.

| **Glulxe** | **Git** |
|------------|---------|
| PASS | PASS |

## InputEventText ##

This tests the character and line input of Glk. Again, it is not a unit test, but I have tested inputting various strings in various types of input.

| **Window type** | **Input type** | **Input provided** | **Output expected** | **Glulxe** | **Git** |
|-----------------|----------------|--------------------|---------------------|------------|---------|
| Buffer | Char    | g | 0x67   | PASS | PASS |
| Buffer | Char    | € | -1     | PASS | PASS |
| Buffer | Unichar | € | 0x20AC | PASS | PASS |

**TO DO** Test input exhaustively!

## InputFeatureTest ##

This tests Glk's line input echoing and line input terminator features.

| **Command** | **Glulxe** | **Git** | Comment |
|-------------|------------|---------|---------|
| noecho _(and then input some lines)_ | PASS | PASS |
| interrupt _(and then type some characters)_ | PASS | PASS |
| echo _(and then input some lines)_ | PASS | PASS |
| interrupt _(and then type some characters)_ | PASS | PASS |
| keys | PASS | PASS |
| terminate _(and then test Esc, F1-F12)_ | PASS | PASS | **NB.** F8-F12 don't work on OS X. |
| even _(and then test Esc, F1-F12)_ | PASS | PASS |
| odd _(and then test Esc, F1-F12)_ | PASS | PASS |
| none _(and then test Esc, F1-F12)_ | PASS | PASS |

## MemCopyTest ##

This tests Glulx's memory handling and (possibly) some Glk features?

**TO DO** Find a good sequence of test commands

## MemHeapTest ##

This tests Glulx's memory allocation. Nothing to do with Glk?

**TO DO** Find a good sequence of test commands

## MemStreamTest ##

This tests Glk's memory streams.

| **Command** | **Glulxe** | **Git** | Comment |
|-------------|------------|---------|---------|
| stream grape | PASS | PASS |
| streamuni grape | PASS | PASS |
| stream umlauts | PASS | PASS |
| streamuni umlauts | PASS | PASS |
| stream pie | PASS | PASS |
| streamuni pie | PASS | PASS |
| stream restaurant | PASS | PASS |
| streamuni restaurant | PASS | PASS |
| stream quotes | PASS | PASS |
| streamuni quotes | PASS | PASS |
| stream long | PASS | PASS | **NB.** The text "It should be truncated cleanly." should not be visible. |
| streamuni long | PASS | PASS |
| pos | **FAIL** (#30) | **FAIL** (#30) |
| unipos | **FAIL** (#30) | **FAIL** (#30) |
| read | PASS | PASS |
| uniread | PASS | PASS |

## UniCaseTest ##

This tests Glk's uppercase, lowercase, titlecase, decomposition, and normalization functions.

| **Test** | **Glulxe** | **Git** |
|----------|------------|---------|
| Upper | PASS | PASS |
| Lower | PASS | PASS |
| Title | **2 failures** (#28) | **2 failures** (#28) |
| Decompose | PASS | PASS |
| Normalize | PASS | PASS |

## UnicodeTest ##

This tests printing Unicode characters to a stream.

| **Command** | **Glulxe** | **Git** |
|-------------|------------|---------|
| read latin | PASS | PASS |
| read greek | PASS | PASS |
| read hebrew | font can't display? |
| read punctuation | PASS | PASS |
| read ligature | PASS | PASS |
| read hirigana | font can't display? |
| read katakana | font can't display? |

## UniDictTest ##

This test **FAILS** to do anything at all on Glulxe or Git. Commands generate multiple errors,
```
[** Programming error: tried to print (char) 0, which is not a valid Glk character code for output **]
```

## WindowTest ##

This tests Glk's windowing system and various other stuff.

| **Command** | **Glulxe** | **Git** |
|-------------|------------|---------|
| open bottom | PASS | PASS |
| windows | PASS | PASS |

**TO DO** Find a good sequence of test commands
