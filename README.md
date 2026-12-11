```markdown
# Super Trunfo — Tarot & Ordem Paranormal

Jogo de **Super Trunfo** interativo no terminal desenvolvido em **Python**, com modos **Single Player** (contra a máquina) e **Multiplayer** local, dois baralhos temáticos e ranking persistente em arquivo de texto.

## Sobre o Projeto

Este projeto implementa uma partida de Super Trunfo em linha de comando utilizando estruturas de dados em Python (listas, matrizes, dicionários e manipulação de arquivos `.txt`). A cada rodada, as cartas do topo das mãos são comparadas pelo atributo escolhido; em caso de empate, as cartas seguem para um monte de espera disputado na rodada seguinte até que um jogador acumule todas as cartas.

## Funcionalidades

* **Modos de Jogo:**
  * **Single Player:** disputa contra a `Máquina`, que seleciona o atributo com maior proporção do valor da carta em relação ao maior valor daquele atributo no baralho.
  * **Multiplayer:** partidas entre dois jogadores no mesmo terminal, com espaçamento de linhas entre turnos para evitar que o próximo jogador veja a carta anterior.
* **Baralhos e Temas:**
  * **Tarot:** 37 cartas com os atributos *Poder de Transformação*, *Velocidade de Ação*, *Mistério (Oculto)*, *Força Cármica* e *Equilíbrio (Estabilidade)*.
  * **Ordem Paranormal:** 17 personagens com os atributos *Agilidade*, *Força*, *Intelecto*, *Presença* e *Vigor*.
* **Manipulação de Arquivos `.txt`:** gera automaticamente os arquivos de baralho caso não existam e valida linhas e valores numéricos na leitura.
* **Ranking (`ranking.txt`):** contabiliza partidas jogadas e vitórias de jogadores humanos e exibe a classificação ordenada por vitórias.

## Tecnologias Utilizadas

* **Python 3** (módulos padrão: `random` e `time`)
* **Arquivos `.txt`** delimitados por `;` para baralhos e ranking

## Como Rodar o Projeto

### Pré-requisitos

* **Python 3** instalado na máquina (sem dependências externas).

### Passo a passo

1. Clone este repositório:
   ```bash
   git clone [https://github.com/laisshoga/super-trunfo.git](https://github.com/laisshoga/super-trunfo.git)

```

2. Entre na pasta do projeto:
```bash
cd super-trunfo

```


3. Execute o jogo:
```bash
python jogo-super-trunfo.py

```


*(Se necessário, utilize `python3 jogo-super-trunfo.py`.)*

## Como Jogar

1. No menu principal, escolha **Single Player (1)**, **Multiplayer (2)** ou **Ver Ranking (3)**.
2. Digite o(s) nome(s) do(s) jogador(es) e selecione o tema desejado.
3. Na sua vez, informe o número do atributo da sua carta que deseja comparar.
4. O maior valor vence a rodada e leva as cartas (junto com o monte de espera, caso haja empate anterior). Vence quem conquistar todas as cartas.

## Autores

Desenvolvido por **Laiss Hoga**<sup>1</sup> e **Isadora de Menezes**<sup>2</sup>.

* GitHub<sup>1</sup>: [https://github.com/laisshoga](https://github.com/laisshoga)
* LinkedIn<sup>1</sup>: [https://linkedin.com/in/laisshoga](https://linkedin.com/in/laisshoga)
* GitHub<sup>2</sup>: [https://github.com/isademenezes](https://github.com/isademenezes)
* LinkedIn<sup>2</sup>: [https://linkedin.com/in/isadorademenezesbesilva](https://linkedin.com/in/isadorademenezesbesilva)

```[cite: 1, 2, 3]

```
