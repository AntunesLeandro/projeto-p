# 05_MZ_manual_tecnico_e_taxonomia.md
> **Escopo:** Diretrizes técnicas estritas do **RPG Maker MZ** (100% nativo), especificações de áudio/vídeo, sintaxe de fórmulas, taxonomia de IDs, pipeline de construção e regras de otimização para **Claude Free + GitHub (conteúdo aberto não comercial)** no **Projeto P**.

---

## 1. Regras Absolutas da Engine e Fluxo de Trabalho
* **100% Recursos Nativos:** É estritamente **proibido** sugerir plugins externos (VisuStella, Yanfly, etc.) ou trechos de código JavaScript customizado (`Script Call` complexo). Toda mecânica deve ser resolvida usando o **Banco de Dados**, **Comandos de Eventos**, **Switches**, **Variables**, **Common Events**, **Self Switches** e **Traits** nativos do RPG Maker MZ.
* **Otimização para Claude (Plano Gratuito):** Responder de forma direta, modular e objetiva. Evitar repetir textos longos dos documentos de referência; entregar receitas de eventos passo a passo prontas para implementar.
* **Padrões GitHub & Releases:**
  * Usar *Conventional Commits* nas sugestões de versionamento (ex: `feat(quest): adiciona resolucao alternativa`, `fix(battle): ajusta formula de combo elemental`).
  * Versionamento semântico para releases gratuitas no GitHub (ex: `v0.1.0-alpha`).
  * **Proteção Legal (RTP):** O conteúdo autoral em `/docs` e `/game/data` é licenciado sob **CC BY-NC 4.0** (ver `LICENSE.md`); os *assets* e códigos-base do MZ (`/img`, `/audio`, `/effects`, `/fonts`, `/js`) não devem ser redistribuídos abertamente fora de builds compiladas no GitHub Releases.

* **Idioma:** Dados técnicos, banco de dados e taxonomia em **inglês**; a documentação do projeto pode usar termos em português. Equivalência das classes: Guerreiro = `Swordsman`, Mago = `Sorcerer`, Ladino = `Bandit`, Arqueiro = `Hunter`.

---

## 2. Especificações Técnicas Nativas (Vídeo, Áudio e Mapas)
* **Sistema de Batalha:** *Turn-Based* Clássico em Visão Lateral (*Side-View*).
* **Resolução e Quadros:** Base padrão `816x624` ou Widescreen `1280x720` (configurável nativamente em *System 2*), rodando a **60 FPS** estáveis.
* **Tilesets e Grade:** Tiles de `48x48` pixels. Uso das 4 camadas manuais nativas de mapa do MZ (`Camadas 1 a 4`) + camada de eventos.
* **Sprites de Combate Lateral (*SV Battlers*):** Folhas no formato nativo `9x6` (54 quadros), contendo as **18 animações padrão** de 3 quadros cada:
  1. *Walk* | 2. *Wait* | 3. *Chant* | 4. *Guard* | 5. *Damage* | 6. *Evade* | 7. *Thrust* | 8. *Swing* | 9. *Missile* | 10. *Skill* | 11. *Spell* | 12. *Item* | 13. *Escape* | 14. *Victory* | 15. *Dying* | 16. *Abnormal* | 17. *Sleep* | 18. *Dead*.
* **Efeitos Visuais Nativos:** Suporte nativo a partículas **Effekseer** (`.efkefc`) na aba *Animations*, além de *Tint Screen*, *Flash Screen*, *Shake Screen* e *Set Weather Effect* (Chuva, Tempestade, Neve).
* **Especificações de Áudio:**
  * Formatos suportados nativamente: **`.ogg`** (Vorbis) e **`.m4a`** (AAC).
  * **4 Canais Independentes:**
    * `BGM` (Background Music — músicas de tema, vila, masmorra, batalha; loop nativo via tags `LOOPSTART`/`LOOPLENGTH`).
    * `BGS` (Background Sound — sons ambientes contínuos, essencial para ventos das bordas aéreas, chuva e fogueira de acampamento).
    * `ME` (Music Effect — fanfarras curtas de vitória, descanso, subida de nível; pausa a BGM temporariamente).
    * `SE` (Sound Effect — efeitos pontuais: rolagem de dados, destrancar baús, golpes, passos).

