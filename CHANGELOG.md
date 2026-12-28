# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com),
e este projeto adere ao [Versionamento Semântico](https://semver.org).

## [Unreleased]

### Adicionado
- **`docs/09_ENREDO_e_personagens.md`:** Enredo e personagens, com aviso de *spoilers* e de tema sensível.
- **`docs/08`:** História dos dragões, Guerreira Mártir e Ordem Secreta, Império, geografia, clima e camadas de verdade.
- **Alfa (`docs/06`):** Itens buscados, fóssil, resgate da vila e Sargento como chefe.
- **Pendências:** V-10 a V-14, N-06 a N-13 e A-14 a A-19.
- **Localização:** Alfa ao menos em inglês; tradução para pt-BR em estudo (`PENDENCIAS.md` A-12).
- **Pendências:** V-09, A-12 e A-13.
- **`game/data/`:** Inclusão dos dados do projeto RPG Maker MZ (`*.json`), ainda majoritariamente no padrão da engine.
- **Tipos de dano:** *Cortante*, *Perfurante* e *Concussão* definidos como Tipos de Elementos, IDs `10` a `12` (`docs/02`, `05`, `07`).
- **Pendências:** Novos itens V-06 a V-08, N-05 e A-09 a A-11.
- **`PENDENCIAS.md`:** Registro de decisões validadas, não validadas e em aberto.
- **Protagonista:** Criado no início do jogo (classe, atributos e perícias); grupo de no máximo 4, com até 3 companheiros.
- **Taxonomia:** Reservada a switch `0006: SW_Local_Sabotage`.

### Alterado
- **Roteiro da alfa (`docs/03`, `04`, `06`):** Início na ilha, destruição da vila e partida em nau-voadora.
- **`docs/05`:** Mapas da vila, da vila atacada e do fundo das ruínas renomeados ou adicionados.
- **Terminologia (`docs/04`, `08`, `README.md`):** "Aeronave" passa a "nau-voadora".
- **Idioma técnico:** Taxonomia (Switches, Variables, Common Events, mapas e placeholders) e nomes de elementos passam para inglês (`docs/05` a `08`).
- **Companheiros:** 4 disponíveis na alfa (um por arquétipo), grupo de no máximo 4 (`docs/05`, `06`, `07`, `README.md`, N-05).
- **Sistema de batalha (`game/data`):** *Side-View* ativado.
- **Grupo inicial (`game/data`):** Apenas o protagonista.
- **Armas e atores (`game/data`):** Tipos de dano aplicados às armas padrão (validação final pendente); atores com classes e equipamentos iniciais atualizados.
- **`docs/05` e `06`:** Classes delimitadas à alfa; Switches, Variables e Common Events passam a ser criados de forma incremental.
- **`docs/05`:** Removido o ID de Estado `15` do exemplo; IDs de Estados são apenas sugestões até a lista ser definida.
- **`docs/01` e `02`:** Estados citados marcados como exemplos; corrigida a contagem de decisões por turno.
- **`.gitignore`:** `game/data/*.json` passa a ser versionado; o restante de `game/` continua local.
- **`LICENSE.md`:** Delimitado o alcance da CC BY-NC 4.0 sobre `game/data`.
- **`docs/02`, `05`, `06`, `07`:** Grupo e protagonista atualizados; Estados, combos e variância de dano marcados como em aberto.

### Corrigido
- **`README.md`:** Passa a citar a CC BY-NC 4.0 (antes falava em "open source"); composição do grupo alinhada.
- **Crítico (`docs/07`):** Removidos efeitos sem suporte nativo no MZ (crítico garantido por State e dano crítico recebido).
- **Nomenclatura:** `VAR_Affinity_[Archetype]` e `CE_0001` a `CE_0005` padronizados.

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
