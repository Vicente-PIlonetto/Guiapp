[English](README.md) · **Português (Brasil)**

# GUIapp

Aplicação web modular para análise, validação, correção e reparo de arquivos. O frontend usa React/Vite e o backend usa Python/FastAPI. Os códigos existentes em `modules/` foram preservados e são executados por runners controlados.

![GUIapp depois de analisar um log com o módulo de NFS-e](docs/img/job.png)

*Captura real de uma execução local: o módulo de log NFS-e processando o log de exemplo de `modules/Analise_LogNFSE/`.*

> **Nome:** o projeto se chama GUIapp. O pacote Windows e alguns identificadores internos ainda usam o nome antigo, GUINAPP (`GUINAPP.exe`, `guinapp-frontend`).

## Motivação

No suporte técnico a sistemas de gestão, os mesmos casos voltam sempre: conferir os totais de impostos de um XML de NF-e, achar os erros num log de NFS-e, ressincronizar uma nota autorizada na SEFAZ que não ficou como autorizada na base local, ou reparar uma base Firebird danificada. Cada caso tinha um programa em C ou um `.bat` separado. O GUIapp mantém esses programas como estão e os executa por uma interface web controlada, acessível de qualquer máquina da rede.

O projeto está em desenvolvimento.

## Estrutura

- `frontend/`: interface React com tema escuro, upload por clique ou drag and drop, status de jobs, logs resumidos e downloads.
- `backend/`: API FastAPI, registro de módulos, controle de jobs, upload seguro e runners.
- `modules/`: códigos C existentes, binários Windows históricos e `Makefile` Linux.
- `storage/`: uploads, processamento, backups, resultados e logs.
- `tui.py`: menu simples para operar no servidor Linux.

## Módulos

- `analise-xml-nfe`: compila `modules/Analise_xml/src/main.c`, aceita `.xml` e gera `relatorio.txt` com a soma das tags de impostos por grupo (ICMS, IPI, PIS, COFINS, II, ISSQN, DIFAL, devolução, IBS/CBS) ao lado dos totais da nota (`vTotTrib`, `vNF`).
- `analise-log-nfse`: compila `modules/Analise_LogNFSE/src/main.c`, aceita `.log`/`.txt` e gera `resultado.txt` com cada linha que contém `Exception` ou `Erro` e as três linhas seguintes.
- `autoexec-automation`: compila `modules/Autoexec_automation/src/generator.c`, aceita `.xml` e gera `autoexec.sql`, o `UPDATE` que marca a venda como autorizada na base local com o protocolo e o XML da nota.
- `reparo-base-firebird`: usa `gfix` e `gbak` no Linux, aceita `.fdb`, cria backup e repara apenas uma cópia.
- `analise-xml-nfce`: registrado como indisponível na `main` porque `src/main.c` está vazio.

![Tela de seleção de módulos](docs/img/home.png)

## Tecnologias

| Área | Escolha |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn, python-multipart, python-dotenv |
| Ferramentas | C, compilado com GCC e Make no Linux |
| Banco de dados | `gfix` e `gbak` do Firebird |
| Frontend | React, Vite, lucide-react |
| Empacotamento | Script Bash para Linux (apt, dnf, yum, pacman ou apk), PowerShell + PyInstaller para Windows |

## Arquitetura

```text
frontend/ (React)  ──HTTP──>  backend/main.py (FastAPI)
                                 ├── module_registry.py   módulos, extensões aceitas, ativo ou não
                                 ├── storage.py           pastas por job
                                 ├── job_store.py         estado dos jobs em memória
                                 └── runners.py           um runner por módulo
                                        └── subprocess ──> modules/build/<ferramenta>  ou  gfix / gbak
```

1. `POST /api/uploads` grava o arquivo em blocos de 1 MB, confere a extensão e respeita o `MAX_UPLOAD_MB`.
2. `POST /api/jobs` move o upload para as pastas do job e inicia o runner em segundo plano.
3. O runner copia a entrada para `processing/`, chama a ferramenta com uma lista de argumentos (sem shell) e registra cada comando e sua saída no log do job.
4. O frontend consulta `GET /api/jobs/{id}` e libera o relatório e a saída para download ao final.

## Instalar

```bash
cp config.example.env .env
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cd frontend
npm install
cd ..
```

