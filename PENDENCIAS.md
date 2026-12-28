# Registro de Pendências e Decisões — Projeto P

**Status:** ✅ Validada (confirmada pelo autor) · 🟡 Não validada (proposta, aguarda aprovação) · 🔴 Em aberto (sem definição)

| ID | Status | Tema | Decisão / Questão | Docs |
|---|---|---|---|---|
| V-01 | ✅ | Engine | 100% nativo: sem plugins, sem JS customizado, assets oficiais | 05 |
| V-02 | ✅ | Licença | Conteúdo autoral sob CC BY-NC 4.0; RTP fora da licença | LICENSE |
| V-03 | ✅ | Protagonista | Criado no início do jogo, com classe, atributos e perícias à escolha do jogador | 06 |
| V-04 | ✅ | Grupo | Máximo de 4 (protagonista + até 3 recrutados) | 05, 06 |
| V-05 | ✅ | Escopo | Alfa de ~1h30, níveis 1–5 | 06 |
| V-06 | ✅ | Tipos de dano | Cortante, Perfurante e Concussão, criados como Tipos de Elementos | 02, 05, 07 |
| V-07 | ✅ | IDs de Elementos | `10` Cortante, `11` Perfurante, `12` Concussão | 05 |
| V-08 | ✅ | Classes da alfa | Guerreiro, Mago, Ladino e Arqueiro | 06 |
| N-01 | 🟡 | Versionamento | Publicar `game/data/*.json`. Arquivos já publicados; falta conferir o EULA do MZ quanto às entradas padrão do banco de dados | .gitignore, LICENSE |
| N-02 | 🟡 | Switch | `0006: SW_Sabotagem_Local` (era usada no doc 07 sem ID reservado) | 05, 07 |
| N-03 | 🟡 | Crítico | Armadura Rachada via *Element Rate* (Perfurante); Desprevenido reduz DEF/EVA | 07 |
| N-05 | 🟡 | IDs de classes e atores | Classes 1–4: Guerreiro, Mago, Ladino, Arqueiro. Atores 1: Protagonista; 2–5: companheiros na mesma ordem | 05, game/data |
| A-01 | 🔴 | Estados e combos | Sugestões: Molhado, Em Chamas, Congelado, Eletrocutado, Envenenado, Sangrando, Atordoado, Cego. Definir também o destino de Coberto de Óleo, Armadura Rachada e Desprevenido, citados nos docs, e unificar Molhado/Encharcado | 01, 02, 05, 07 |
| A-02 | 🔴 | IDs de Estados | Reservar bloco na taxonomia depois de A-01 (o "Estado 15" é só exemplo) | 05 |
| A-03 | 🔴 | Variância de dano | Doc 02 indica 20–35%; doc 06 indica 25–40% | 02, 06 |
| A-04 | 🔴 | Atributos do protagonista | Método de criação: distribuição de pontos, conjuntos prontos ou padrão da classe com bônus | 06 |
| A-05 | 🔴 | Perícias do protagonista | Hoje o bônus é só `Atributo / 5`. Para o jogador escolher perícias, falta definir um bônus de treinamento ou outra regra | 06 |
| A-06 | 🔴 | Companheiros | Com 4 arquétipos e 3 vagas: oferecer os 3 que o protagonista não é, ou os 4 para escolher 3? | 05, 06 |
| A-07 | 🔴 | Resolução | 816x624 ou 1280x720 | 05 |
| A-08 | 🔴 | Título | Nome definitivo do jogo ("Projeto P" é codinome) | 08 |
| A-09 | 🔴 | Balanceamento das perícias | Com classes padrão, o bônus `Atributo / 5` vai de +2 a +11 nos níveis 1–5 e favorece AGI e LUK. Ajustar curvas ou divisor antes de definir CDs | 05, 06 |
| A-10 | 🔴 | Armas da alfa | Lista ainda não definida; validar o tipo de dano de cada arma quando os itens forem criados e testados | 02, 05 |
| A-11 | 🔴 | Total de classes | Quantidade de classes do jogo completo (a alfa usa 4) | 06 |
