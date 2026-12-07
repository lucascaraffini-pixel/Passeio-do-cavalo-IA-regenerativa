# Passeio-do-cavalo-IA-regenerativa
Laboratório interativo de Neuroevolução no navegador que treina redes neurais para descobrir até 100.000 ciclos hamiltonianos fechados e não-reversíveis no Passeio do Cavalo (8×8).

# ♞ Passeio do Cavalo — Laboratório de Neuroevolução (v4)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Canvas 2D](https://img.shields.io/badge/Render-Canvas%202D-06B6D4?style=flat)](https://developer.mozilla.org/pt-BR/docs/Web/API/Canvas_API)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981.svg)](LICENSE)

Aplicação web interativa de arquivo único que utiliza **Neuroevolução** para treinar populações de **100 redes neurais por geração** na descoberta de **ciclos hamiltonianos fechados e não-reversíveis** no clássico problema do Passeio do Cavalo em um tabuleiro 8×8.

🔗 **Acesse a simulação ao vivo:** [lucascaraffini-pixel.github.io/Passeio-do-cavalo-IA](https://lucascaraffini-pixel.github.io/Passeio-do-cavalo-IA-regenerativa/)

---

## ✨ Principais Recursos

* **Ciclos Fechados Não-Reversíveis (XY → XY):** exige que a 64ª casa retorne à origem escolhida em um único salto de cavalo. Tanto ciclos repetidos no sentido direto quanto percursos idênticos no sentido inverso (`↺`) são detectados e bloqueados automaticamente por chaves canônicas compactas.
* **Meta Configurável até 100.000 Ciclos:** suporta metas de 1 a 100.000 ciclos exclusivos (com atalhos rápidos para 10, 100, 1.000, 10.000 e 100.000), cache FIFO de DNA para os 2.000 campeões mais recentes e histórico paginado (50 itens por página) com busca e exportação em **JSON**.
* **Busca de Novidade O(64):** mantém uma matriz global de frequência de arestas não-direcionadas para recompensar rotas por transições raras em tempo constante.
* **Inspeção Passo a Passo (1..64):** permite navegar por qualquer jogada com slider, animação de replay e visualização das notas atribuídas pela rede neural a cada casa candidata.
* **Diagnóstico Neural em Tempo Real:** exibe o grafo da rede com ativações, pesos sinápticos e classificação automática de cada neurônio oculto pelo Índice de Contribuição Efetiva (`|w_saída| × σ`) em **ATIVO**, **SAT** (saturado) ou **OFF** (<2% de impacto).
* **Laboratório de Arquitetura:** permite alterar camadas ocultas (1 ou 2 camadas com ativação `tanh`), quantidade de neurônios (2 a 16 por camada), ativação individual das 8 entradas sensoriais e o modo **Treino Multi-Origem**.
* **Controle de Velocidade com Time-Slicing:** modos `Visual (Passo)`, `1x`, `10x`, `50x` e `MAX (Turbo)` com contador de gerações por segundo (`ger/s`) e gráfico de evolução com *downsampling* automático.

---

## 🧠 Arquitetura da Rede Neural (Move Scorer)

Em vez de decorar sequências fixas de movimentos, cada cavalo possui uma rede neural MLP avaliadora de jogadas (padrão **`8 → 8 → 1`**, com **81 genes**). A cada passo, a rede atribui uma nota linear a cada movimento legal disponível com base em **8 variáveis sensoriais normalizadas `[0, 1]`**:

| Entrada | Nome | Fórmula / Descrição |
| :--- | :--- | :--- |
| `x1` | **Saídas** | Grau de saída da casa candidata (`deg / 7`) |
| `x2` | **MinViz** | Menor quantidade de saídas entre os vizinhos livres (`minNbrDeg / 7`) |
| `x3` | **MedViz** | Média de saídas entre os vizinhos livres (`avgNbrDeg / 7`) |
| `x4` | **Centro** | Distância normalizada até o centro do tabuleiro (`dist / 4.95`) |
| `x5` | **Borda** | Distância normalizada até a borda mais próxima (`dist / 3`) |
| `x6` | **Dens3x3** | Densidade de casas ocupadas ou fora do tabuleiro na vizinhança 3×3 (`ocup / 8`) |
| `x7` | **Progresso** | Progresso atual do passeio (`passo / 64`) |
| `x8` | **Retorno XY** | Indicador binário (`0` ou `1`) se a candidata alcança a origem XY em 1 salto |

---

## 🧬 Mecânica Evolutiva

* **População:** 100 cavalos por geração (`L-01` a `L-100`), com rastreamento de linhagens e pontuação progressiva de bônus (`100 + (n - 1) × 50` pts por ciclo exclusivo).
* **Seleção e Reprodução:** seleção por torneio (`k = 4`), elitismo de 2 âncoras, cruzamento híbrido (45% pai A, 45% pai B, 10% média) e mutação gaussiana (taxa base de 14%).
* **Penalização de Repetições:** ciclos diretos ou reversos já descobertos sofrem penalidade de `0.45×` no *fitness*, empurrando a população para novas soluções.
* **Onda de Mutação Adaptativa:** após 20 gerações sem novo ciclo exclusivo, dobra a taxa de mutação (28%), amplia o desvio padrão (`1.65×`) e injeta 30% de cérebros aleatórios na população.
* **Treino Multi-Origem (Anti-Vício):** quando ativo, avalia cada cavalo também em uma casa auxiliar sorteada por geração (peso 85% na origem XY + 15% na auxiliar).

---

## 🚀 Como Usar Localmente

O projeto não possui dependências externas nem etapa de build:
1. Clone ou baixe o repositório:
   ```bash
   git clone [https://github.com/lucascaraffini-pixel/Passeio-do-cavalo-IA.git](https://github.com/lucascaraffini-pixel/Passeio-do-cavalo-IA.git)
