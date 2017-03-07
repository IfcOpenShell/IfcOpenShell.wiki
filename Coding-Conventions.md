* note that the conventions used currently are rather mixed but the following conventions are agreed upon and enforced after the 0.5.0 release
* prefer British English instead of American
* keep code strictly C++03 for now (C++11 after 0.5.0 release)
* use similar style for all languages
* spaces (4) instead of tabs
* `CONSTANTS_AND_MACROS`
* prefix macros that leak into client code (code using the IfcOpenShell libraries) with `IFC_`
* `filenames_namespaces_classes_functions_and_variables`
* `private_or_protected_member_variable_`
* postfix typedefs with `_t`, e.g. `typedef float real_t`
* K&R style braces for control flow, but braces on their own line for non-control flow (classes, enums, functions, etc.)
```c++
#ifndef FOO_H
#define FOO_H

class foo
{
public:
    void bar(bool foo_or_bar)
    {
        if (foo_or_bar) {
            // ...
        } else {
            // ...
        }
    }

private:
    bool i_am_foo_;
}

#endif

```