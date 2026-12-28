# 08_WORLDBUILDING_projeto_p.md
> **Escopo:** Premissa visual, cosmogonia, geopolítica das bordas aéreas, mitologia e atmosfera estética do **Projeto P** (RPG Maker MZ — 100% Recursos Nativos).
> **Nota:** O título definitivo do jogo ainda não foi definido; utilizar exclusivamente o codinome **Projeto P** até segunda ordem.

---

## 1. Premissa Central e Adaptação Visual
* **Conceito Central:** Um universo composto por grandes massas de terra planas (semelhantes a platôs continentais gigantescos), com relevo interno próprio (vales, rios, montanhas e lagos), flutuando em um vasto espaço atmosférico de nuvens e correntes de vento.
* **Adaptação Visual no RPG Maker MZ:** A representação do mundo segue o padrão ortogonal (visão superior `3/4`) nativo da *engine*, valendo-se de falésias empilhadas, camadas de névoa/nuvens em *parallax* e céus profundos para evocar a sensação de altura monumental, abismo e escala sem depender de plugins 3D.

---

## 2. Cosmogonia e Astronomia
* **Arquitetura Cósmica:** O universo é composto por várias massas de terra planas, mais ou menos distantes entre si tanto verticalmente quanto horizontalmente.
* **Astros e Corpos Celestes:** Assim como no nosso universo, o espaço entre essas terras planas é preenchido por astros circulares que desempenham o papel de estrelas, luas e sóis.
* **A Perspectiva dos Habitantes (Desconhecimento e Mito):**
  * As informações sobre a existência de outros planos e o funcionamento real do universo são de **total desconhecimento do jogador, do protagonista e de seu grupo**, sendo parte central do folclore local e da descoberta progressiva da história.
  * Para o povo do mundo do protagonista, esses astros esféricos estão longe o suficiente da terra firme a ponto de não distinguirem seu formato esférico; ainda assim, são objetos constantes de curiosidade, estudo e mitologia (conectando-se diretamente à perícia **Conhecimento** e às pistas do **Diário Investigativo**).

---

## 3. Geopolítica, Navegação e as Bordas
* **Limitação das Aeronaves:** A aeronavegação existe e permite viajar entre o continente natal e as ilhas próximas dentro do mesmo plano. Contudo, não é possível cruzar espaços extremamente grandes (milhares de quilômetros) nem navegar entre diferentes planos, mantendo o restante do universo inacessível.
* **O Papel Estratégico e Simbólico das Bordas:** Como o mar de nuvens funciona como um oceano, as extremidades dos continentes planos atuam como **"costas aéreas"** vitais, perigosas e cercadas de mistério:
  * **Capitais e Fortalezas:** Construídas nas bordas por serem naturalmente seguras e fortificadas, controlando as rotas comerciais aéreas com as ilhas vizinhas e dependendo do interior agrícola para suprimentos (gerando tensões comerciais e econômicas úteis para *quests*).
  * **Prisões:** Instaladas nos penhascos mais extremos e isolados, onde o abismo de nuvens e os ventos cortantes servem como barreiras naturais intransponíveis.
* **Os Dragões:** São elementos **reais** dentro do *worldbuilding*, seres capazes de cruzar grandes distâncias e viajar literalmente entre os planos. Contudo, sua existência real também é de **desconhecimento do protagonista e de seu grupo**, possuindo forte peso simbólico e mitológico para os habitantes desse plano.

---

## 4. Estética, Atmosfera e Passagem de Tempo
* **O Sublime nas Alturas:** A atmosfera do mundo é marcada pelos ventos fortes das bordas, pelos desfiladeiros e falésias monumentais e pelo mar de nuvens que ora está calmo, ora está tempestuoso, produzindo imagens **sublimes** — ao mesmo tempo encantadoras e aterrorizantes, brutais e lindas.
* **Impacto Sensorial no MZ:** Utilizar canais `BGS` (sons ambientes de vento constante, trovões distantes) e efeitos climáticos nativos (*Tint Screen* e *Set Weather Effect*) para reforçar a transição entre a calmaria do interior e a vertigem das bordas.
* **Ciclo de Dia e Noite (`SW_Periodo_Noite`):** A passagem do tempo (acionada pelo sistema de descanso) transforma a paisagem e a relação psicológica e tática dos habitantes com o abismo e o céu:
  * **Durante o Dia (`OFF`):** A luz revela a vastidão e a beleza imponente das falésias, dos rios internos e do mar de nuvens que contorna o continente; rotas aéreas operam e o comércio das bordas está ativo.
  * **Durante a Noite (`ON`):** A escuridão intensifica o mistério dos astros distantes no firmamento e torna a presença dos ventos cortantes e do vazio nas bordas ainda mais vertiginosa e ameaçadora; guardas ficam mais cautelosos, visibilidade reduz e criaturas noturnas se aproximam das encostas.

---

## 5. Diretrizes de Escrita para NPCs e Lore
* **Regra da Perspectiva Limitada:** Nenhum NPC comum deve explicar a natureza cósmica real do universo ou confirmar a existência real de dragões interplanares. Todo comentário sobre o céu, as bordas ou os dragões deve soar como **superstição, fé, relato de marinheiro aéreo ou teoria acadêmica incompleta**.
* **Recompensando a Curiosidade:** Textos antigos, ruínas nas bordas e observações astronômicas decifradas via **Conhecimento (`MAT`)** ou **Percepção (`LUK`)** devem plantar sementes sutis dessa verdade maior no **Diário de Aventura** sem entregá-la de mão beijada durante a alfa.
