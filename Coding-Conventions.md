# C++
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
# python
## naming convention
Naming should be [PEP8](https://www.python.org/dev/peps/pep-0008/) compliant.
Also prefer using long descriptive variable names.

## formatting
Python files are processed with the popular opinionated code formatter [black](https://github.com/psf/black) which is PEP8 compliant.
To avoid altering git blame. Formatting commits should be added to [.git-blame-ignore-revs](https://github.com/IfcOpenShell/IfcOpenShell/blob/v0.6.0/.git-blame-ignore-revs) file.
Line length should be max 120 characters long. It is automatically set up for black it pyproject.toml

To get correct git blame. Developers need to configure git with following command : `git config blame.ignoreRevsFile .git-blame-ignore-revs`.

For more information check [#1057](https://github.com/IfcOpenShell/IfcOpenShell/issues/1057)

## linting
Using a linter like pylint or flake8 is advised. No official linter has been chosen yet.