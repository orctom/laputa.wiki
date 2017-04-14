### Dependency
As a micro kernel, the kernel and the application classes are loaded in the same ClassLoader, so if you need to import any incompatible dependencies, it would fail.