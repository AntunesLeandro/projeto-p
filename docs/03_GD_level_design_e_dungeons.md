# 03_GD_level_design_e_dungeons.md
> **Escopo:** Arquitetura espacial ortogonal (`48x48`), ritmo de fases, estrutura de masmorras e design de exploração não-linear aplicados ao **Projeto P** (RPG Maker MZ).

---

## 1. Arquitetura Espacial e Navegação (Christopher W. Totten — *An Architectural Approach to Level Design*)
Como o RPG Maker MZ utiliza visão superior ortogonal (`3/4`) sem minimapas nativos complexos, o próprio cenário precisa guiar o jogador naturalmente sem depender de setas na tela:

* **Marcos Visuais (*Landmarks*):** Todo mapa externo ou masmorra deve ter pontos de referência claros e distintos (ex: uma estátua antiga partida, uma fogueira de acampamento, uma árvore retorcida na beira do abismo de nuvens). O jogador deve conseguir se localizar apenas olhando para os *tiles* ao redor.
* **Linhas de Visão e Antecipação (*Prospect & Refuge*):**
  * **Prospect (Visão Ampla):** Usar elevações, pontes estreitas e falésias nas bordas do continente plano para mostrar ao jogador objetivos futuros ou segredos inacessíveis no momento (criando curiosidade imediata).
  * **Refuge (Abrigo):** Criar reentrâncias, pilares e sombras onde o jogador possa parar em segurança para observar a rota de patrulha de um inimigo visível antes de decidir se vai lutar, flanquear ou passar furtivamente.
* **Linguagem Ambiental Consistente:** Padronizar pistas visuais desde a primeira tela (ex: paredes rachadas sempre indicam *Imposição Física/Demolição*; runas brilhantes indicam *Conhecimento/Arcanismo*; marcas de pegadas ou brilho sutil no chão indicam *Percepção/Sobrevivência*).

---

## 2. Ritmo e Estrutura de Aprendizado (Scott Rogers — *Level Up!*)
Para manter o engajamento ao longo da **alfa de 1h30**, cada área ou masmorra deve seguir o ciclo clássico de ritmo:

### A Regra "Ensinar -> Testar -> Complicar"
1. **Ensinar (Em Segurança):** Apresentar uma mecânica de mapa ou perícia sem perigo imediato (ex: uma barreira de vinhas isolada que o Mago queima com *Arcanismo*, ou um inimigo solitário de costas ensinando o *Ataque Surpresa*).
2. **Testar (Com Risco Moderado):** Exigir o uso da mesma mecânica em uma situação real (ex: atravessar uma sala patrulhada usando *Furtividade* para alcançar uma alavanca).
3. **Complicar (Combinação Sob Pressão):** Unir duas ou mais mecânicas (ex: um inimigo patrulhando perto de uma parede rachada em clima de chuva, onde o jogador pode demolir a estrutura para sabotar o cenário antes de iniciar o combate).

### Controle de Pacing (Tensão vs. Alívio)
* Alternar momentos de alta tensão (masmorra escura, patrulhas densas, desgaste de HP/MP) com válvulas de escape (uma clareira segura para montar acampamento, uma sala de tesouro opcional ou o retorno à vila).
* Evitar mapas gigantescos e vazios: em RPG Maker MZ (`48x48`), um mapa deve ser compacto o suficiente para que o jogador encontre algo interessante (um NPC, um ponto de coleta, um inimigo ou uma pista) a cada **8 a 15 segundos** de caminhada.

---

## 3. Estrutura de Masmorras (*Five Room Dungeons* — Michael E. Shea / *DMG*)
Para a masmorra principal da alfa de **1h30**, aplicar o modelo de **5 Salas (ou 5 Zonas Temáticas)**, que garante variedade completa de gameplay sem inflar o escopo:

1. **Sala 1 — A Entrada e o Guardião:** Estabelece o tema visual do local (ex: ruínas antigas na borda do platô) e apresenta um obstáculo inicial com **múltiplas soluções** (ex: enfrentar o guarda de frente, flanqueá-lo pelas costas ou usar *Ladinagem/Atletismo* para entrar por uma passagem lateral).
2. **Sala 2 — O Quebra-Cabeça ou Desafio de Perícia:** Um encontro focado em exploração e raciocínio usando as **12 Perícias** e elementos do cenário (ex: criar uma ponte de gelo com *Arcanismo*, decifrar uma inscrição com *Conhecimento* ou desarmar armadilhas com *Ladinagem*), recompensando a curiosidade com um atalho ou recurso.
3. **Sala 3 — O Revés ou Complicação (*Setback*):** Uma reviravolta que aumenta a tensão (ex: uma ponte desaba, uma patrulha dupla bloqueia o caminho principal ou o clima muda para tempestade), incentivando o jogador a usar suprimentos ou procurar uma rota secundária.
4. **Sala 4 — O Clímax / Confronto com o Chefe:** Uma batalha tática em visão lateral (*Side-View*) que testa tudo o que foi aprendido, contendo **elementos de ambiente interativo** na arena (ex: pilares instáveis, braseiros ou poças d'água para combos elementais).
5. **Sala 5 — A Revelação e a Recompensa:** A resolução narrativa da masmorra (um item único com *Traits* especiais, uma pista crucial registrada no **Diário Investigativo** e o ganho de **Reputação Local** ao retornar à vila).

---

## 4. Regras de Ouro para Design Não-Linear (Estilo CRPG)
* **Regra das Múltiplas Chaves:** Nenhum obstáculo crítico da história principal pode depender exclusivamente de um único personagem ou atributo. Todo bloqueio deve oferecer pelo menos **2 caminhos de resolução** (ex: *Força Bruta [ATK]*, *Destreza [AGI]*, *Magia [MAT]*, *Percepção [LUK]* ou *Combate*).
* **Recompensar o Desvio:** Sempre que o jogador sair do caminho principal para testar uma perícia opcional (ex: quebrar uma parede falsa ou atravessar um trecho perigoso à noite), ele deve ser recompensado com materiais raros de *crafting*, ouro, suprimentos ou informações de *lore* sobre o mundo.
