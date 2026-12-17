# Process Vampire

A native Windows desktop process monitor written in Rust. It uses egui for the dashboard, sysinfo for process and system snapshots, and SQLite for local history.

## Run

Launch `dist\ProcessVampire.exe`. Windows shows its standard administrator consent prompt at startup. Runtime history is stored under `%LOCALAPPDATA%\ProcessVampire\process_vampire.db`.

## Build from source

Install Rust stable and Visual Studio 2022 Build Tools with the C++ workload and Windows 11 SDK. From PowerShell in this directory, build with:

```powershell
cargo build --release
Copy-Item target\release\process-vampire.exe dist\ProcessVampire.exe -Force
```

The release profile optimizes for size, enables LTO, strips symbols, and aborts on panic.

## Features

- Live CPU, memory, process, and Windows battery telemetry
- Searchable process list
- Local SQLite performance history with start/stop sampling
- CPU activity outlier hints
- Energy Management dashboard with battery state, CPU load, and advisory recommendations

Process control is disabled in this Rust port. It does not suspend or terminate processes, and the activity hints are not security classifications. Energy recommendations do not change Windows power plans.
