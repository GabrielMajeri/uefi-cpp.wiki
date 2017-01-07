Your application should have an entry point. You will also have to tell your linker to set that as the entry point.

In this example, the entry point will be called `main`.

```c++
using namespace UEFI;
[[gnu::ms_abi]]
Status main([[maybe_unused]] Handle processHandle, SystemTable& systemTable)
```

Notice that all UEFI functions / structures are in the `UEFI` namespace. To simplify this example, we added an `using namespace` before `main` to remove the need to type `UEFI::` all the time.

The entry point has a C++ 11 custom attribute that works with GCC and Clang: `[[gnu::ms_abi]]` indicates that this function will be called by UEFI using the Windows calling convention. If you're using a cross-compiler **(recommended!)** for a target like x86_64-pc-windows-msvc, then it's unnecessary.

Also notice the entry point takes a *reference* to the system table, not a pointer: that's alright, because from a calling convention perspective, pointers and references are the same. We know systemTable won't be null, since that's guaranteed by the standard. We therefore replaced it with a reference.

Now let's do something interesting:

```c++
auto& consoleOut = *systemTable.conOut;

consoleOut.outputString(u"Hello UEFI!");
```

We did two things in this example:
- first, we obtained a reference to the console output protocol to make it easier to use.
- second, we printed to console by calling `outputString()`. Notice how that function requires an UTF-16 string, that's why we prefixed it with an 'u'. Read [this](http://en.cppreference.com/w/cpp/language/string_literal) for more information.