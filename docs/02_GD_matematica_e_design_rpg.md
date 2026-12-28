# 02_GD_matematica_e_design_rpg.md
> **Escopo:** Matemática de progressão, economia interna, sinergia de combate por turnos e lições clássicas de JRPGs/CRPGs aplicadas ao **Projeto P** (RPG Maker MZ — Turn-Based Side-View).

---

## 1. Matemática e Balanceamento (*Game Balance* — Ian Schreiber & Brenda Romero)
O balanceamento em RPGs deve ser intencional, previsível e livre de *grinding* obrigatório. Na alfa de **1h30** (projetada para os **Níveis 1 a 5**), aplicam-se as seguintes diretrizes:

### Curvas de Progressão e Duração de Combate
* **Regra dos 3 a 5 Turnos:** Combates comuns contra patrulhas no mapa devem durar entre **3 e 5 turnos** se o jogador usar boas táticas (fraquezas elementais, ataque pelas costas, *buffs*), e no máximo **6 a 7 turnos** se usar apenas ataques básicos.
* **Curva de Experiência (XP):** Cada nível ganho na alfa (aproximadamente 1 nível a cada 18–20 minutos de jogo) deve representar um salto perceptível de poder, desbloqueando **1 habilidade nova marcante** ou melhoria de perícia.
* **Fórmulas de Dano Determinísticas vs. Variância:**
  * Preferir fórmulas subtrativas ou híbridas controladas no MZ (ex: `a.atk * 3 - b.def * 1.5`) em vez de multiplicações exponenciais que quebram o jogo com poucos pontos de atributo.
  * Usar a **Variância nativa (%)** (entre `20%` e `35%`; faixa em aberto, ver `PENDENCIAS.md` A-03) e a **Taxa de Acerto (%)** para emular a imprevisibilidade dos dados sem precisar rodar eventos matemáticos a cada golpe.

### Economia Fechada (Ouro, Suprimentos e Crafting)
* **Fontes (*Faucets*) vs. Sumidouros (*Sinks*):** Todo ouro ou material coletado deve ter um destino claro dentro da própria alfa.
* **Tensão de Recursos:** O jogador nunca deve ter dinheiro sobrando para comprar tudo nas lojas *e* descansar ilimitadamente em tavernas. Ele deve escolher entre:
  * Gastar **Ouro** para descanso seguro em taverna ou equipamentos melhores;
  * Gastar **Suprimentos** (coletados via *Sobrevivência* ou comprados) para acampar em campo aberto correndo risco de emboscada.

---

## 2. Design Sistêmico e Escolhas Táticas (*Designing Games* — Tynan Sylvester)
* **Anti-Estratégia Dominante:** Se apertar "Atacar" com os 4 personagens for sempre a opção mais eficiente, o sistema de combate falhou.
* **Economia de Ações e Turnos:** Como o combate é *Turn-Based* clássico com até 4 personagens, cada turno do jogador é um pacote de até 4 decisões. Os inimigos devem ter pontos fortes e fracos que exijam **preparação antes do dano**:
  * **Tipos de dano das armas:** *Cortante* (`Slashing`), *Perfurante* (`Piercing`) e *Concussão* (`Blunt`), criados como Tipos de Elementos. Fraquezas e resistências (*Element Rate*) devem variar entre inimigos para que a escolha da arma importe. A lista de armas da alfa está em aberto (`PENDENCIAS.md` A-10).
  * *Exemplo de ciclo tático (ilustrativo; estados em aberto, ver `PENDENCIAS.md` A-01):* Turno 1: Ladino aplica *Veneno* ou *Cegueira* / Arqueiro aplica *Óleo* -> Turno 2: Mago detona com *Fogo* (combo elemental) / Guerreiro executa golpe pesado aproveitando a defesa reduzida.
* **Estados (*States*) Significativos:** Buffs e debuffs devem ter impacto alto e duração curta (2 a 4 turnos) para que valha a pena gastar um turno aplicando-os em vez de causar dano direto.

---

## 3. Lições dos Clássicos 16-bit (*Reverse Design: FFVI & Chrono Trigger* — Patrick Holleman)
O RPG Maker MZ herda diretamente a estrutura dos JRPGs da era 16-bit. As análises de Holleman fornecem regras práticas para manter o ritmo alto:

* **Identidade Mecânica Única por Arquétipo (*Final Fantasy VI*):** Cada um dos 4 arquétipos (do protagonista ou de um companheiro) deve ter uma "assinatura" exclusiva em combate que nenhum outro consegue replicar facilmente (ex: Posturas de 1H/2H do Guerreiro, Combos Elementais do Mago, Furtividade/Crítico em alvos debilitados do Ladino, Disparo Marcado/Suporte tático do Arqueiro).
* **Eliminação de Encontros Vazios (*Chrono Trigger*):** Como os inimigos são visíveis no mapa, cada encontro posicionado pelo *level designer* deve ter um propósito (proteger um baú, guardar uma passagem ou testar uma nova sinergia do grupo). Evitar corredores cheios de inimigos repetidos apenas para gastar tempo.
* **Design de Chefes como Quebra-Cabeças Táticos:** O chefe final da alfa não deve ser apenas uma "esponja de HP". Ele deve possuir fases ou mecânicas que punam ataques cegos e recompensem a **Inspeção Tática** (*Conhecimento*) e o uso do **Ambiente Interativo** na arena de batalha.

---

## 4. Espírito CRPG Clássico (*The CRPG Book* — Felipe Pepe)
* **Preparação Supera Reação:** Inspirado nos CRPGs clássicos (*Baldur's Gate*, *Pathfinder*), vencer uma luta difícil começa **antes** do Turno 1:
  * Observar a patrulha inimiga no mapa;
  * Aplicar óleos, pedras de amolar e refeições de acampamento (*estados persistentes*);
  * Posicionar-se para **Ataque pelas Costas** (garantindo vantagem no Turno 1).
* **Itens com Identidade Própria:** Evitar progressão puramente linear de equipamentos (`Espada +1`, `Espada +2`). Priorizar itens únicos com **Traits** situacionais (ex: armas que aplicam sangramento, armaduras que dão resistência elemental às custas de agilidade ou acessórios que concedem uma habilidade extra).

