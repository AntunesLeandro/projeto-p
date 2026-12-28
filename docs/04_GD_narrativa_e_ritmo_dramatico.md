# 04_GD_narrativa_e_ritmo_dramatico.md
> **Escopo:** Estruturação de quests não-lineares, escrita objetiva para RPG Maker MZ, arcos dramáticos e ritmo emocional aplicados ao **Projeto P**.

---

## 1. Escrita Interativa e Design de Quests (Flint Dille & John Zuur Platten — *The Ultimate Guide to Video Game Writing and Design*)
Em um CRPG feito no RPG Maker MZ, a narrativa não deve interromper o jogo com longas cenas passivas; ela deve acontecer **através das escolhas do jogador**.

### Regra da Caixa de Texto Curta (Anti-*Wall of Text*)
* As janelas de diálogo nativas do MZ comportam **4 linhas** por caixa. Nunca empilhe mais de 2 ou 3 caixas seguidas de exposição pura sem devolver a agência ao jogador (uma escolha de fala, um teste de perícia ou movimento).
* **Mostre, não apenas conte (*Show, Don't Tell*):** Em vez de um NPC recitar a história das bordas aéreas por 10 parágrafos, faça o jogador encontrar um diário rasgado no acampamento (perícia *Conhecimento*), observar uma aeronave atracada com danos de vento ou ouvir boatos curtos na taverna à noite.

### Anatomia de uma Quest Ramificada (Estilo CRPG)
Toda *quest* (principal ou secundária) na alfa de **1h30** deve ser estruturada em três camadas:
1. **O Gancho (*Hook*):** Um problema imediato, humano e compreensível (ex: uma caravana de suprimentos desapareceu perto da falésia leste).
2. **Múltiplas Abordagens de Resolução:** O jogador pode resolver o problema de pelo menos 2 ou 3 maneiras distintas:
   * *Via Combate / Imposição (`ATK`):* Enfrentar os saqueadores diretamente.
   * *Via Furtividade / Ladinagem (`AGI`):* Infiltrar-se à noite e recuperar a carga sem ser visto.
   * *Via Investigação / Diálogo (`MAT` / `LUK`):* Descobrir que os "saqueadores" são refugiados famintos e negociar um acordo.
3. **Múltiplos Desfechos e Consequências Sistêmicas:** Cada resolução altera o estado do mundo:
   * Atualiza a variável de **Reputação / Disposição Local** (afetando preços e reações na vila);
   * Altera a **Afinidade dos Companheiros** no acampamento (ex: o Guerreiro aprova justiça direta; o Ladino aprova pragmatismo);
   * Adiciona uma **Tag de Feito** (*Switch*) que destrava comentários únicos em diálogos futuros.

---

## 2. Conflito, Motivação e Subtexto (Robert McKee — *Story*)
Para que a fantasia medieval clássica do **Projeto P** tenha peso e fuja de clichês vazios, todo personagem relevante (aliado ou antagonista) deve obedecer a três princípios:

* **Desejo vs. Necessidade:** Todo NPC ou companheiro recrutável tem um objetivo externo imediato (*Desejo*, ex: "Quero ouro para pagar uma passagem de aeronave") e um conflito interno mais profundo (*Necessidade*, ex: "Tenho medo de abandonar minha terra natal para o desconhecido além das nuvens").
* **Antagonistas com Lógica Própria:** O vilão ou obstáculo humano da alfa não age por "maldade pura". Ele acredita estar tomando a única decisão racional diante da escassez e dos perigos de viver nas bordas do continente plano.
* **Subtexto nas Conversas:** Os personagens raramente dizem exatamente o que sentem. Usar a perícia **Percepção (`LUK`)** nos diálogos permite ao jogador ler entrelinhas, detectar mentiras e abrir opções ocultas de conversa.

---

## 3. Ritmo Dramático e Alternância Emocional (Robin D. Laws — *Hamlet's Hit Points*)
Laws demonstra que histórias envolventes mantêm o público engajado alternando a polaridade emocional das cenas entre **Esperança/Ganho (`+`)** e **Medo/Perda (`-`)**, evitando tanto a monotonia quanto a exaustão sombria:

### Mapa de Ritmo para a Alfa de 1h30
1. **Abertura (`+` / Curiosidade):** Chegada à vila na borda do continente plano; beleza sublime do mar de nuvens durante o dia; primeiro recrutamento.
2. **Incidente Incitante (`-` / Tensão):** Um problema urgente surge (escassez, desaparecimento ou ameaça nas ruínas próximas); o grupo precisa partir.
3. **Exploração e Camaradagem (`+` / Descoberta):** Uso das perícias de campo na trilha, primeiro acampamento ao anoitecer, conversas de fogueira e *crafting*.
4. **Complicação / Emboscada (`-` / Perigo):** A noite traz ventos cortantes e inimigos patrulhando; um teste de diálogo ou armadilha testa os recursos do grupo.
5. **Clímax Tático (`--` -> `++`):** Confronto contra o chefe na masmorra (alto risco), seguido pela vitória e descoberta de uma pista maior sobre os mistérios do mundo.
6. **Fechamento da Alfa (`+` com Gancho `-`):** Retorno triunfante à vila (reputação e recompensas), mas com uma revelação final no **Diário Investigativo** apontando para os segredos além do horizonte.

---

## 4. Filosofia de *Fail Forward* (Falhas Benéficas)
* **Nunca punir o jogador com um beco sem saída:** Se o jogador falhar em um teste de diálogo (`1d20 + Atributo/5`), a história não para.
* **Recompensar o "Azarão":** Falhas devem abrir rotas alternativas interessantes — seja engatilhando uma cena cômica ou inesperada onde o NPC subestima o grupo, seja forçando uma fuga tática que revela uma passagem secreta na masmorra.

