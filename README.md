**English** · [Português (Brasil)](README.pt-BR.md)

# GUIapp

A small web application that puts support diagnostic tools behind one interface: pick a module, upload a file, download the report. The backend is Python/FastAPI, the tools are native C programs, and the frontend is React/Vite.

![GUIapp after analysing a log file with the NFS-e module](docs/img/job.png)

*Real screenshot of a local run: the NFS-e log module processing the sample log in `modules/Analise_LogNFSE/`. The interface is in Portuguese.*

> **Name:** the project is called GUIapp. The Windows build and some internal identifiers still use the older name, GUINAPP (`GUINAPP.exe`, `guinapp-frontend`).

## Overview

In technical support for Brazilian business software, the same kinds of cases come back again and again: checking the tax totals of an NF-e (electronic invoice) XML, finding the errors in an NFS-e (service invoice) log, re-syncing an invoice that was authorized by the tax authority but not marked as authorized in the local database, or repairing a damaged Firebird database. Each of these started as a standalone C program or Windows batch file. GUIapp keeps those programs as they are and runs them through a controlled web interface, so they can be used from any machine on the network.

The project is in development.

## Features

| Module | Input | Output | What it does |
| --- | --- | --- | --- |
| `analise-xml-nfe` | `.xml` | `relatorio.txt` | Sums the tax tags of an NF-e by group (ICMS, IPI, PIS, COFINS, II, ISSQN, DIFAL, returns, IBS/CBS) and prints them next to the invoice totals (`vTotTrib`, `vNF`) |
| `analise-log-nfse` | `.log`, `.txt` | `resultado.txt` | Pulls out each line containing `Exception` or `Erro` plus the three lines after it |
| `autoexec-automation` | `.xml` | `autoexec.sql` | Reads the protocol number, invoice number and XML of an authorized NF-e and generates the SQL `UPDATE` that marks the sale as authorized in the local database |
| `reparo-base-firebird` | `.fdb` | `repaired.fdb` | Validates and repairs a copy of a Firebird database with `gfix` and `gbak`; the original is never modified |
| `analise-xml-nfce` | `.xml` | | Registered but disabled on `main`, because its source file is still empty here |

Also included:

- upload by click or drag and drop, with progress, job status, a short log and downloads;
- a terminal menu (`tui.py`) to start, stop and restart the server, change the port and storage folder, read logs, build the C modules and check dependencies;
- a Windows package (`GUINAPP.exe` plus `GUINAPP-TUI.exe`) built with PyInstaller, which bundles the frontend, the compiled modules and the Firebird tools.

![Module selection screen](docs/img/home.png)

## Technology stack

| Area | Choice |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn, python-multipart, python-dotenv |
| Tools | C, built with GCC and Make on Linux; older Windows builds kept for reference |
| Database tools | Firebird `gfix` and `gbak` |
| Frontend | React, Vite, lucide-react |
| Packaging | Bash setup script for Linux (apt, dnf, yum, pacman or apk), PowerShell + PyInstaller for Windows |

## Architecture

```text
frontend/ (React)  ──HTTP──>  backend/main.py (FastAPI)
                                 ├── module_registry.py   modules, accepted extensions, enabled flag
                                 ├── storage.py           per-job folders
                                 ├── job_store.py         in-memory job state
                                 └── runners.py           one runner per module
                                        └── subprocess ──> modules/build/<tool>  or  gfix / gbak
storage/
  uploads/  processing/  backups/  results/  logs/
```

How a job runs:

1. `POST /api/uploads` streams the file to `storage/uploads/<id>/` in 1 MB chunks, checks the extension against the module and enforces `MAX_UPLOAD_MB`.
2. `POST /api/jobs` moves the upload into the job's own folders and starts the runner in the background.
3. The runner copies the input to `processing/`, calls the compiled C tool or the Firebird utilities with an argument list (no shell), and writes every command and its output to the job log.
4. The frontend polls `GET /api/jobs/{id}` and offers `/report` and `/output` for download when the job finishes.

The Firebird repair works on an isolated copy: it saves a backup of the original, runs `gfix -validate`, then `gfix -mend -full -ignore`, makes a `gbak` backup of the copy and restores it into a new `repaired.fdb`.

## Installation

```bash
cp config.example.env .env
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cd frontend && npm install && cd ..
```

System packages on Linux:

```bash
sudo apt install build-essential make nodejs npm
sudo apt install firebird-utils
```

The Firebird package name depends on the distribution; set `GFIX_BIN` and `GBAK_BIN` in `.env` if the tools are not on the `PATH`.

Or let the setup script detect the package manager, install the base dependencies, prepare Python, build the C modules and build the frontend:

```bash
chmod +x setup_linux.sh
./setup_linux.sh
SKIP_SYSTEM_DEPS=1 ./setup_linux.sh   # if the system packages are already installed
```

## Build

```bash
make modules                       # C tools in modules/build/
cd frontend && npm run build       # frontend in frontend/dist/, served by the backend
```

Windows package (run on Windows):

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows_exe.ps1
powershell -ExecutionPolicy Bypass -File .\build_windows_exe.ps1 -Port 8010 -HostAddress 0.0.0.0
```

The package is written to `dist\GUINAPP\`. Firebird tools found in `modules/Reparo de base` are copied to `dist\GUINAPP\firebird`. Use `GUINAPP-TUI.exe` to start and stop the server and see its URL; other PCs on the network can open `http://SERVER_IP:8010`.

## Usage

```bash
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000   # backend (also serves frontend/dist)
cd frontend && npm run dev -- --host 0.0.0.0                     # frontend in development mode
python tui.py                                                    # terminal menu
```

The port comes from `APP_PORT`. To reach the server from outside the network, Tailscale Funnel can be pointed at it (`tailscale funnel 8000`); the project does not configure Tailscale itself. Read the limitations below before doing that.

## Testing

There are no automated tests yet. The C tools can be checked by hand against the sample log in `modules/Analise_LogNFSE/` and against your own XML files.

## Known limitations

- **No authentication.** Anyone who can reach the port can upload files and download results. Keep it on a trusted network; exposing it with Tailscale Funnel makes it public.
- Job state lives in memory and is lost when the server restarts (files in `storage/` remain).
- `config.example.env` uses Firebird's default `SYSDBA`/`masterkey` credentials; change them for real use.
- Frontend dependencies are set to `latest` in `package.json`, so a fresh install can pull different versions than `package-lock.json` describes.
- The NFC-e module is disabled on `main`.

## Roadmap

Work in progress lives on other branches and is not on `main` yet:

- `prod`: the NFC-e XML analysis module, a simplified interface, a `start.sh` that runs the server with or without Tailscale Funnel, and a logo generator.
- `homolog`: an experimental SQL assistant that sends questions to a local model through Ollama and validates the generated SQL against a YAML catalog of the database schema, plus a Firebird schema export tool.

## License

No license file has been added yet.
