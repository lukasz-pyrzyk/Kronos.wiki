Machine 1:
``` ini

BenchmarkDotNet=v0.10.1, OS=Windows
Processor=?, ProcessorCount=8
Frequency=2648434 Hz, Resolution=377.5816 ns, Timer=TSC
dotnet cli version=1.0.0-preview2-1-003177
  [Host]     : .NET Core 4.6.24628.01, 64bit RyuJIT
  DefaultJob : .NET Core 4.6.24628.01, 64bit RyuJIT
```

1. Insert and get back from storage
 Method | PackageSize |        Mean |    StdDev |    Gen 0 |    Gen 1 |    Gen 2 | Allocated |
------- |------------ |------------ |---------- |--------- |--------- |--------- |---------- |
 **Kronos** |     **1048576** |  **29.8663 ms** | **0.6101 ms** | **325.0000** | **325.0000** | **325.0000** | **139.27 kB** |
  Redis |     1048576 |  17.7686 ms | 0.4642 ms |        - |        - |        - |   1.05 kB |
 **Kronos** |     **4194304** | **111.3184 ms** | **2.4588 ms** | **170.8333** |  **20.8333** |        **-** |    **4.2 MB** |
  Redis |     4194304 |  66.6694 ms | 0.3625 ms |        - |        - |        - |   1.05 kB |
