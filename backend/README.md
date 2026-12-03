# Backend local

O processo principal do Electron reúne os casos de uso e os adaptadores. A aplicação depende do domínio e de contratos internos. Os adaptadores de Excel, SQLite e automação Windows implementam esses contratos. O backend roda no desktop, sem servidor HTTP.

Quando houver implementação, organize o código em `src/domain`, `src/application`, `src/infrastructure` e `src/main`. O adaptador nativo C# fica em `native/windows-automation` quando a prova técnica justificar seu uso.
