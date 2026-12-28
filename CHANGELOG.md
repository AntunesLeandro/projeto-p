# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com),
e este projeto adere ao [Versionamento Semântico](https://semver.org).

## [Unreleased]

### Adicionado
- **Documentação Base (`docs/`):** Adicionados os 8 documentos fundamentais de Game Design, Engenharia RPG Maker MZ (100% nativo), GDD da Alfa (~1h30) e Worldbuilding do **Projeto P**:
  - `01_GD_sistemas_mda_e_lentes.md`
  - `02_GD_matematica_e_design_rpg.md`
  - `03_GD_level_design_e_dungeons.md`
  - `04_GD_narrativa_e_ritmo_dramatico.md`
  - `05_MZ_manual_tecnico_e_taxonomia.md`
  - `06_GDD_alfa_sistemas_e_pericias.md`
  - `07_GDD_combate_crpg_e_reatividade.md`
  - `08_WORLDBUILDING_projeto_p.md`
- **Governança e Licenciamento:** Adicionado `LICENSE.md` sob licença **CC BY-NC 4.0** (uso, cópia, transferência e modificação livres exclusivamente para fins não comerciais), mantendo a exceção legal para os recursos proprietários do RPG Maker MZ.
- **Controle de Versão:** Configurado `.gitignore` para manter o diretório local do jogo (`game/`), recursos proprietários da *engine*, builds compactadas e arquivos temporários fora do repositório público.

### Alterado
- **Apresentação (`README.md`):** Atualizado com a visão geral do universo, pilares mecânicos de CRPG, status do desenvolvimento da alfa, termos de licenciamento não comercial (**CC BY-NC 4.0**) e notas de transparência e autoria.

### Removido
- **Licença Padrão:** Removido o arquivo `LICENSE` (GPL 3.0) gerado automaticamente na criação do repositório no GitHub para evitar conflito com o licenciamento não comercial definido em `LICENSE.md`.