---

## 3. Sintaxe Nativa de Fórmulas e Combos Elementais
Na caixa **Damage Formula** (Fórmula de Dano) do Banco de Dados do MZ, utilizar apenas variáveis e métodos nativos da *engine*:
* **Referências:** `a` = Atacante, `b` = Alvo, `v[x]` = Valor da Variável Global `x`.
* **Atributos:** `.hp`, `.mp`, `.tp`, `.mhp`, `.mmp`, `.atk`, `.def`, `.mat`, `.mdf`, `.agi`, `.luk`.
* **Fórmulas Ternárias para Combos Elementais / Estados:**
  * Sintaxe: `b.isStateAffected(ID_STATE) ? (COMBO_FORMULA) : (NORMAL_FORMULA)`
  * *Exemplo (Fogo em alvo Coberto de Óleo):* `b.isStateAffected(ID_STATE_OIL) ? (a.mat * 4 - b.mdf * 1.5) * 1.8 : (a.mat * 4 - b.mdf * 1.5)`
  * **IDs de Estados não definidos:** enquanto a lista completa de Estados não for definida (`PENDENCIAS.md` A-01 e A-02), não há IDs definitivos. Qualquer Estado ou ID de Estado citado na documentação é apenas sugestão ou exemplo. Substituir `ID_STATE_OIL` pelo número real ao implementar.
  * Para remover o estado após o combo, adicionar o efeito nativo *Remove State* na aba *Effects* da habilidade.

---

### Tipos de Dano (Elementos)
* Criados em *Database > Types > Elements*: **Slashing** (Cortante), **Piercing** (Perfurante) e **Blunt** (Concussão).
* Cada arma recebe seu tipo pela Trait *Attack Element*, no lugar de *Physical*. Se a arma mantiver os dois, o MZ usa o que causar mais dano no alvo.
* IDs: `10` Slashing, `11` Piercing, `12` Blunt (máximo de elementos: `12`).
* A lista de armas da alfa ainda não foi definida (`PENDENCIAS.md` A-10).

---

## 4. Taxonomia Padrão e Reserva de IDs (Banco de Dados)
Os blocos abaixo são reservas. Switches, Variables e Common Events são nomeados e criados aos poucos, conforme cada sistema for implementado; a lista final da alfa ainda está em aberto.

Para evitar conflitos ao expandir da alfa (1h30) para o jogo completo, todo ID criado deve seguir rigorosamente estes blocos e prefixos (sem acentos ou espaços em nomes técnicos):

### Switches Globais (`0001 - 0200`)
* **`0001 - 0020` (Sistema e Mundo):**
  * `0001: SW_Night_Time` (`OFF` = Dia, `ON` = Noite)
  * `0002: SW_Camping_Allowed`
  * `0003: SW_Weather_Rain` | `0004: SW_Weather_Dark`
  * `0005: SW_Back_Attack` (ativa vantagem no Turno 1)
  * `0006: SW_Local_Sabotage` (ambiente sabotado antes do combate)
* **`0021 - 0040` (Recrutamento e Party):** grupo de no máximo **4** (protagonista + 3). Na alfa há 4 companheiros disponíveis: 1 Guerreiro, 1 Mago, 1 Ladino e 1 Arqueiro.
  * `0021: SW_Ally_Warrior_Recruited`
  * `0022: SW_Ally_Mage_Recruited`
  * `0023: SW_Ally_Rogue_Recruited`
  * `0024: SW_Ally_Archer_Recruited`
