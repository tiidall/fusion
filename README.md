# Fusion Sounding

[Download the Windows preview](../../releases/tag/v0.6.0-preview.1).

Fusion is a portable Windows x64 download manager with a live transfer view, per-download telemetry, SHA-256 verification, and archive inspection and recovery. This first public preview was tested on Windows 11; it has not been qualified on a clean Windows installation. The launcher is unsigned. No comparative speed claims are made.

## Run on Windows

1. Download and verify `Fusion-Sounding-Windows-x64.zip` and `fusion-adaptive-r6.exe` against `SHA256SUMS.txt`. Keep `Fusion-Adaptive-notices-and-source.zip` alongside them for Adaptive's notices and covered source.
2. Extract the app ZIP into a short writable local folder, such as `C:\Apps\Fusion`. Put the separate Adaptive EXE in that extracted folder.
3. In 64-bit Windows PowerShell 5.1, from that folder, run:

   ```powershell
   .\Bootstrap.ps1 -AdaptivePath .\fusion-adaptive-r6.exe
   .\Fusion-Sounding-R3.exe --check
   .\Fusion-Sounding-R3.exe
   ```

Bootstrap retrieves the separately distributed runtime and tools directly from their upstream publishers. Downloaded inputs and the resulting managed dependency files are checked against the exact catalog. No Qt, Python, 7-Zip or aria2 binaries are hosted in this release. A pinned local-cache route is available with `-LocalCache <directory>`. Windows UCRT, Microsoft Visual C++ v14 x64 Redistributable, .NET Framework 4.x and System32 tar must already be present. The script does not install them or change Windows settings. See [Microsoft's official VC++ downloads](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

Start with the package's separate downloads folder or select an existing writable folder on the same drive. The same-volume restriction lets Fusion finish with an atomic move. State and settings stay inside the package. Archives are kept by default after extraction.

## Alternative Qt runtime

`Fusion-Sounding-R3.exe --check --qt-runtime C:\LocalQt` checks an explicitly selected, interface-compatible Windows x64 Qt/PySide6 Essentials/Shiboken 6.12.1 layout. Then launch with the same `--qt-runtime` flag. Put the sibling `PySide6` and `shiboken6` directories at that path, with the matching DLLs next to the PySide6 extension modules and platform plugins under `PySide6\plugins\platforms`. This alternate lane keeps the application, CPython and non-Qt dependencies pinned, but does not require byte-for-byte vendor libraries in your selected tree. Only choose a trusted runtime; compatibility checks execute its libraries. Omit the flag to restore the pinned default. Testing verified the path with an independent local copy of the upstream runtime, not a separately rebuilt runtime.

See [Third-party notices and source](THIRD-PARTY-NOTICES.md). Nothing in this release limits your rights to modify those libraries, replace them, or reverse-engineer Fusion as needed to debug those modifications, as provided by the applicable licenses.


