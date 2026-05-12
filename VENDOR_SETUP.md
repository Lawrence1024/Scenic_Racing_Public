# Vendor SDK Setup (dSPACE)

This repository contains a Scenic backend that targets the **dSPACE VEOS** simulator via the **dSPACE CoSim** API and the **dSPACE XIL API .NET**. Both are proprietary products of dSPACE GmbH and ship under dSPACE's customer-license terms. They are **not** redistributed here.

To run the full Scenic ↔ dSPACE CoSim pipeline you need an active dSPACE customer license and a local installation of these vendor products. To browse or audit the Python wrapper code, you do not need any of the files below.

## Who needs this

- **Engineers with a dSPACE license** who want to run Scenic on dSPACE VEOS end-to-end.
- **Researchers comparing controllers** (e.g. ART vs Scenic-MPC) on a dSPACE racing plant.

If you do not have a dSPACE installation, the Python source in `src/scenic/simulators/dspace/` is still readable and the design is documented in `src/scenic/simulators/dspace/cosim/FINDINGS.md`.

## What to obtain from dSPACE

Once you have a dSPACE installation, source the following files from your local install (typically under `C:\Program Files\dSPACE …` and the SimulationPackage SDK) and place them in the indicated repo paths.

### 1. dSPACE VeosCoSim SDK

Source: ships with **dSPACE SimulationPackage v3.2** or later. Available from your dSPACE customer portal or via your dSPACE sales / support representative.

Place the SDK contents under `src/scenic/simulators/dspace/cosim/VeosCoSim_Client/` with the following structure:

```
VeosCoSim_Client/
├── client/
│   ├── x64/Release/include/VeosCoSim.h          (SDK header; ~11 KB)
│   ├── x64/Release/lib/VeosCoSimApplStatic.lib  (static link library)
│   ├── x64/Debug/include/VeosCoSim.h            (same header, debug build)
│   ├── x64/Debug/lib/VeosCoSimApplStatic.lib    (debug variant)
│   ├── x86/Release/...                          (same layout for 32-bit)
│   └── x86/Debug/...
├── examples/
│   ├── client/
│   │   ├── VeosCoSimTestClient.cpp              (vendor sample, reference only)
│   │   ├── VeosCoSimTestClient.h
│   │   ├── ClientServerTestHelper.cpp
│   │   ├── ClientServerTestHelper.h
│   │   ├── Generator.cpp
│   │   └── Generator.h
│   ├── cosim_server_scenic.bsc                  (BSC for the Scenic CoSim role)
│   ├── Example1.bsc                              (vendor example BSCs)
│   ├── Example2.bsc
│   ├── GenerateLinuxOsa.bat                     (build the OSA on WSL)
│   ├── GenerateWindowsOsa.bat                   (build the OSA on Windows)
│   └── GenerateVeosCoSimBscs.bat                (invokes the BSC generator)
└── bscgenerator/
    ├── bin/
    │   ├── VeosCoSimBscGenerator.exe            (BSC builder; ~75 KB)
    │   └── Newtonsoft.Json.dll                  (BSC builder dependency)
    └── content/
        ├── VeosCoSim.h                          (header for the BSC adapter)
        ├── VeosCoSimAdapter.c                   (BSC adapter source)
        ├── VeosCoSimAdapter.h
        └── VeosCoSimAppl.dll                    (runtime DLL)
```

### 2. dSPACE CoSim ASM bus reference

Place under `src/scenic/simulators/dspace/cosim/reference/`:

```
reference/
└── ASMBus.h    (ASM bus interface reference header; ~63 KB)
```

### 3. dSPACE XIL API .NET demo helper

The MAPort wrapper (`src/scenic/simulators/dspace/maport/connection.py`) imports `convertIBaseValue` from a dSPACE-bundled demo helper. Source it from your XIL API install:

```
C:\Program Files\dSPACE XIL API .NET <version>\Demos\MAPort\Python\DemoHelpers.py
```

Copy to:

```
src/scenic/simulators/dspace/maport/DemoHelpers.py
```

The dSPACE XIL API .NET assemblies themselves register in the Windows GAC when you install the XIL API package; no manual file copying is required for the .NET side.

## Build the IPC bridge

Once `VeosCoSim_Client/` is populated, build the IPC-enabled CoSim bridge from a Visual Studio Developer Prompt:

```powershell
cd src\scenic\simulators\dspace\cosim\veos_cosim_ipc_bridge
.\build_client.bat
```

This produces `client/build/VeosCoSimTestClientIpc.exe`, which Scenic launches automatically when `launch_veos_ipc_client=True` is set on `DSpaceSimulator`.

## Verify

After all three groups of files are in place, run:

```powershell
python -c "from scenic.simulators.dspace.maport.connection import MAPortApp; print('vendor setup OK')"
```

Expected output: `vendor setup OK`. If you see `ModuleNotFoundError: No module named 'scenic.simulators.dspace.maport.DemoHelpers'`, the demo helper is missing (item 3 above).

## Licensing

All vendor files listed above are © dSPACE GmbH and ship under the dSPACE SDK license accompanying your dSPACE installation. They are **not** covered by this repository's license. Redistributing them outside your licensed customer relationship requires explicit permission from dSPACE.

If you do not have a dSPACE license but are interested in this integration academically: the Python wrapper code in `src/scenic/simulators/dspace/` is fully readable, and `cosim/FINDINGS.md` documents the CoSim protocol, VEOS switch wiring, MANEUVER_START handshake, and the ART vs Scenic-ego deployment topology in detail. The paper describing this work also covers the design at architectural granularity.

## Contact

For SDK access, licensing terms, or version-compatibility questions, contact dSPACE directly:

- **Support portal**: https://www.dspace.com/en/pub/home/support.cfm
- **Sales**: your local dSPACE sales representative
- **Academic / research access**: ask your dSPACE rep about academic licensing programs

For questions about this Scenic integration specifically (separate from dSPACE's SDK), open an issue on this repository or contact the author.
