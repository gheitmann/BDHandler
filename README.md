# Blu-ray Handler 0.9.7.999 for MediaPortal 1.39

Compatibility port of Blu-ray Handler: no source code was publicly available; the original plugin binary from the upstream package is redistributed unchanged except for the assembly-level `CompatibleVersion("1.39.0.0")` attribute added with Mono.Cecil.

| Item | Value |
|---|---|
| Version | 0.9.7.999 |
| Package | `BDHandler-0.9.7.999.mpe1` |
| Target | MediaPortal 1.39 / .NET Framework 4.x CLR |
| Verification | x64 client loads and starts `MediaPortal.Plugins.BDHandler.BDHandlerPlugin`; log shows `BDHandler: Detected 'LAV Splitter Source' (0.83.0.0)` and `Player handling is activated.` |
| Extension GUID | `ae8391dd-92c7-4242-a189-018d64bbe828` |

- Process plugin. No optical drive/Blu-ray disc was available for playback testing.
