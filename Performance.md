Add and remove
``` ini

BenchmarkDotNet=v0.10.1, OS=Windows
Processor=?, ProcessorCount=8
Frequency=2648432 Hz, Resolution=377.5819 ns, Timer=TSC
dotnet cli version=1.0.0-preview2-1-003177
  [Host]     : .NET Core 4.6.24628.01, 64bit RyuJIT
  DefaultJob : .NET Core 4.6.24628.01, 64bit RyuJIT


```
 Method | PackageSize |       Mean |    StdErr |    StdDev |     Median |        Min |        Max |    Gen 0 |    Gen 1 |    Gen 2 | Allocated |
------- |------------ |----------- |---------- |---------- |----------- |----------- |----------- |--------- |--------- |--------- |---------- |
 **Kronos** |     **1048576** | **27.0012 ms** | **0.2212 ms** | **0.8276 ms** | **27.0880 ms** | **25.4732 ms** | **28.1531 ms** | **540.6250** | **540.6250** | **540.6250** |   **8.49 kB** |
  Redis |     1048576 | 15.1785 ms | 0.3100 ms | 1.5498 ms | 14.3638 ms | 13.9044 ms | 18.4417 ms |        - |        - |        - |   1.05 kB |
 **Kronos** |     **4194304** | **70.3462 ms** | **0.7020 ms** | **6.0390 ms** | **69.9858 ms** | **59.1631 ms** | **86.2013 ms** | **495.3704** | **432.8704** | **432.8704** |   **7.73 kB** |
  Redis |     4194304 | 53.8478 ms | 0.2123 ms | 0.7354 ms | 53.6821 ms | 53.0738 ms | 55.7321 ms |        - |        - |        - |   1.03 kB |
