# Own Optimizer

Aplicativo desktop para otimização, debloat e manutenção do Windows, combinando interface moderna em React/TypeScript com rotinas automatizadas de sistema.

## Stack

- **Interface**: React, TypeScript, Vite, Tailwind CSS
- **Desktop & Automação**: Electron, PowerShell (`fix_electron.ps1`), Python (`setup.py`), WebSockets (`ws`)
- **Backend / Dados**: Supabase (`@supabase/supabase-js`), SQL migrations (`migration.sql`, `fix_permissions.sql`)

## Estrutura do Projeto

- `src/` — Interface e lógica principal da aplicação
- `directives/` & `execution/` — Fluxos e rotinas determinísticas de execução
- `scripts/` & `resources/` — Scripts auxiliares e recursos de empacotamento
- `tests/` — Testes do projeto

## Como Executar

```bash
npm install
npm run dev
```

## Build de Produção

```bash
npm run build
```