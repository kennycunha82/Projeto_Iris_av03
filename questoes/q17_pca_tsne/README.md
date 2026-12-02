# Questão 17 - Aula 17 - Redução de dimensionalidade: PCA e t-SNE

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Quantos componentes são necessários para manter pelo menos 99% da variância? O que se perde em 2 componentes?  
**Resposta**:  
- **3 Componentes** acumulam $99,48\%$ da variância.
- Com 2 componentes mantêm-se $95,80\%$ (perdem-se $4,20\%$ da variação, reduzindo ligeiramente a separabilidade fina).

---

### Item b)
**Pergunta**: Interprete PC1 e PC2 a partir das cargas.  
**Resposta**:  
- **PC1** ($72,77\%$): Cargas positivas elevadas em `comp_petala` ($0,581$), `larg_petala` ($0,566$) e `comp_sepala` ($0,522$) $\rightarrow$ Eixo de tamanho geral da flor.
- **PC2** ($23,03\%$): Carga dominante em `larg_sepala` ($0,926$) $\rightarrow$ Eixo de proporção da sépala.

---

### Item c)
**Pergunta**: Cite três cuidados ao usar o t-SNE. Escolher a perplexity 20 só pelo trustworthiness é suficiente?  
**Resposta**:  
1. Testar múltiplas perplexities e sementes.
2. Não interpretar distâncias entre clusters no gráfico como distâncias reais.
3. Não utilizar t-SNE como pré-processamento de modelos preditivos.
- **Conclusão**: Não é suficiente; o ganho de trustworthiness de $0,987$ para $0,990$ é marginal.

---

### Item d)
**Pergunta**: Na 'maldição da dimensionalidade', a razão de distâncias cai de 289,739 para 0,158 em 1000D. O que isso significa?  
**Resposta**:  
Em altíssima dimensão, a variação entre a menor e a maior distância tende a zero (as distâncias se equalizam), degradando algoritmos baseados em métricas de distância.

---

## 📊 Visualização de Resultados

![Gráfico Questão 17](grafico_q17_pca_variancia.png)

- 🔗 **Link direto para a imagem**: [grafico_q17_pca_variancia.png](grafico_q17_pca_variancia.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