Dependências Linux esperadas:

```bash
sudo apt install build-essential make nodejs npm
sudo apt install firebird-utils
```

O nome do pacote Firebird pode variar conforme a distribuição. Ajuste `GFIX_BIN` e `GBAK_BIN` no `.env` se necessário.

Instalação geral automatizada em Linux:

```bash
chmod +x setup_linux.sh
./setup_linux.sh
```

O script tenta detectar `apt`, `dnf`, `yum`, `pacman` ou `apk`, instala dependências base, prepara Python, compila os módulos C e gera o build do frontend.

Se você já instalou os pacotes do sistema:

```bash
SKIP_SYSTEM_DEPS=1 ./setup_linux.sh
```

## Compilar módulos C

```bash
make modules
```

Os binários Linux são gerados em `modules/build/`. Os `.exe` existentes são históricos do Windows e não são usados no servidor Linux.

## Iniciar

Backend:

```bash
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

Frontend em desenvolvimento:

```bash
cd frontend
npm run dev -- --host 0.0.0.0
```

TUI:

```bash
python tui.py
```

A TUI permite iniciar, parar, reiniciar, ver status, configurar porta/storage, ver logs, compilar módulos C e checar dependências.

## Gerar EXE para Windows

No Windows, execute:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows_exe.ps1
```

Para gerar em uma porta específica e permitir acesso por outros PCs na rede:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows_exe.ps1 -Port 8010 -HostAddress 0.0.0.0
```

O pacote fica em:

```text
dist\GUINAPP\GUINAPP.exe
```

Ao abrir o EXE, ele inicia o servidor local. O frontend React buildado e os binários C ficam empacotados junto da aplicação. As ferramentas Firebird Windows encontradas em `modules/Reparo de base` são copiadas para `dist\GUINAPP\firebird`.

Em outro PC da rede, acesse pelo IP do servidor:

```text
http://IP_DO_SERVIDOR:8010
```

No pacote Windows atual, o navegador não abre automaticamente; use `GUINAPP-TUI.exe` para iniciar/parar e ver a URL.

## Tailscale Funnel

A aplicação aceita porta configurável por `APP_PORT`. Depois de iniciar o backend na porta desejada:

```bash
tailscale funnel 8000
```

O Tailscale não é configurado automaticamente pelo projeto. Veja as limitações abaixo antes de expor o servidor.

## Reparo Firebird

O arquivo `modules/Reparo de base/start.bat` foi mantido como referência histórica Windows. No Linux, o reparo é feito pelo backend:

1. O upload `.fdb` é salvo em `storage/uploads/<job_id>/`.
2. Uma cópia de processamento é criada em `storage/processing/<job_id>/`.
3. Um backup do original é criado em `storage/backups/<job_id>/`.
4. `gfix` valida e tenta reparar a cópia.
5. `gbak` gera backup e restaura em novo `.fdb`.
6. A base reparada fica em `storage/results/<job_id>/repaired.fdb`.

O arquivo original enviado nunca é alterado diretamente.

## Testes

Ainda não há testes automatizados. As ferramentas C podem ser conferidas manualmente com o log de exemplo em `modules/Analise_LogNFSE/`.

## Limitações conhecidas

- **Sem autenticação.** Quem alcança a porta pode enviar arquivos e baixar resultados. Use em rede confiável; expor pelo Tailscale Funnel torna o servidor público.
- O estado dos jobs fica em memória e se perde ao reiniciar o servidor (os arquivos em `storage/` continuam).
- O `config.example.env` usa as credenciais padrão do Firebird (`SYSDBA`/`masterkey`); troque-as em uso real.
- As dependências do frontend estão como `latest` no `package.json`, então uma instalação nova pode trazer versões diferentes das do `package-lock.json`.

## Roadmap

O trabalho em andamento está em outros branches e ainda não chegou à `main`:

- `prod`: módulo de análise de XML NFC-e, interface simplificada, `start.sh` que roda o servidor com ou sem Tailscale Funnel e gerador de logos.
- `homolog`: assistente SQL experimental que envia perguntas a um modelo local pelo Ollama e valida o SQL gerado contra um catálogo YAML do schema da base, além de uma ferramenta de exportação de schema do Firebird.
