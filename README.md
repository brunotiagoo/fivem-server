# Distrito 5 — Servidor FiveM PT

Servidor de roleplay com componente forte de Crime Organizado / Máfia, para a comunidade portuguesa.

**Estado:** Em desenvolvimento (Fase 1.1 — Base ESX completa)

## Stack Técnica

- **Framework:** ESX Legacy 1.13.5
- **Database:** MariaDB (via XAMPP)
- **Inventário:** ox_inventory (em curso)
- **Biblioteca:** ox_lib
- **Painel:** txAdmin

## Setup Local (Desenvolvimento)

1. Clonar este repo para `C:\FiveMServer\server-data\`
2. Descarregar artefactos FiveM para `C:\FiveMServer\server\`
3. Instalar XAMPP, definir password MySQL
4. Criar BD `fivem_server` (collation `utf8mb4_general_ci`)
5. Importar SQL files do ESX (ver `[sql]/legacy.sql`)
6. Copiar `server.cfg.example` para `server.cfg`
7. Preencher credenciais no `server.cfg`
8. Arrancar via txAdmin

## Roadmap

Ver `BIBLIA.md` (documento de design completo).

## Licença

Privado — todos os direitos reservados.