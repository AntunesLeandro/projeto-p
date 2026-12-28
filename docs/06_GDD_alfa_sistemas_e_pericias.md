# 06_GDD_alfa_sistemas_e_pericias.md
> **Escopo:** Definição da fatia vertical (Alfa de ~1h30), protagonista criado pelo jogador e recrutamento de até 3 companheiros, Matriz Simétrica de 12 Perícias, Sistema Híbrido de Dados, Acampamento estilo *Baldur's Gate 3* (ciclo Dia/Noite e Crafting) e Diário Investigativo do **Projeto P**.

---

## 1. Escopo da Alfa (Vertical Slice — ~1h30)
* **Objetivo:** Entregar uma experiência completa, fechada e altamente rejogável que demonstre a identidade de CRPG do **Projeto P** usando apenas recursos nativos do RPG Maker MZ.
* **Cenário:** Ilha periférica no extremo sul (ver `08_WORLDBUILDING_projeto_p.md`), onde o Império reforçou recentemente a presença militar. Guardas e o Sargento local são agressivos e os moradores não entendem o motivo.
* **Gancho:** O protagonista aceita um trabalho muito bem pago, de mandante anônimo, para procurar itens específicos na ilha e nas ruínas (enredo em `09_ENREDO_e_personagens.md`, com *spoilers*).
* **Motivação de partida:** A destruição da vila pelo Império, com perda de pessoas queridas.
* **Sentimento no fim da alfa:** Tristeza por deixar a terra natal, apreensão com o futuro, revolta pela perda, medo do Império e leve determinação.
* **Estrutura de Ritmo (90 minutos; divisão de tempo proposta, `PENDENCIAS.md` N-07):**
  * **00–25 min (Vila):** Criação do protagonista; vila pequena e viva, com comércio, habitantes e *quests* curtas que criam vínculo; primeiro companheiro; aceitação do trabalho.
  * **25–45 min (Trilha das Falésias):** Inimigos visíveis, obstáculos de perícia, mais 2 companheiros e primeiro **Acampamento** (virando Noite).
  * **45–70 min (Ruínas — *Five Room Dungeon*):** Exploração com múltiplos caminhos; o fóssil é o ponto alto; confronto com os guardas; fuga. A invasão é sempre descoberta (guardas mortos ou um guarda avisa o Sargento).
  * **70–90 min (Ataque, Chefe e Partida):** A vila é destruída (total ou parcialmente, N-06); o jogador salva quem puder, sem conseguir salvar todos; enfrenta o **Sargento**, que é incapacitado e não morre; o grupo foge em uma **nau-voadora**.

### Itens Buscados
| Item | Local | Efeito de jogo |
|---|---|---|
| Tabuleta com escrituras antigas, de aparência comum | Vila (proposta, N-08) | Nenhum |
| Peça pequena e quebrada de armadura antiga | Trilha (proposta, N-08) | Nenhum |
| Fóssil (dente ou garra) | Ruínas | Bônus em 4 perícias, sem efeito em combate |

* **Fóssil:** Aumenta levemente *Atletismo*, *Furtividade e Acrobacia*, *Arcanismo* e *Percepção* (valor proposto: +2, N-09). O evento do obstáculo liga uma *Switch* antes de chamar `CE_Auto_Skill_Check`; o *Common Event* soma o bônus se o grupo tiver o item e desliga a *Switch*.
* **Sinais de importância:** Música some e fica o vento (BGS), *Tint Screen*, som exclusivo de batida, balões nos personagens, *Flash*, *Shake* e pista destacada no Diário. O texto é curto e nunca confirma a origem do item.

### Resgate da Vila
* Um obstáculo para cada perícia favorecida pelo fóssil: *Atletismo*, *Furtividade*, *Arcanismo* e *Percepção*.
* Cada obstáculo oferece ao menos 2 abordagens e a falha cobra um preço sem travar o progresso.
* Proposta (N-10): agrupar em duas decisões de resgate, em pares; exemplos de alternativas e custos a definir.

### Confronto com o Sargento
* Vencer não salva a vila; apenas abre o caminho até a nau-voadora.
* Proposta (N-11): antes da luta, o Sargento oferece suborno (poupar sobreviventes e pagar) em troca dos itens; recusar, fingir aceitar ou aceitar leva à luta com custos diferentes.
* Proposta (N-12): quem explora com atenção descobre um ferimento antigo do Sargento (vantagem na luta) ou um atalho até a nau-voadora.

