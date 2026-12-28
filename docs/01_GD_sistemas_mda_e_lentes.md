# 01_GD_sistemas_mda_e_lentes.md
> **Escopo:** Fundamentos sistêmicos, experiência do jogador, polimento sensorial e disciplina de escopo aplicados ao **Projeto P** (RPG Maker MZ — 100% Recursos Nativos).

---

## 1. Framework MDA (Hunicke, LeBlanc & Zubek)
O modelo **MDA (Mechanics, Dynamics, Aesthetics)** divide o design de jogos em três camadas conectadas:
* **Mechanics (Mecânicas):** As regras, variáveis, comandos de eventos e sistemas fixos da *engine* (no nosso caso, estritamente nativos do RPG Maker MZ).
* **Dynamics (Dinâmicas):** Os comportamentos emergentes que surgem quando o jogador interage com as mecânicas em tempo real (ex: racionar suprimentos antes de entrar em uma área perigosa).
* **Aesthetics (Estéticas):** As respostas emocionais desejadas no jogador (Descoberta, Desafio, Fantasia, Narrativa, Camaradagem, Sensação, Expressão, Submissão).

### Regra de Ouro: Projetar de Trás para Frente (`A -> D -> M`)
Como as mecânicas base do RPG Maker MZ são fixas, **nunca comece criando habilidades ou eventos sem definir antes a Estética alvo**:
1. **Estética Alvo do Projeto P:** Priorizar **Descoberta** (explorar bordas aéreas, passagens alternativas e mistérios do mundo), **Desafio** (combate tático e testes de perícia com consequências) e **Camaradagem/Fantasia** (recrutar e depender de um grupo coeso em um mundo sublime).
2. **Dinâmica Desejada:** O jogador deve sentir que suas escolhas de preparação, composição de grupo e abordagem importam.
3. **Mecânica Nativa:** Traduzir a dinâmica para ferramentas padrão do MZ (*Switches*, *Variables*, *Common Events*, *Traits* e fórmulas nativas).

---

## 2. Lentes de Design (Jesse Schell — *The Art of Game Design*)
Sempre que uma nova *quest*, mapa, receita de *crafting* ou encontro for projetado, auditar a ideia usando estas lentes críticas:

* **Lente #1 — A Lente da Essência:** Qual é a experiência central desta cena ou mecânica? Se ela não reforça a exploração tática, a sobrevivência ou a atmosfera do mundo, corte-a.
* **Lente #7 — A Lente da Surpresa:** O que há de inesperado aqui? (Aplicada aos inimigos patrulhando, passagens ocultas e **Falhas Benéficas** nos diálogos).
* **Lente #31 — A Lente da Economia:** O ouro, os suprimentos de acampamento e os materiais de *crafting* têm utilidade real e escassez suficiente para gerar dilemas? Se o jogador sobra em recursos, a tensão desaparece.
* **Lente #37 — A Lente do Desafio:** O desafio exige pensamento (escolher o especialista certo, preparar óleos/buffs, atacar pelas costas) ou apenas repetição mecânica (*grinding*)?
* **Lente #65 — A Lente do Interesse Indireto:** Como o cenário guia o olhar do jogador sem setas na tela? (Marcos visuais, iluminação, trilhas).

---

## 3. Jogabilidade Significativa (*Meaningful Play* — Salen & Zimmerman)
Para que uma decisão seja significativa, ela precisa cumprir dois critérios:
1. **Discernibilidade (Clareza):** O jogador entende o que sua ação causou imediatamente (ex: o inimigo ficou *Encharcado* (Estado de exemplo, ver `PENDENCIAS.md` A-01), o guarda mudou de atitude, o gasto de suprimentos avançou o ciclo de Dia para Noite).
2. **Integração (Consequência Sistêmica):** A ação afeta o estado futuro do jogo (ex: variáveis de reputação local, afinidade de companheiros, desbloqueio de rotas alternativas).

*Aplicação no Projeto P:* Nenhuma escolha de diálogo ou perícia de campo deve ser cosmética. Mesmo uma falha deve alterar o estado narrativo ou tático (*Fail Forward*).

---

## 4. Curva de Aprendizado e Diversão (Raph Koster — *A Theory of Fun*)
* **Jogos são máquinas de ensinar padrões:** A diversão ocorre enquanto o cérebro está decifrando um sistema; o tédio surge quando o padrão se torna óbvio demais; a frustração surge quando o padrão é ilegível.
* **Aplicação no Projeto P:**
  * Evitar encontros repetitivos com inimigos idênticos que morrem apenas apertando "Atacar".
  * Variar a composição das tropas (*Troops*) para que cada grupo exija uma leitura diferente (ex: um inimigo blindado que exige *Demolição/Quebra de Defesa* ou combo elemental antes de receber dano pleno).

---

## 5. *Game Feel* e Polimento Nativo (*Juice* — Steve Swink)
Mesmo sem plugins gráficos, a resposta sensorial determina a qualidade percebida do jogo. Toda interação importante no RPG Maker MZ deve usar camadas nativas de feedback:
* **Impacto Físico:** *Screen Shake* (tremor de tela curto e intenso em golpes críticos, demolições ou ventos fortes nas bordas), *Flash Screen* (clarões rápidos em magias e trovões).
* **Ritmo de Cutscene e Diálogo:** Pausas curtas (`Wait: 10 a 20 frames`), balões de expressão (*Balloon Icons* sobre personagens) e mudanças de direção/passo antes de uma fala importante.
* **Camadas de Áudio:** Sincronizar efeitos sonoros (SE) de dados rolando, portas destrancando, passos e sons ambientes contínuos (BGS de vento nas falésias ou crepitar de fogueira no acampamento).

---

## 6. Disciplina de Escopo e Produção (Derek Yu — *Spelunky*)
* **Polir o básico antes de expandir:** É melhor ter uma alfa de **1h30** com 4 arquétipos bem definidos, 1 masmorra memorável e sistemas integrados do que um mapa gigante vazio e inacabado.
* **Sistemas Emergentes Simples:** Priorizar mecânicas pequenas que conversam entre si (ex: *Clima de Chuva* + *Magia de Raio* + *Estado Encharcado*, exemplo ainda não definido, ver `PENDENCIAS.md` A-01) em vez de criar subsistemas isolados que só funcionam em um único lugar.
* **Regra de Corte:** Se uma ideia exige gambiarras instáveis de eventos ou ameaça o prazo da alfa, simplifique-a para a solução nativa mais elegante.
