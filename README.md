# PokeRun

O PokeRun é um jogo de terminal em Python que mistura **quiz de Pokémon** com mecânicas de **roguelike**. Você escolhe um Pokémon inicial e enfrenta oponentes respondendo perguntas. Cada vitória rende XP, e a meta é chegar ao **nível 100**. Uma derrota (sem proteção) encerra a jornada.

> Estado atual: jogo funcional, jogado inteiramente no console, sem dependências externas.

---

## Sumário

- [Requisitos](#requisitos)
- [Como executar](#como-executar)
- [Como jogar](#como-jogar)
- [Como o jogo funciona](#como-o-jogo-funciona)
  - [Batalhas](#batalhas)
  - [Experiência e níveis](#experiência-e-níveis)
  - [Oponentes e dificuldade](#oponentes-e-dificuldade)
  - [Cartas](#cartas)
  - [Itens](#itens)
  - [Pokémon Shiny](#pokémon-shiny)
  - [Salvamento por código](#salvamento-por-código)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Dados do jogo](#dados-do-jogo)
- [Testes e simulação](#testes-e-simulação)
- [Como contribuir com conteúdo](#como-contribuir-com-conteúdo)

---

## Requisitos

- **Python 3.8 ou superior**
- Nenhuma biblioteca externa: o projeto usa apenas a biblioteca padrão.

## Como executar

```bash
git clone https://github.com/art1meireles/PokeRun.git
cd PokeRun
python main.py
```

(Em alguns sistemas o comando é `python3 main.py`.)

Para reproduzir uma partida com os mesmos sorteios, informe uma semente:

```bash
python main.py --seed 123
```

## Como jogar

1. No menu inicial, escolha **1. Nova jornada** ou **2. Continuar com código**.
2. Numa nova jornada, escolha seu Pokémon inicial: Charmander, Squirtle, Bulbasaur, Pikachu ou Eevee.
3. Um oponente é sorteado e a batalha começa. Responda às perguntas digitando o **número** da alternativa e pressionando Enter.
4. Durante uma pergunta, digite **0** para abrir o menu de itens (quando você tiver algum utilizável).
5. Ao fim de cada batalha, pressione **Enter** para seguir ou **S** para salvar e sair (o jogo mostra seu código de salvamento).
6. Ao subir de nível, você pode receber cartas e itens (veja abaixo).
7. Chegue ao **nível 100** para vencer. Perder uma batalha normal causa **Game Over**, a menos que você use uma Segunda Chance.

## Como o jogo funciona

### Batalhas

- Cada batalha é uma sequência de perguntas de múltipla escolha (4 alternativas).
- Você **vence com 3 acertos** e **perde com 3 erros**.
- Vencer rende XP; perder encerra a jornada (exceto com Segunda Chance, ou contra um Shiny).
- As perguntas não se repetem dentro de uma dificuldade até o banco daquela faixa esgotar; depois o ciclo recomeça.

### Experiência e níveis

| Regra | Fórmula |
|---|---|
| XP total necessário para o nível *n* | `20 × n × (n − 1)` |
| XP base de uma batalha | `50 + 25 × nível do oponente` |
| XP final | `XP base × (1 + bônus das cartas)`, arredondado para baixo |

O nível máximo é **100**. Uma vitória pode fazer você subir vários níveis de uma vez.

### Oponentes e dificuldade

O oponente é um Pokémon sorteado de `dados/pokemon.json`, com um nível sorteado em duas etapas: primeiro uma **faixa** (com pesos), depois um nível dentro dela. As faixas dependem do seu nível atual, então o desafio acompanha o seu progresso.

Exemplo (jogador nos níveis 1–10): 25% de chance de oponente nível 1–5, 60% nível 6–10 e 15% nível 11–15.

O nível do oponente define a dificuldade base das perguntas:

| Nível do oponente | Dificuldade |
|---|---|
| até 10 | Iniciante |
| 11–25 | Fácil |
| 26–50 | Intermediário |
| 51–75 | Difícil |
| 76–100 | Expert |

Cada pergunta da batalha varia a dificuldade em torno da base: **40%** uma faixa abaixo, **50%** na própria faixa e **10%** uma faixa acima. Nas pontas (Iniciante e Expert) o deslocamento que sairia da escala fica na faixa da ponta.

### Cartas

Cartas são bônus passivos de XP. Você pode carregar **até 3** ao mesmo tempo, e os bônus se **acumulam**.

- **Ofertas:** a cada múltiplo de 5 níveis (exceto o 100) você recebe 3 opções. Cada opção é uma carta, com 10% de chance de ser um item.
- Se já tiver 3 cartas, escolher uma nova **substitui** uma das atuais; você também pode manter tudo como está.
- O jogo tem 24 cartas, entre elas:
  - **Especialistas por tipo** (18 tipos, como Água, Fogo e Planta): +10% de XP contra Pokémon daquele tipo.
  - **XP Extra:** +10% de XP em qualquer batalha.
  - **Estudioso:** +7% de XP em qualquer batalha.
  - **Conhecimento:** +5% de XP em qualquer batalha.
  - **Veterano:** +10% de XP contra oponentes de nível 26 ou mais.
  - **Mestre da Pokédex:** +15% de XP contra oponentes de nível 51 ou mais.
  - **Caçador de Elite:** +20% de XP contra oponentes de nível 76 ou mais.

### Itens

Você pode ter no máximo **1 de cada item**, e usar **no máximo 1 item por batalha**.

| Item | Efeito |
|---|---|
| Pular Pergunta | Troca a pergunta atual por outra, sem contar acerto nem erro. |
| Acerto Garantido | Conta um acerto imediatamente, sem precisar responder. |
| Eliminar Opções | Elimina duas alternativas erradas da pergunta atual. |
| Segunda Chance | Ao perder uma batalha, evita o Game Over (sem ganhar XP). É oferecida automaticamente após a derrota e não vale contra Shiny, que nunca causa Game Over. |

A Segunda Chance também é concedida como item de marco nos níveis **25, 50 e 75** (se você já tiver uma, não ganha outra).

### Pokémon Shiny

- Em cada jornada há **um encontro Shiny garantido**, num nível sorteado entre 10 e 95.
- Depois do garantido, cada batalha tem **1 chance em 128** de ter um Shiny.
- As perguntas contra um Shiny são mais difíceis (60% na faixa do oponente, 20% uma faixa acima, 20% duas faixas acima).
- **Perder para um Shiny nunca causa Game Over**: ele só escapa.
- Ao vencer, você recebe uma **recompensa sorteada** entre carta, item ou XP (5× o XP da batalha). Se carta e item não puderem ser concedidos, o XP vem em dobro (10×).

### Salvamento por código

Entre as batalhas você pode salvar e continuar depois, **em qualquer computador**, com um código de texto, sem arquivos de save. Exemplo:

```
PKRN-P42-S67-AGUFOGXPE-PS-0350
```

| Trecho | Significado |
|---|---|
| `PKRN` | Prefixo fixo |
| `P42` | Pokémon inicial (`P` = Pikachu) e nível (42) |
| `S67` | O Shiny garantido ainda vai aparecer no nível 67 (`SXX` = já apareceu) |
| `AGUFOGXPE` | Cartas, 3 letras cada (Água, Fogo, XP Extra); `0` = nenhuma |
| `PS` | Itens, 1 letra cada (Pular, Segunda Chance); `0` = nenhum |
| `0350` | XP parcial dentro do nível atual |

Letras dos iniciais: `C` Charmander, `S` Squirtle, `B` Bulbasaur, `P` Pikachu, `E` Eevee. Letras dos itens: `P` Pular, `A` Acerto Garantido, `E` Eliminar Opções, `S` Segunda Chance.

Para salvar, aperte **S** entre duas batalhas. Para retomar, escolha **Continuar com código** no menu e cole o código. O leitor ignora maiúsculas/minúsculas, aceita espaços no lugar de traços e recusa códigos inválidos explicando o motivo.

Só o **progresso** é guardado. Os sorteios depois de continuar são novos.

## Estrutura do projeto

```
PokeRun/
├── main.py          # Ponto de entrada e laço principal da jornada
├── batalha.py       # Regras de uma batalha (acertos, erros, itens)
├── interface.py     # Interface de console (toda a entrada e saída do jogo)
├── jogador.py       # Estado do jogador (Pokémon, XP, cartas, itens)
├── experiencia.py   # Fórmulas de XP e nível
├── oponentes.py     # Sorteio de oponentes, faixas de nível e dificuldades
├── perguntas.py     # Banco de perguntas, sorteio e mistura de dificuldades
├── cartas.py        # Cartas e cálculo de bônus de XP
├── itens.py         # Itens e quais podem ser usados em batalha
├── shiny.py         # Lógica dos encontros Shiny
├── salvamento.py    # Geração e leitura do código de salvamento
├── codigos.py       # Tabelas de letras usadas no código de salvamento
├── teste.py         # Testes automáticos e simulação de balanceamento
└── dados/
    ├── pokemon.json    # Pokémon (iniciais e oponentes) e seus tipos
    ├── perguntas.json  # Perguntas por dificuldade
    ├── cartas.json     # Cartas e seus efeitos
    └── itens.json      # Itens e seus efeitos
```

A lógica do jogo (`batalha.py`, `main.py`) conversa com a tela apenas por meio de um objeto `ui`. Por isso é possível trocar `InterfaceConsole` por outra interface, como o robô usado nos testes, sem mexer nas regras.

## Dados do jogo

O conteúdo fica em arquivos JSON na pasta `dados/`, então dá para ampliar o jogo sem mexer no código:

- **`perguntas.json`:** objeto com uma lista por dificuldade (`iniciante`, `facil`, `intermediario`, `dificil`, `expert`). Cada pergunta tem `pergunta`, `resposta` e uma lista `erradas` com 3 alternativas. Hoje são mais de 2.500 perguntas.
- **`pokemon.json`:** lista de Pokémon com `nome` e `tipos`. Os marcados com `"inicial": true` aparecem na escolha inicial.
- **`cartas.json`** e **`itens.json`:** `id`, `nome`, `descricao` e `efeito`.

## Testes e simulação

O arquivo `teste.py` (feito com auxílio de IA) valida os dados e as regras do jogo (XP, tabelas de oponentes, batalhas, itens, cartas, Shiny e salvamento). Em seguida ele roda uma simulação de jornadas com robôs para calibrar o equilíbrio de dificuldade.

```bash
python teste.py                    # testes + simulação
python teste.py --sem-simulacao    # só os testes
python teste.py --jornadas 100 --seed 7
```

Também é possível conferir se as tabelas de `codigos.py` batem com os JSON:

```bash
python codigos.py
```

## Como contribuir com conteúdo

- **Nova pergunta:** adicione um item na dificuldade certa em `dados/perguntas.json`.
- **Novo Pokémon oponente:** adicione em `dados/pokemon.json`.
- **Nova carta ou item:** inclua no JSON correspondente **e** registre uma letra (item) ou três letras (carta) em `codigos.py`. Sem isso o jogo se recusa a iniciar, já que `salvamento.py` valida as tabelas ao importar.

Depois rode `python teste.py` para garantir que nada quebrou.
