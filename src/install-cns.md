## Install CNS

HADDOCK is using [Crystallography & NMR System (CNS)](http://cns-online.org/v1.3/) as a core computing engine.
All CNS-based modules (`topoaa`, `topocg`, `rigidbody`, `flexref`, `emref`, `mdref`, `cgtoaa`, `emscoring`, `mdscoring`) run the same CNS executable.

### Pre-compiled binaries

haddock3 comes with pre-compiled CNS executables, installed automatically with `pip install haddock3`, for four architectures:

| System | Processor | Executable |
|---|---|---|
| Linux | Intel/AMD (x86_64) | `x86_64-linux.bin` |
| Linux | ARM (aarch64) | `aarch64-linux.bin` |
| macOS | Apple silicon (M1/M2/...) | `arm64-darwin.bin` |
| macOS | Intel | `x86_64-darwin.bin` |

They are located in the `haddock/cns/bin/` directory of the haddock3 installation and are built from the [haddocking/cns](https://github.com/haddocking/cns) repository, where they can also be downloaded from the [releases page](https://github.com/haddocking/cns/releases).
haddock3 always uses the executable matching your system, so there is no need to compile CNS yourself on these architectures.

To see which executable haddock3 will use:

```bash
python -c "from haddock.core.defaults import cns_exec; print(cns_exec)"
```

**DISCLAMER**:
By installing haddock3, you will download a compiled executable of CNS (Crystallographic and NMR System) which is free of use for non-profit applications.
For commercial use, it is your own responsibility to have a proper license.
For details refer to [the DISCLAIMER file](https://github.com/haddocking/haddock3/blob/main/DISCLAIMER.md) in the HADDOCK3 repository.

### Unsupported architectures: the `CNS_EXEC` environment variable

If haddock3 has no executable for your architecture, you need to compile CNS yourself (see below) and tell haddock3 where to find it with the `CNS_EXEC` environment variable:

```bash
# bash/zsh
export CNS_EXEC=/path/to/cns_solve_1.3/<your-architecture>/source/cns_solve-XXXXXXX.exe
# csh/tcsh
setenv CNS_EXEC /path/to/cns_solve_1.3/<your-architecture>/source/cns_solve-XXXXXXX.exe
```

To set it permanently, add this line to your shell startup file, or to the `activate` script of the virtual environment in which haddock3 is installed.
If neither a pre-compiled executable nor `CNS_EXEC` is found, haddock3 stops with:

```text
Please define the CNS binary location by setting the CNS_EXEC environment variable
```

`CNS_EXEC` is only used when there is no pre-compiled executable for the current architecture: on the four architectures above it is ignored.

When running on a cluster (`mode = "batch"` or `"mpi"`), the jobs use the executable found on the machine where haddock3 is started: it must be accessible from the compute nodes (e.g. on a shared file system), and the nodes must have the same architecture.
With `mode = "mpi"` on an unsupported architecture, `CNS_EXEC` must also be set in the environment of the MPI processes (`mpirun` normally passes on the environment of the shell that starts it). On the four supported architectures nothing needs to be set: haddock3 never sets `CNS_EXEC` itself, and does not need it there.

### Compiling CNS on your own

Please see the [up-to-date installation procedure of CNS here](https://github.com/haddocking/haddock3/blob/main/docs/pages/CNS.md), where you will find specific guides and troubleshooting sections.
The HADDOCK-patched CNS sources are also available in the [haddocking/cns](https://github.com/haddocking/cns) repository.

On one of the four supported architectures, to use your own executable instead of the pre-compiled one (for example a build with a new feature, or one compiled for your specific hardware), replace the corresponding file in `haddock/cns/bin/`:

```bash
# Given you have created a virtual env named .haddock3-env
python3.12 -m venv .haddock3-env
# and already installed haddock3
pip install haddock3
# Locate the pre-compiled executable used on your system
python -c "from haddock.core.defaults import cns_exec; print(cns_exec)"
# and replace it by your own executable, e.g. on Linux x86_64
cp my-own-cns-executable .haddock3-env/lib/python3.12/site-packages/haddock/cns/bin/x86_64-linux.bin
```

### Grid mode

With `mode = "grid"`, haddock3 always sends the pre-compiled Linux executable (`x86_64-linux.bin`) to the grid nodes, whatever the architecture of the machine running haddock3.
If that file is missing from the installation, grid mode is not available.

### The `cns_exec` parameter

Older configuration files may contain a `cns_exec` parameter. It never changed the executable used by the CNS modules, and it has been removed: recent haddock3 versions ignore it with a warning.
Use `CNS_EXEC` on unsupported architectures, as described above.