* **`0041 - 0100` (Tags de Feitos e Main Quest):**
  * Prefixos: `SW_Tag_[Feat]` e `SW_MQ01_[Step]`
* **`0101 - 0200` (Pistas do Diário e Side Quests):**
  * Prefixos: `SW_Clue_[Name]` e `SW_SQ01_[Step]`

### Variables Numéricas (`0001 - 0100`)
* **`0001 - 0020` (Temporárias e Motor de Dados d20):**
  * `0001: VAR_Temp_d20_Roll` (rolagem `1..20`)
  * `0002: VAR_Temp_Attribute_Bonus` (`Atributo / 5`)
  * `0003: VAR_Temp_Total_Result` (`Dado + Bonus`)
  * `0004: VAR_Temp_Target_DC` (dificuldade do teste)
  * `0005: VAR_Temp_Check_Actor_ID`
  * `0006 - 0010`: Coordenadas `Player_X`, `Player_Y`, `Event_X`, `Event_Y`, `Direction`.
* **`0021 - 0040` (Reputação e Afinidade):**
  * `0021: VAR_Local_Reputation`
  * `0022: VAR_Affinity_Warrior`
  * `0023: VAR_Affinity_Mage`
  * `0024: VAR_Affinity_Rogue`
  * `0025: VAR_Affinity_Archer`
* **`0041 - 0100` (Estados de Quests Ramificadas):**
  * Prefixos: `VAR_QST_[Name]` (`0`=Não iniciada, `1`=Ativa, `2+`=Ramos de conclusão).

### Common Events (`0001 - 0030`)
* `0001: CE_Auto_Skill_Check` (pega maior atributo da party e rola d20)
* `0002: CE_Manual_Dialogue_Check` (permite escolher quem fala e rola d20)
* `0003: CE_Camp_System` (chamado pelo item *Kit de Acampamento*)
* `0004: CE_Investigation_Journal` (chamado pelo item *Diário de Aventura*)
* `0005: CE_Apply_Battle_Weather` (chamado no Turno 0 das Troops)

---

## 5. Hierarquia de Mapas e Ordem de Produção (*Pipeline*)

### Hierarquia de Mapas
* `000_SYSTEM_TEMPLATES` (Mapa oculto com *prefabs*: baú trancado, parede rachada, patrulha inimiga padrão, fogueira).
* `010_ALPHA_REGION` (Mapa externo principal)
  * `011_South_Isle_Village` (Hub seguro antes do ataque) -> filhos: `012_Village_Tavern`, `013_Village_Blacksmith`, etc.
  * `014_South_Isle_Village_Attacked` (cópia destruída da vila: resgate, chefe e nau-voadora)
  * `020_Cliff_Trail` (Exploração, coleta e recrutamento)
  * `030_Abyss_Ruins` (Masmorra *Five Room Dungeon*) -> filho: `031_Ruins_Depths` (fóssil e guardas).

### Ordem Obrigatória de Construção
1. **Fundação & Templates:** Reservar IDs, configurar *System 1/2* (*Turn-Based Side-View*) e montar `000_SYSTEM_TEMPLATES` + `CE_0001` a `CE_0005`.
2. **Greyboxing:** Montar todos os mapas da alfa com layout básico (sem decoração), implementar eventos da *Main Quest*, recrutamentos e obstáculos de perícias até o jogo ser zerável do início ao fim.
3. **Banco de Dados & Combate:** Configurar os 4 arquétipos (Níveis 1–5), habilidades, combos elementais, inimigos e chefe usando o *Battle Test*.
4. **Narrativa Secundária & Reatividade:** Implementar diálogos definitivos, *Falhas Benéficas*, rotina Dia/Noite dos NPCs e *Side Quests*.
5. **Polimento (*Juice* & Áudio/Vídeo):** Decorar *tilesets*, configurar BGM/BGS/SE, *Screen Shake*, balões e partículas Effekseer.