---

## 2. Grupo (Party), Arquétipos e Ficha Base de Personagem
* **Tamanho do Grupo:** No máximo **4 personagens**: o **protagonista** + até **3 companheiros** recrutados gradualmente.
* **Companheiros disponíveis na alfa:** 4 (1 Guerreiro, 1 Mago, 1 Ladino e 1 Arqueiro), independentemente da classe do protagonista.
* **Protagonista:** Criado no início do jogo, com classe, atributos e perícias escolhidos pelo jogador (método em aberto, ver `PENDENCIAS.md` A-04 e A-05).
* **Arquétipos (classes disponíveis na alfa):** O total de classes do jogo completo está em aberto (`PENDENCIAS.md` A-11); o banco de dados pode conter classes além destas.
  1. **Guerreiro (1 ou 2 Mãos):** Vanguarda física, controle de espaço, quebra de bloqueios e manutenção de armas.
  2. **Mago:** Controle elemental, manipulação arcana do cenário, leitura de textos antigos e encantamentos.
  3. **Ladino:** Infiltração, furtividade, desarme de armadilhas, ataque pelas costas e alquimia.
  4. **Arqueiro:** Dano à distância, sobrevivência, rastreio, percepção de segredos e fabricação de utilitários/munições.

### Estrutura Padrão de Ficha (Todo Personagem Jogável)
* **Identificação:** Nome, Arquétipo/Classe, Proficiência de Armas e *Assets* Nativos (*Face*, *Character* `3x4`, *SV Battler* `9x6`).
* **Recursos Vitais:** `HP` (Vida), `MP` (Mana), `TP` (Pontos Técnicos).
* **Os 4 Atributos Pilares (Combate + Perícias):**
  * `ATK` (Ataque Físico / Força)
  * `AGI` (Agilidade / Destreza)
  * `MAT` (Ataque Mágico / Intelecto)
  * `LUK` (Sorte / Instinto)
* **Atributos Secundários:** `DEF` (Defesa Física) e `MDF` (Defesa Mágica).
* **Curva da Alfa:** Níveis **1 a 5** (1 habilidade nova marcante por nível).
* **Camada Narrativa:** Traço de personalidade, motivação pessoal (*Desejo vs. Necessidade*), variável de **Afinidade** (`VAR_Affinity_[Archetype]`, apenas companheiros) e diálogos exclusivos de acampamento.

---

## 3. Matriz Balanceada de 12 Perícias (3 por Atributo)
As perícias são divididas simetricamente entre os 4 atributos principais para impedir que um único personagem ou grupo incompleto domine todas as áreas. O bônus de qualquer perícia é calculado nativamente como **`Atributo / 5`** (arredondado para baixo pelo MZ). Na alfa, o fóssil soma um bônus extra em 4 perícias (seção 1).

### Bloco 1: Força / Ataque Físico (`ATK`) — *Afinidade: Guerreiro*
1. **Atletismo (Exploração):** Empurrar pilares pesados, arrombar portas emperradas, erguer grades e escalar obstáculos físicos.
2. **Imposição Física / Demolição (Interação Tática):** Quebrar paredes rachadas ou barricadas para abrir atalhos e sabotar o cenário antes de um combate.
3. **Ferraria (Crafting no Acampamento):** Reparar/melhorar armas, aplicar pedras de amolar (bônus temporário de dano físico) e forjar equipamentos básicos.

### Bloco 2: Agilidade (`AGI`) — *Afinidade: Ladino*
4. **Ladinagem (Exploração):** Destrancar baús e portas fechadas, desarmar armadilhas mecânicas e furtar chaves ou itens de NPCs.
5. **Furtividade e Acrobacia (Exploração Tática):** Atravessar linhas de visão inimigas sem ser detectado, saltar fossos estreitos e posicionar-se para ataques pelas costas.
6. **Alquimia (Crafting no Acampamento):** Destilar poções de cura, antídotos, óleos de veneno para armas e bombas de fumaça.

