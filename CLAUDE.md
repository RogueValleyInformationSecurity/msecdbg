# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **MSEC Debugger Extensions** (`!exploitable`), a Windows Debugger extension DLL developed by the Microsoft Security Engineering Center. It analyzes crash dumps to classify the exploitability of software faults (EXPLOITABLE, PROBABLY_EXPLOITABLE, UNKNOWN, NOT_LIKELY_EXPLOITABLE).

## Build Commands

### Prerequisites
- Visual Studio 2012 or later (v110 toolset)
- Windows Debugger SDK

### Environment Setup
Set `DEBUGGER_ROOT` environment variable to point to Windows Debugger SDK directory, OR copy SDK files:
- `SDK\inc\` -> `DebuggerDependencies\Include\`
- `SDK\lib\x86\` -> `DebuggerDependencies\Lib\x86\`
- `SDK\lib\x64\` -> `DebuggerDependencies\Lib\x64\`

### Build
```cmd
# Open in Visual Studio
MSECDbgExts\MSECExtensions.sln

# Build configurations: Debug|Win32, Debug|x64, Release|Win32, Release|x64
# Output: MSECDbgExts\Publish\Components\{platform}\{config}\MSEC.dll
```

## Architecture

### Core Components

**exploitable.cpp / exploitable.h** - Main `!exploitable` command implementation
- `DEBUGGER_STATE` struct: Captures resolved debugging state (process info, exception details, stack, taint analysis)
- `CLASSIFICATION` enum: Exploitability ratings (EXPLOITABLE=4 down to NOT_AN_EXCEPTION=0)
- Gather/Report/Analyze function pattern for data collection and classification

**exploitable_rules.h** - Rule-based analysis engine
- `EXPLOITABLE_RULE` struct defines rules with: processing type, exception filters, analysis function, result classification
- Rules evaluated sequentially; gather functions cache state, analysis functions are lightweight
- Rules marked `fIsFinal=true` terminate processing when matched

**metadisassembler.cpp / metadisassembler.h** - Cross-architecture disassembler
- Classifies instructions into meta-categories (BRANCH, DATA_MOVE, STACK_PUSH, etc.)
- Architecture-specific headers: `metadisassembler_x86.h`, `metadisassembler_x64.h`, `metadisassembler_ARM.h`
- `INSTRUCTION_INFO` struct: Maps mnemonics to classifications and implicit register effects

**taint.cpp / taint.h** - Taint tracking for data flow analysis
- Tracks how data from faulting address propagates through registers
- `StackEmulator` class: Lightweight stack emulation for taint propagation
- Used to detect if attacker-controlled data affects control flow or write targets

**debugger.cpp / debugger.h** - WinDbg API interface
- `DEBUGGER_CONTROLS` struct: Wraps IDebugClient5, IDebugControl4, IDebugRegisters2, etc.
- `OUTPUT_MONITOR` class: Captures debugger output
- Stack hash calculation with multiple algorithms (CUSTOMV1, CUSTOMV2, SHA256)

### Extension Commands

| Command | Description |
|---------|-------------|
| `!exploitable` | Crash exploitability analysis |
| `!exploitable -v` | Verbose output |
| `!exploitable -m` | Machine-parseable output |
| `!exploitable -hash:SHA256\|CustomV1\|CustomV2` | Hash algorithm selection |
| `!metadis -addr:address` | Disassemble basic block at address |
| `!ror` | API hash lookup (shellcode analysis) |
| `!xoru`, `!xora` | XOR transformation and disassembly |

### Key Design Patterns

1. **Rules-based classification**: Rules in `RULES[]` array are evaluated in order. Each rule specifies processor mode, exception type/subtype, address range filters, and an optional analysis function.

2. **Gather-Report-Analyze pipeline**:
   - Gather functions collect expensive data once and cache in `DEBUGGER_STATE`
   - Report functions output findings respecting logging mode
   - Analysis functions are lightweight boolean checks

3. **Register aliasing**: The metadisassembler handles register aliasing (e.g., AL/AH/AX/EAX/RAX) for accurate taint tracking.

4. **Excluded symbols**: `debugger.h` contains `EXCLUDED_SYMBOLS[]` list for filtering out exception handling frames from stack hashes.

## Configuration

`exploitable.ini` (placed next to MSEC.dll) extends the hash exclude list:
```ini
[HashExcludePatterns]
mymodule!*
specific_function
```
