# 🇧🇷 Análise Estatística da Longevidade de Técnicos no Brasileirão 2023

## 📊 Contexto do Projeto

Este projeto foi desenvolvido para a disciplina de **Probabilidade e Estatística** e tem como objetivo principal aplicar conceitos de análise descritiva, inferencial e visualização de dados. A questão central investigada é: **Existe uma relação estatisticamente significativa entre a longevidade (estabilidade) de um técnico em um clube e o desempenho final da equipe no Campeonato Brasileiro de Futebol (Série A) de 2023?**

O Brasil é notório por ter uma das maiores taxas de rotatividade de técnicos no futebol mundial. Analisar a correlação entre a estabilidade e o sucesso esportivo fornece *insights* valiosos sobre a gestão dos clubes.

-----

## 🛠️ Tecnologias Utilizadas

  * **Python 3.x**
  * **Pandas:** Manipulação e formatação da tabela de classificação.
  * **Matplotlib/Numpy:** Cálculos estatísticos (Correlação e Regressão) e geração de gráficos.
  * **JSON:** Fonte de dados brutos das partidas.

-----

## 📂 Estrutura do Projeto

O projeto é composto por um conjunto de funções modulares em Python (ou pode ser apresentado em um Notebook Jupyter) que processam o arquivo `brasileirao-2023.json`.

### 📌 Variáveis e Funções Chave (Atualizadas para o seu entendimento)

| Função | Descrição | Variáveis de Retorno Principais |
| :--- | :--- | :--- |
| `tecnicoMaisLongevo(dados)` | Varre todas as partidas e calcula qual foi o técnico que mais comandou cada clube. | `maisLongevo` (Lista de Tuplas: (Clube, Técnico, Jogos)) |
| `montarTabela(dados, visualizacao ,rodadaLimite=38)` | Calcula a classificação de pontos e métricas (V, E, D, GP, GC, SG). Utiliza Pandas para retornar a tabela formatada. | `df` (Pandas DataFrame) |
| `calculaEstatistica(tabelaFinal, maisLongevos)` | Alinha os dados de Posição Final (X) com a Longevidade Máxima (Y). | `r, a, b, X, Y, equipes` |
| `graficoResultados(X, Y, a, b, equipes)` | Gera o gráfico de dispersão com a reta de Regressão Linear. | (Visualização) |

-----

## 🔬 Análise Estatística

### 1\. Variáveis em Estudo

| Variável | Descrição | Tipo |
| :--- | :--- | :--- |
| **X (Eixo Horizontal)** | **Posição Final** do Clube no Campeonato (1 a 20). | Quantitativa Discreta |
| **Y (Eixo Vertical)** | **Longevidade Máxima** do Técnico (número de jogos) naquele clube durante a temporada. | Quantitativa Discreta |

### 2\. Resultados Chave

O projeto calculou o Coeficiente de Correlação de Pearson ($r$) e a Reta de Regressão Linear ($y = ax + b$).

  * **Coeficiente de Correlação ($r$):**
    $$r = \frac{\sum_{i=1}^{n} (X_i - \overline{X})(Y_i - \overline{Y})}{\sqrt{\sum_{i=1}^{n} (X_i - \overline{X})^2} \ \sqrt{\sum_{i=1}^{n} (Y_i - \overline{Y})^2}}$$

      * **Resultado Obtido:** Aproximadamente **`-0.745`**
      * **Interpretação:** Existe uma **forte correlação negativa**. Isso significa que, em geral, **quanto maior a longevidade do técnico (Y), menor é o número da Posição Final (X)**, indicando melhor desempenho esportivo.

  * **Regressão Linear:**

      * **Equação da Reta:** $Y = -1.03 X + 36.10$
      * **Interpretação:** Para cada posição que um time avança na tabela (ou seja, X diminui em 1), a longevidade do técnico mais estável tende a aumentar em aproximadamente **1.03 jogos**.

### 3\. Visualização (Gráfico)

A visualização confirma a tendência negativa, mostrando que os pontos do G-4 (Posição 1, 2, 3...) tendem a se agrupar na faixa superior do eixo Y (maior longevidade).
![Gráfico Longevidade Vs Posição](Grafico.png)

## 🏃 Como Rodar o Projeto

Para replicar a análise, siga estes passos:

1.  **Clone o repositório:**

    ```bash
    git clone https://github.com/Lucas-Balduino/TecnicosBrasileirao.git
    cd TecnicosBrasileirao
    ```

2.  **Instale as dependências:**

    ```bash
    pip install pandas numpy matplotlib
    ```

3.  **Certifique-se de que o arquivo de dados** (`brasileirao-2023.json`) está presente na pasta raiz.

4.  **Execute o script principal** (ou o Notebook Jupyter). O código irá imprimir a tabela final formatada, os coeficientes estatísticos e gerar o gráfico.