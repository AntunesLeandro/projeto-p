# 07_GDD_combate_crpg_e_reatividade.md
> **Escopo:** Mecânicas de combate tático *Turn-Based Side-View*, combos elementais, preparação pré-combate, itens únicos via *Traits*, sistema de Testes de Diálogo com Falhas Benéficas e reatividade do mundo no **Projeto P** (RPG Maker MZ — 100% Nativo).

---

## 1. Combate Tático em Visão Lateral (*Turn-Based Side-View*)
O combate do **Projeto P** utiliza o sistema *Turn-Based* clássico nativo do MZ em visão lateral (*SV Battlers* `9x6`), focado em sinergia entre os arquétipos do grupo e vantagem tática conquistada no mapa antes do confronto.

### Encontros Visíveis, Furtividade e Flanqueamento
* **Inimigos Visíveis no Mapa:** Eventos configurados com rotas de patrulha fixa ou movimentação aleatória delimitada. Não existem encontros aleatórios invisíveis (exceto emboscadas de acampamento).
* **Campo de Visão Simples:** Cada evento inimigo verifica uma linha reta frontal (3 a 4 *tiles* durante o **Dia**, reduzida para 1 a 2 *tiles* à **Noite**). Se o jogador entrar nessa linha sem sucesso em *Furtividade*, o inimigo inicia perseguição.
* **Sincronia de Direção (Ataque pelas Costas):** Antes de chamar o comando *Battle Processing*, o evento do inimigo compara a direção do jogador com a sua própria (`Player Facing == Event Facing`):
  * **Contato Pelas Costas:** Ativa `SW_Back_Attack = ON`. No Turno 0 da batalha, aplica o estado **Desprevenido** nos inimigos (reduzindo evasão/defesa no Turno 1) e toca som/animação de impacto.
  * **Contato Frontal (Inimigo alertado):** Combate padrão.

### Tipos de Dano de Armas
* **Cortante** (`Slashing`), **Perfurante** (`Piercing`) e **Concussão** (`Blunt`) são Tipos de Elementos aplicados às armas (ver doc 05).

### Combos Elementais e Superfícies (Estilo *Divinity: Original Sin 2*)
> **Em aberto:** a lista final de Estados e combos não foi decidida (`PENDENCIAS.md` A-01). Os itens abaixo são exemplos de referência.

Emulados nativamente usando **Estados (*States*)** combinados com **Fórmulas Ternárias** na caixa de dano das habilidades:
* **Estado `Encharcado` (aplicado por magia de Água ou clima de Chuva):**
  * Habilidades de **Raio** causam `+80%` de dano e aplicam chance de *Atordoamento*; habilidades de **Gelo** aplicam *Congelamento*; habilidades de **Fogo** têm dano reduzido e removem *Encharcado*.
* **Estado `Coberto de Óleo` (aplicado por item do Arqueiro/Artífice):**
  * Habilidades de **Fogo** detonam o óleo, causando dano massivo em área/alvo e removendo o estado.
* **Estado `Vulnerável / Armadura Rachada` (aplicado pelo Guerreiro):**
  * Aumenta o dano recebido de ataques do elemento *Perfurante* (*Element Rate* no State), usado por **Ladino** e **Arqueiro**.

### Efeitos Ambientais, Ambiente Interativo e Inspeção Tática
* **Clima e Sabotagem no Combate:** Ao iniciar a luta, o evento da *Troop* (Turno 0) verifica *Switches* globais de ambiente (`SW_Weather_Rain`, `SW_Weather_Dark`, `SW_Local_Sabotage`) e aplica automaticamente estados ocultos nos combatentes (ex: chuva aplica *Encharcado* em todos; sabotagem prévia via *Demolição* reduz o HP inicial ou a defesa do grupo inimigo).
* **Ambiente Interativo em Lutas de Chefe:** Arenas de chefes contêm alvos secundários na *Troop* (ex: *Pilar Instável*, *Braseiro de Óleo*, *Cristal Arcano*) que, ao serem atingidos por habilidades específicas, causam efeitos táticos no chefe (atordoamento, dano elemental em área ou remoção de escudo).
* **Inspeção Tática (Perícia *Conhecimento*):** Habilidade de custo zero/baixo em batalha (ou interação pré-combate) que exibe em janela de texto as fraquezas elementais, resistências e estado atual do inimigo analisado.

---

