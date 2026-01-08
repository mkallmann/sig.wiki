## Compilation and Supported Systems

SIG is mostly being developed in MS Windows. Project files for Visual Studio Community are provided to compile all libraries and as well several examples. The windows version is standalone.

Makefiles for Linux are included in folder \make. The libraries and examples that depend on OpenGL rely on an interface to glfw, which should allow SIG to be used in any platform. While this integration is already usable, there are a few areas to improve.