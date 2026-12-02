# Questão 03 - Aula 3 - Dicionário de dados e exploração (EDA)

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Qual medida separa melhor a setosa das demais: comp_petala ou larg_petala? Justifique comparando médias e desvios.  
**Resposta**:  
A **`larg_petala`** (assim como a `comp_petala`) separa perfeitamente a espécie *setosa*. Na `larg_petala`, a média da *setosa* é $0,24\text{ cm}$ (desvio $0,11\text{ cm}$) enquanto a *versicolor* tem média $1,33\text{ cm}$. A diferença entre as médias ($1,09\text{ cm}$) é quase 10 vezes maior que o desvio-padrão, eliminando qualquer sobreposição.

---

### Item b)
**Pergunta**: A correlação entre comp_petala e larg_petala na base toda é 0,96. Isso prova que uma medida causa a outra? Explique.  
**Resposta**:  
Não. Correlação indica associação linear estatística, mas **não prova relação de causa e efeito**. A altíssima correlação ocorre porque flores de espécies distintas apresentam dimensões de pétala agrupadas em patamares bem definidos (a *setosa* possui pétalas pequenas em ambas as dimensões e a *virginica* apresenta grandes dimensões).

---

### Item c)
**Pergunta**: O que o notebook concluiu sobre as 2 linhas diferentes do scikit-learn e o que o projeto fez a respeito?  
**Resposta**:  
O scikit-learn corrigiu 2 erros de digitação históricos presentes na cópia do repositório UCI (linhas 36 e 39 do CSV). O projeto manteve o arquivo original recebido para preservar a reprodutibilidade e registrou a procedência e inconsistências no dicionário de dados.

---

### Item d)
**Pergunta**: Pelos gráficos, que par de espécies se sobrepõe? Como isso antecipa onde o modelo terá mais erros?  
**Resposta**:  
Os gráficos mostram sobreposição parcial entre **`versicolor`** e **`virginica`**. Isso antecipa que o modelo concentrará seus erros na fronteira de decisão entre essas duas espécies.

---

## 📊 Visualização de Resultados

![Gráfico Questão 03](grafico_q03_eda_hist_boxplot.png)

- 🔗 **Link direto para a imagem**: [grafico_q03_eda_hist_boxplot.png](grafico_q03_eda_hist_boxplot.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
