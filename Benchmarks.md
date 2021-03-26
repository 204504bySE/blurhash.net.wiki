# Setup

```
BenchmarkDotNet=v0.12.1, OS=Windows 10.0.19042
AMD Ryzen 7 5800X, 1 CPU, 16 logical and 8 physical cores
.NET Core SDK=5.0.104
  [Host]     : .NET Core 5.0.4 (CoreCLR 5.0.421.11614, CoreFX 5.0.421.11614), X86 RyuJIT
  x64 .NET 5 : .NET Core 5.0.4 (CoreCLR 5.0.421.11614, CoreFX 5.0.421.11614), X64 RyuJIT
  x86 .NET 5 : .NET Core 5.0.4 (CoreCLR 5.0.421.11614, CoreFX 5.0.421.11614), X86 RyuJIT

Toolchain=.NET Core 5.0  IterationCount=3  LaunchCount=1
WarmupCount=3
```

* 150x150px jpg → 9x9 BlurHash
* Converted with Blurhash.ImageSharp

# Results

## Parallel Enabled (same as the original)

### Original

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 3.760 ms | 0.0968 ms | 0.0053 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 6.855 ms | 0.4626 ms | 0.0254 ms |

### BasisProvider

* Reduce calling Math.Cos()

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 2.661 ms | 0.0350 ms | 0.0019 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 3.661 ms | 0.2479 ms | 0.0136 ms |

## No Parallel

* Replace Parallel.Foreach → foreach
* Remove lock statements and objects

### Original

|          Method |        Job | Platform |     Mean |    Error |   StdDev |
|---------------- |----------- |--------- |---------:|---------:|---------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 15.92 ms | 0.048 ms | 0.003 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 35.22 ms | 0.858 ms | 0.047 ms |

### BasisProvider

* Reduce calling Math.Cos()

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 6.619 ms | 1.5913 ms | 0.0872 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 8.679 ms | 0.3681 ms | 0.0202 ms |


## Vector

* With System.Numerics.Vectors
* No Parallel
* Reduce calling Math.Cos()
* sRGB → linear with LUT
* Replace double → float

### BasisProvider + LUT + Float

|          Method |        Job | Platform |     Mean |     Error |    StdDev |
|---------------- |----------- |--------- |---------:|----------:|----------:|
| EncodeBenchmark | x64 .NET 5 |      X64 | 1.470 ms | 0.0528 ms | 0.0029 ms |
| EncodeBenchmark | x86 .NET 5 |      X86 | 2.545 ms | 0.0531 ms | 0.0029 ms |

## Appendix: Load Image

|             Method |        Job | Platform |       Mean |     Error |   StdDev |
|------------------- |----------- |--------- |-----------:|----------:|---------:|
| LoadImageBenchmark | x64 .NET 5 |      X64 |   552.8 us |  25.09 us |  1.38 us |
| LoadImageBenchmark | x86 .NET 5 |      X86 |   648.3 us |   8.08 us |  0.44 us |