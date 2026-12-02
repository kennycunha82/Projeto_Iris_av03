# Questão 01 - Aula 1 - Programação tradicional vs aprendizado de máquina

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 30 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Classifique cada pergunta: (i) qual é a espécie desta flor? (ii) qual é o comprimento da pétala? (iii) existem grupos naturais de flores? (iv) como resumir 4 medidas em 2 para desenhar um gráfico?  
**Resposta**:  
- **(i) Qual é a espécie desta flor?**: Classificação (Supervisionado) - o alvo é uma categoria entre 3 espécies.
- **(ii) Qual é o comprimento da pétala?**: Regressão (Supervisionado) - o alvo é um valor numérico contínuo em cm.
- **(iii) Existem grupos naturais de flores?**: Agrupamento / Clustering (Não Supervisionado) - busca estrutura nos dados sem rótulo prévio.
- **(iv) Como resumir 4 medidas em 2?**: Redução de Dimensionalidade (Não Supervisionado) - comprime variáveis mantendo a estrutura.

---

### Item b)
**Pergunta**: A regra manual obteve 0,960 e a árvore 0,907. Por que não se pode concluir que a regra manual é melhor?  
**Resposta**:  
Não se pode concluir que a regra manual é superior porque ela foi construída a partir da observação de gráficos da **base de dados inteira** (incluindo a metade B usada como teste de validação). Isso caracteriza **vazamento de dados (data leakage)**, resultando em uma acurácia superestimada/otimista. A árvore de decisão aprendeu suas regras unicamente na metade A e foi avaliada de forma neutra e transparente na metade B.

---

### Item c)
**Pergunta**: Aplique as regras da árvore às flores com comp_petala igual a 1,8, 4,6 e 5,3 cm. Qual espécie a árvore prevê para cada uma?  
**Resposta**:  
- **1,8 cm**: `comp_petala <= 2,70` $\rightarrow$ **setosa**.
- **4,6 cm**: `2,70 < comp_petala <= 4,95` $\rightarrow$ **versicolor**.
- **5,3 cm**: `comp_petala > 4,95` $\rightarrow$ **virginica**.

---

### Item d)
**Pergunta**: O notebook afirma que é preciso medir o desempenho em dados não usados para criar a regra. Explique em uma frase por quê.  
**Resposta**:  
Medir o desempenho em dados não utilizados no treinamento é indispensável para avaliar de forma realista a capacidade de **generalização** do modelo ao se deparar com novos exemplos na prática.

---

## 📊 Visualização de Resultados

![Gráfico Questão 01](grafico_q01_regras_arvore.png)

- 🔗 **Link direto para a imagem**: [grafico_q01_regras_arvore.png](grafico_q01_regras_arvore.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
