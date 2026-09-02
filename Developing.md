## Adding Code

C source files and headers go in the `src` and `include` directories, respectively. Source files must use the `.c` extension, while headers may use any extension, although using `.h` is highly recommended. GNU extensions are supported.

Assembly source files go in the `asm` directory. They must comply with GNU assembler syntax and use the `.s` extension.

## Declaring Patches

To declare patches, write a C++ program that includes the Patchbin library. Patchbin is a single-header library that provides a high-level API for declaring patches easily and safely. Although Patchbin is written in C++, its API was designed to be familiar to C programmers and requires no C++-specific knowledge.

The program consists of source files with the `.cpp` extension located in the `patch` directory. You **must** define the function `void patchbin_main()`, and it must be defined **exactly once**. Defining it multiple times will cause problems. This function serves as the program's entry point.

A predefined source file, `patch/patchbin.cpp`, performs the necessary setup for Patchbin. It already defines `patchbin_main()`, so all you need to do is add your code to its body. See the reference below.

### API Reference

- `PATCH_POINTER(offset, symbol, set_thumb_bit)`

  | Parameter | Description |
  | --- | --- |
  | **offset** | Where this patch should be inserted, relative to the beginning of the ROM. |
  | **symbol** | Name of the symbol that should be referenced by the pointer. |
  | **set_thumb_bit** | `true` if the thumb bit should be set. `false` otherwise. |

- `PATCH_BYTES(offset, bytes)`

  | Parameter | Description |
  | --- | --- |
  | **offset** | Where this patch should be inserted, relative to the beginning of the ROM. |
  | **bytes** | Array of bytes. |

- `PATCH_HOOK(offset, symbol, register)`

  | Parameter | Description |
  | --- | --- |
  | **offset** | Where this patch should be inserted, relative to the beginning of the ROM. |
  | **symbol** | Name of the symbol that should be invoked. |
  | **register** | Number of the register that should store the function address. |

- `PATCH_FUNC(offset, symbol, param_count, returns)`

  | Parameter | Description |
  | --- | --- |
  | **offset** | Where this patch should be inserted, relative to the beginning of the ROM. |
  | **symbol** | Name of the symbol that should be invoked. |
  | **param_count** | Number of parameters accepted by the invoked function. |
  | **returns** | `true` if the invoked function returns a value. `false` otherwise. |

### Example Program

```cpp
#define PATCHBIN_IMPLEMENTATION
#include "patchbin.hpp"

void patchbin_main()
{
    PATCH_POINTER(0x128, "gMoveNames", false);

    PATCH_BYTES(0x760, {0x00, 0x01, 0x02, 0x03});

    PATCH_HOOK(0x800000, "GetMonData", 1);

    PATCH_FUNC(0x900200, "CB2_ReturnToField", 0, false);
}
```