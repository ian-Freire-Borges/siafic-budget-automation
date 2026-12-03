# SIAFIC Budget Automation

Estrutura inicial do aplicativo desktop Windows para importar despesas fixadas de uma planilha Excel e operar pela interface autorizada do SIAFIC.

| Pasta | Responsabilidade |
| --- | --- |
| [frontend](frontend/README.md) | Apresentação em React e TypeScript no renderer do Electron. |
| [backend](backend/README.md) | Domínio, casos de uso, processo principal do Electron e adaptadores locais. |
| [database](database/README.md) | Migrações e esquema do SQLite local. |

O renderer usa uma ponte IPC restrita no preload. O processo principal valida as chamadas e conecta os casos de uso aos adaptadores. O domínio permanece independente de Electron, SQLite e automação Windows.

Esta versão contém a estrutura do projeto. A prova técnica de leitura e o simulador ainda precisam ser implementados.