### Bloco 3: Ataque Mágico (`MAT`) — *Afinidade: Mago*
7. **Arcanismo (Exploração):** Manipular elementos no mapa (queimar barreiras de vinhas, criar pontes de gelo sobre rios) e dissipar selos mágicos.
8. **Conhecimento (Exploração & Tática):** Decifrar idiomas antigos, runas e tomos místicos espalhados pelo mundo, além de realizar **Inspeção Tática** em inimigos mágicos/desconhecidos.
9. **Escriba e Encantamento (Crafting no Acampamento):** Escrever pergaminhos de magia de uso único (permitindo que não-magos conjurem feitiços) e aplicar encantamentos elementais em armas (via troca por versões encantadas no banco de dados).

### Bloco 4: Sorte / Instinto (`LUK`) — *Afinidade: Arqueiro*
10. **Sobrevivência (Exploração & Acampamento):** Coletar suprimentos e ervas raras na natureza, rastrear pegadas ocultas e reduzir a chance de emboscadas noturnas ao acampar.
11. **Percepção (Exploração & Interação):** Detectar passagens secretas em paredes falsas, notar emboscadas antes de entrar em salas e identificar contradições ou mentiras em conversas.
12. **Artífice / Miscelânea (Crafting no Acampamento):** Fabricar munições especiais, armadilhas portáteis, gazuas, kits de reparo e preparar refeições que concedem *buffs* persistentes até o próximo descanso.

---

## 4. Sistema Híbrido de Dados (Exploração vs. Combate)
* **Fora de Combate (Perícias de Campo — Especialista Automático):**
  * Ao interagir com um obstáculo no mapa, o *Common Event* `CE_Auto_Skill_Check` verifica automaticamente qual membro **ativo e vivo na party** possui o maior valor no atributo exigido, toca o efeito sonoro (SE) de dados rolando, gera `1d20` (`Random 1..20`), soma `Atributo / 5` e compara com a Classe de Dificuldade (`CD`).
  * **Regra de Design:** Nenhum obstáculo crítico da história principal pode depender de apenas 1 perícia; oferecer sempre pelo menos **2 abordagens alternativas** (ex: *Ladinagem [AGI]* ou *Atletismo [ATK]*).
* **Dentro de Combate:**
  * O motor matemático nativo do RPG Maker MZ resolve os turnos, utilizando **Taxa de Acerto (%)** e **Variância de Dano (%)** elevadas (`25%–40%`; faixa em aberto, ver `PENDENCIAS.md` A-03) para emular rolagens de dados sem scripts externos.

---

## 5. Sistema de Descanso (Estilo *BG3*) e Ciclo Dia / Noite
* **Acionamento Ativo:** O jogador decide quando descansar, mediante pagamento de recurso:
  * **Em Campo Aberto:** Usado a qualquer momento fora de zonas proibidas através do item permanente **"Kit de Acampamento"** (chama `CE_Camp_System`). Consome **1 Suprimento** e possui chance de engatilhar uma **emboscada noturna** (reduzida pela perícia *Sobrevivência*).
  * **Em Tavernas (Cidades):** Descanso 100% seguro mediante pagamento em **Ouro**.
* **Hub de Atividades no Acampamento:** Antes de dormir, o jogador pode realizar ações de gestão:
  1. **Cozinhar e Crafting:** Usar *Ferraria*, *Alquimia*, *Escriba/Encantamento* ou *Artífice* conforme os especialistas presentes e materiais coletados.
  2. **Conversar com Companheiros:** Diálogos opcionais de fogueira baseados na `VAR_Affinity_[Archetype]` e nos eventos recentes da história.
* **Alternância Automática Dia / Noite:**
  * Todo descanso inverte a *Switch* global `0001: SW_Night_Time` (`OFF` = Dia -> `ON` = Noite; `ON` = Noite -> `OFF` = Dia) e ajusta a tonalidade de tela (*Tint Screen*) e sons ambientes (*BGS*).
  * **Impacto Sistêmico:** À noite, o campo de visão dos inimigos no mapa diminui (favorecendo *Furtividade*), mas inimigos mais perigosos patrulham as bordas e os NPCs das cidades assumem sua rotina noturna.

---

## 6. Diário de Aventura Investigativo
* Implementado via item chave permanente **"Diário de Aventura"** (usável no menu, chama `CE_Investigation_Journal`).
* Em vez de setas indicando objetivos, o diário exibe dinamicamente apenas as **Pistas** (`SW_Clue_[Name]`) descobertas pelo grupo através de diálogos, *Percepção* e *Conhecimento*, incentivando o jogador a conectar as informações por conta própria.
