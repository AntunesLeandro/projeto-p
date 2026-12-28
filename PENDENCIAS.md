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
| V-09 | ✅ | Idioma técnico | Banco de dados, dados técnicos e taxonomia em inglês; a documentação pode usar termos em português | 05 |
| V-10 | ✅ | Documentos | 08 é a bíblia do mundo; 09 é enredo e personagens (com aviso de spoilers); 06 é o recorte da alfa | 06, 08, 09 |
| V-11 | ✅ | Terminologia | "Nau-voadora" (plural "naus-voadoras") | todos |
| V-12 | ✅ | Roteiro da alfa | Ilha, trabalho anônimo, ruínas, vila destruída, escolha de quem salvar e fuga em nau-voadora | 04, 06 |
| V-13 | ✅ | Chefe da alfa | Sargento, incapacitado e sem morrer | 03, 06, 09 |
| V-14 | ✅ | Fóssil | Fica nas ruínas, com sinais de importância; bônus em Atletismo, Furtividade, Arcanismo e Percepção; sem efeito em combate; um obstáculo de cada no resgate | 06 |
| N-05 | ✅ | Grupo e companheiros | Grupo de no máximo 4 (contando o jogador). Disponíveis na alfa: 1 Guerreiro, 1 Mago, 1 Ladino e 1 Arqueiro (substitui A-06). Atores: 1 Reid, 2 Priscilla, 3 Gale, 4 Michelle; protagonista: 5 | 05, 06, README |
| N-01 | 🟡 | Versionamento | Publicar `game/data/*.json`. Arquivos já publicados; falta conferir o EULA do MZ quanto às entradas padrão do banco de dados | .gitignore, LICENSE |
| N-02 | 🟡 | Switch | `0006: SW_Local_Sabotage` (era usada no doc 07 sem ID reservado) | 05, 07 |
| N-03 | 🟡 | Crítico | Armadura Rachada via *Element Rate* (Perfurante); Desprevenido reduz DEF/EVA | 07 |
| N-06 | 🟡 | Vila | Destruição parcial (o autor considera total ou parcial) | 06 |
| N-07 | 🟡 | Tempo | 25 / 20 / 25 / 20 minutos | 06 |
| N-08 | 🟡 | Itens | Tabuleta na vila e peça de armadura na trilha, sem efeitos | 06 |
| N-09 | 🟡 | Bônus do fóssil | +2 por teste, via Switch temporária (ID a reservar) | 05, 06 |
| N-10 | 🟡 | Resgate | Obstáculos em duas decisões em pares | 06 |
| N-11 | 🟡 | Suborno | Recusar, fingir ou aceitar, todos levando à luta | 06 |
| N-12 | 🟡 | Exploração atenta | Ferimento antigo do Sargento e atalho até a nau-voadora | 06 |
| N-13 | 🟡 | Mandante | Irmã da Imperadora, só com pistas na alfa | 09 |
| A-01 | 🔴 | Estados e combos | Sugestões: Molhado, Em Chamas, Congelado, Eletrocutado, Envenenado, Sangrando, Atordoado, Cego. Definir também o destino de Coberto de Óleo, Armadura Rachada e Desprevenido, citados nos docs, e unificar Molhado/Encharcado | 01, 02, 05, 07 |
| A-02 | 🔴 | IDs de Estados | Reservar bloco na taxonomia depois de A-01 (o "Estado 15" é só exemplo) | 05 |
| A-03 | 🔴 | Variância de dano | Doc 02 indica 20–35%; doc 06 indica 25–40% | 02, 06 |
| A-04 | 🔴 | Atributos do protagonista | Método de criação: distribuição de pontos, conjuntos prontos ou padrão da classe com bônus | 06 |
| A-05 | 🔴 | Perícias do protagonista | Hoje o bônus é só `Atributo / 5`. Para o jogador escolher perícias, falta definir um bônus de treinamento ou outra regra | 06 |
| A-07 | 🔴 | Resolução | 816x624 ou 1280x720 | 05 |
| A-08 | 🔴 | Título | Nome definitivo do jogo ("Projeto P" é codinome) | 08 |
| A-09 | 🔴 | Balanceamento das perícias | Com classes padrão, o bônus `Atributo / 5` vai de +2 a +11 nos níveis 1–5 e favorece AGI e LUK. Ajustar curvas ou divisor antes de definir CDs | 05, 06 |
| A-10 | 🔴 | Armas da alfa | Lista ainda não definida; validar o tipo de dano de cada arma quando os itens forem criados e testados | 02, 05 |
| A-11 | 🔴 | Total de classes | Quantidade de classes do jogo completo (a alfa usa 4) | 06 |
| A-12 | 🔴 | Localização | Definido: a alfa sairá ao menos em inglês. Em aberto: tradução para pt-BR, em estudo de viabilidade técnica e esforço | README |
| A-13 | 🔴 | 4º companheiro | Com o grupo cheio, o companheiro restante fica indisponível, na reserva ou pode ser trocado? | 06 |
| A-14 | 🔴 | Parceria com dragões | Conciliar "curta duração" com evolução conjunta e viagens entre planos; definir se elas dependiam só dos dragões | 08 |
| A-15 | 🔴 | Guerra civil | Como foi apagada da memória popular e como o grupo chegaria ao plano distante | 08 |
| A-16 | 🔴 | Título do governante | O texto usa "rei" e "Imperadora"; definir a titulatura | 08, 09 |
| A-17 | 🔴 | Conspiração e Fratura | Detalhes do assassinato do rei e papel da Fratura do Firmamento | 08, 09 |
| A-18 | 🔴 | Motivo do ataque | Hipótese: apagar evidências sobre dragões e atribuir o ataque a uma tempestade | 06, 09 |
| A-19 | 🔴 | Tabuleta | Conteúdo da escritura e se Conhecimento a decifra em parte | 06 |
