# CodeBuilder

A small Windows build tool with a GUI. Point it at a project folder and it works out the project type (CMake from `CMakeLists.txt`, for example), then runs the native build.

It checks the toolchain before each build (gcc, with a clang fallback), links with LLVM `lld` and uses Ninja, which keeps builds working on paths with Arabic characters. Written in C# for .NET Framework.

## Download

The newest build is attached to the latest release:

https://github.com/firas-aldemashqi/CodeBuilder/releases/latest

Source code is not published in this repository. It exists only as the update channel for the app.
