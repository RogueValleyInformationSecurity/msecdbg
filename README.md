# MSEC Debugger Extensions (!exploitable)

A Windows Debugger extension that analyzes crash dumps to classify the exploitability of software faults. Developed by the Microsoft Security Engineering Center (MSEC).

## Origin

This repository was archived from [CodePlex](https://codeplexarchive.org/project/msecdbg) after CodePlex shut down in 2017. The original project page provided the `!exploitable` crash analyzer that became widely used in security research and fuzzing workflows.

## License

Microsoft Public License (Ms-PL). See [license.txt](MSECDbgExts/license.txt).

## Features

- **Exploitability Classification**: Rates crashes as EXPLOITABLE, PROBABLY_EXPLOITABLE, UNKNOWN, or PROBABLY_NOT_EXPLOITABLE
- **Multi-Architecture Support**: x86, x64, and ARM
- **Taint Analysis**: Tracks data flow from faulting address to detect control flow hijacking potential
- **Stack Hashing**: Generates unique crash signatures for deduplication (SHA256, CustomV1, CustomV2)
- **Machine-Parseable Output**: Integration with automated fuzzing systems

## Building

### Requirements
- Visual Studio 2022 (or later with v143 toolset)
- Windows 10 SDK (included with Visual Studio)

### Build from Visual Studio
Open `MSECDbgExts\MSECExtensions.sln` in Visual Studio and build the desired configuration (Debug/Release, Win32/x64).

### Build from Command Line
```cmd
# Open Developer Command Prompt for VS 2022, then:
cd MSECDbgExts
msbuild MSECExtensions.sln /p:Configuration=Release /p:Platform=x64
msbuild MSECExtensions.sln /p:Configuration=Release /p:Platform=Win32
```

### Output
- x64: `MSECDbgExts\Publish\Components\x64\Release\MSEC.dll`
- x86: `MSECDbgExts\Publish\Components\x86\Release\MSEC.dll`

## Installation

Copy `MSEC.dll` to your WinDbg `winext` subdirectory.

## Usage

```
0:000> .load winext\msec.dll
0:000> !exploitable
```

### Commands

| Command | Description |
|---------|-------------|
| `!exploitable` | Analyze current exception for exploitability |
| `!exploitable -v` | Verbose output with detailed analysis |
| `!exploitable -m` | Machine-parseable output format |
| `!exploitable -hash:SHA256` | Use SHA256 hashing (default) |
| `!exploitable -hash:CustomV1` | Use v1 hash algorithm (1.0.1-1.0.6 compatibility) |
| `!exploitable -hash:CustomV2` | Use v2 hash algorithm (1.0.7-1.5.0 compatibility) |
| `!exploitable -jit:address` | Use JIT exception record at address |
| `!metadis -addr:address` | Disassemble basic block at address |
| `!ror [-n count] [-c] value` | API hash lookup for shellcode analysis |
| `!xoru [-b] addr [len] key` | XOR transform and disassemble buffer |

### Custom Exclusion List

Create `exploitable.ini` next to `MSEC.dll` to exclude patterns from stack hash calculation:

```ini
[HashExcludePatterns]
mymodule!*
specific_function_name
```

## Classification Rules

The analyzer uses a rule-based system to classify crashes:

- **EXPLOITABLE**: Stack code execution, DEP violations, heap corruption, /GS violations, corrupted exception chains, write AVs not near NULL
- **PROBABLY_EXPLOITABLE**: Tainted data controls code flow or write addresses, read AVs on control flow instructions
- **UNKNOWN**: Write AVs near NULL, breakpoints, possible stack corruption, App Verifier stops
- **PROBABLY_NOT_EXPLOITABLE**: Read AVs near NULL, divide by zero, stack exhaustion

## Version History

See [RevisionHistory.txt](MSECDbgExts/Source/RevisionHistory.txt) for detailed changelog.

## Related Resources

- [Original CodePlex Archive](https://codeplexarchive.org/project/msecdbg)
- [MSEC Blog Post on !exploitable](https://docs.microsoft.com/en-us/archive/blogs/sdl/)
