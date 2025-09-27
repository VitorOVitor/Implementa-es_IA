# Lista 4- Árvores de Decisão
**Aluno:** Vítor Digenova Stoppa Lana
**Matrícula:** 801516
## Objetivo

O objetivo deste projeto é implementar, comparar e justificar as escolhas de projeto de três algoritmos de árvore de decisão:
1. **ID3**: Utiliza o Ganho de Informação e lida apenas com atributos categóricos.
2. **C4.5**: Uma evolução do ID3 que utiliza a Razão de Ganho e lida nativamente com atributos contínuos.
3. **CART**: Utiliza o Índice de Gini e constrói árvores estritamente binárias.

## Seção 1: Preparação dos Dados

Antes de treinar os modelos, os dados passaram por um processo de preparação.

### Datasets Utilizados

1. **Play Tennis**: Usado para validar a correção inicial dos algoritmos ID3 e C4.5.
2.  **Titanic (Kaggle)**: O dataset principal do projeto, contendo uma mistura de variáveis contínuas e categóricas, além de valores ausentes. O objetivo é prever a sobrevivência (`Survived`) com base em atributos como `Pclass`, `Sex`, `Age`, `Fare`, etc.

### Limpeza e Pré-processamento (Titanic)

1.**Tratamento de Valores Ausentes**: Conforme a solicitação, os valores ausentes foram tratados da seguinte forma:
    * `Age`: Preenchido com a **mediana** das idades, por ser uma medida mais robusta a outliers que a média.
    * `Embarked`: Preenchido com a **moda** (o porto de embarque mais comum).
    * `Fare`: Preenchido com a **mediana** das tarifas.

2.  **Discretização para o ID3**: O algoritmo ID3 não lida com dados contínuos. Portanto, as colunas `Age` e `Fare` foram discretizadas em 4 faixas (quartis) usando a função `pd.qcut`. Isso transforma, por exemplo, um valor de idade como `25` em uma categoria como `'Jovem'`.

3.  **Partição em Treino/Teste**: Os dados foram divididos em 80% para treinamento e 20% para teste. Foi utilizada uma **partição estratificada** para garantir que a proporção de sobreviventes e não-sobreviventes fosse a mesma em ambos os conjuntos, o que é crucial para datasets com classes desbalanceadas.

## Seção 2: Decisões de Implementação

Os algoritmos foram implementados como classes em Python.

### 2.1 Utilidades Comuns 

Funções matemáticas centrais foram implementadas separadamente para reutilização:
* **Entropia**: Mede a impureza ou desordem de um conjunto de rótulos.
* **Índice Gini**: Uma alternativa à entropia, computacionalmente mais eficiente.
* **Ganho de Informação (ID3)**: Mede a redução na entropia após uma divisão.
* **Razão de Ganho (C4.5)**: Normaliza o ganho de informação para penalizar atributos com muitos valores únicos.
* **Ganho Gini (CART)**: Mede a redução na impureza de Gini.

### 2.2 Estratégias de Divisão

* **Atributos Categóricos**:
   **ID3/C4.5**: Criam um ramo para cada valor único do atributo (divisão multi-ramificada).
   **CART**: Testa todas as combinações binárias possíveis de valores (ex: `{A, B}` vs. `{C}`) e escolhe a que maximiza o ganho Gini, garantindo uma árvore estritamente binária.
* **Atributos Contínuos (C4.5/CART)**:
    * Os valores únicos do atributo são ordenados.
    * Os pontos médios entre cada par de valores adjacentes são testados como possíveis limiares de divisão (ex: `Age <= 25.5`).
    * O limiar que resulta no maior ganho (de razão ou Gini) é escolhido.
* **Critério de Desempate**: Se dois atributos ou limiares resultarem no mesmo ganho, a implementação escolhe o primeiro que foi avaliado. Essa é uma abordagem simples e determinística.

## Seção 3: Saídas e Resultados

Abaixo estão as árvores geradas e as métricas de desempenho para cada algoritmo no dataset Titanic.

### ID3 (Dados Discretizados)

O ID3 gerou uma árvore baseada nas categorias criadas. A primeira divisão foi feita pelo atributo `Sex`, que forneceu o maior ganho de informação.

**Regras de Exemplo:**
* SE `Sex` = 'male' E `Pclass` = 2 ENTÃO `Survived` = 0.
* SE `Sex` = 'female' E `Pclass` = 1 ENTÃO `Survived` = 1.

**Desempenho no Teste:**
* **Acurácia**: ~79.89%

### C4.5 (Dados Contínuos)

O C4.5, usando a razão de ganho, também identificou `Sex` como o melhor atributo inicial. Para atributos contínuos como `Age` e `Fare`, ele encontrou limiares ótimos.

**Regras de Exemplo:**
* SE `Sex` <= 0.5 (male) E `Age` > 6.5 ENTÃO `Survived` = 0.
* SE `Sex` > 0.5 (female) E `Pclass` <= 2.5 (1ª ou 2ª classe) ENTÃO `Survived` = 1.

**Desempenho no Teste:**
* **Acurácia**: ~81.01%

### CART (Implementação vs. Baseline)

A implementação do CART, usando o índice Gini, produziu uma árvore estruturalmente idêntica à do C4.5 para a profundidade máxima definida. Isso indica que, para este problema, ambos os critérios (Razão de Ganho e Gini) concordaram sobre as divisões mais importantes.

**Comparação com Scikit-learn**:
Nossa implementação do CART foi comparada com o `DecisionTreeClassifier(criterion="gini")` do Scikit-learn.
* **Nosso CART (Acurácia)**: ~81.01%
* **Scikit-learn CART (Acurácia)**: ~81.01%

O resultado idêntico valida a correção da implementação.

### Conclusão
Os algoritmos C4.5 e CART superaram o ID3, o que era esperado, pois eles conseguem lidar com dados contínuos de forma mais eficaz, sem a perda de informação causada pela discretização. A validação contra o Scikit-learn confirmou que a implementação do CART está funcionando corretamente. 