## 2. Preparação Pré-Combate e Itens Únicos
* **Estados Persistentes de Preparação:** Óleos de veneno (*Alquimia*), pedras de amolar (*Ferraria*) e refeições (*Artífice*) aplicam **Estados (*States*) configurados para não serem removidos ao fim da batalha**, durando até o próximo descanso ou um número determinado de passos.
* **Formação Tática:** Uso do comando nativo *Formation* do menu do MZ para posicionar o **Guerreiro** na linha de frente (com *Target Rate* elevado via equipamento/classe) protegendo o **Mago** e o **Arqueiro**.
* **Itens Únicos via *Traits* Nativos:** Armas, armaduras e acessórios especiais devem conceder efeitos mecânicos distintos na aba *Traits* (ex: *Add Skill*, *Attack State: Veneno*, *Element Rate*, *TP Charge Rate*) em vez de apenas aumentos lineares de ataque.

---

## 3. Sistema de Testes de Diálogo e Falhas Benéficas (*Fail Forward*)
O sistema social do **Projeto P** combina escolha estratégica de personagem com consequências narrativas dinâmicas:

### Mecânica de Execução (MZ Nativo)
1. **Abordagem por Atributo (Opção A):** Cada opção de teste na caixa `Show Choices` está vinculada ao atributo coerente com o tom da fala:
   * **`[ATK]`** — Intimidação, ameaça física, imposição.
   * **`[AGI]`** — Lábia rápida, blefe ágil, distração/prestidigitação verbal.
   * **`[MAT]`** — Argumentação lógica, etiqueta, conhecimento histórico/arcano.
   * **`[LUK]`** — Empatia, intuição de rua, leitura de intenções (*Percepção*).
2. **Transparência Estilo *Disco Elysium* (Opção B):** O texto da escolha exibe **apenas a tag do atributo** (ex: `[ATK] "Afaste-se antes que eu derrube esta porta."`), mantendo o número da **Classe de Dificuldade (`CD`) oculto** (definido iterativamente no desenvolvimento).
3. **Seleção Manual de Quem Fala (Opção B2):** Ao escolher uma opção com teste, o *Common Event* `CE_Manual_Dialogue_Check` abre uma janela perguntando **qual membro ativo da party** conduzirá a fala. Isso permite ao jogador mandar o especialista para maximizar a chance de sucesso **ou** arriscar um "azarão" propositalmente.
4. **Feedback Visual e Sonoro:** Toca o efeito sonoro (`SE`) nativo de **rolagem de dados**, calcula `1d20 + (Atributo_Escolhido / 5)` e exibe o resultado destacado na caixa de texto antes de ramificar a cena.

### Regra de Ouro: Falhas Benéficas (*Fail Forward*)
* **Nunca travar o progresso:** Falhar em um teste de diálogo **jamais** cria um beco sem saída.
* **Recompensando o "Azarão":** Em cenas-chave, a ramificação de falha (`Else`) entrega um desfecho alternativo produtivo ou inesperado — por exemplo:
  * Um personagem com `ATK` baixo falha em intimidar um guarda, mas parece tão inofensivo que o guarda baixa a guarda e deixa escapar uma senha;
  * Uma falha em enganar um contrabandista faz o NPC rir da audácia do grupo e oferecer um trabalho clandestino alternativo;
  * Uma falha gera uma fuga tática que revela uma passagem secreta na masmorra.

---

## 4. Reatividade do Mundo (Tags, Rotina Dia/Noite e Reputação)
* **Tags de Classe e Feitos:** Opções de diálogo exclusivas aparecem via *Conditional Branch* quando um arquétipo específico está no grupo (ex: `[Mago]`, `[Ladino]`) ou quando o jogador possui uma *Switch* de feito passado (`SW_Tag_[Feat]`).
* **Rotina Simples de NPCs (2 Estados — Dia vs. Noite):**
  * Todo NPC relevante possui **2 páginas de evento** controladas pela `0001: SW_Night_Time`:
    * *Página 1 (`OFF` — Dia):* Posição de trabalho, comércio aberto, diálogos cotidianos.
    * *Página 2 (`ON` — Noite):* Posição na taverna/residência, lojas fechadas, rumores secretos, guardas sonolentos e NPCs noturnos exclusivos.
* **Reputação / Disposição Local (`VAR_Local_Reputation`):**
  * Aumenta ao ajudar moradores e resolver *quests* de forma construtiva; diminui ao agir com hostilidade, falhar em crimes ou prejudicar a comunidade.
  * Afeta diretamente preços de lojas (via eventos condicionais de compra/venda), disponibilidade de descanso gratuito/descontos na taverna e a atitude inicial de NPCs na vila.
* **Afinidade de Companheiros (`VAR_Affinity_[Archetype]`):**
  * Cada decisão importante em *quests* e diálogos soma ou subtrai pontos de afinidade dos companheiros recrutados conforme seus valores morais, desbloqueando cenas exclusivas e sinergias durante o **Acampamento**.
