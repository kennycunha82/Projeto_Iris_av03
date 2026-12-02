# Questão 10 - Aula 10 - SVM, kernels, parâmetro C

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: O que o parâmetro C controla? Ilustre com os vetores de suporte e acurácias da linha poly.  
**Resposta**:  
O parâmetro C controla a penalização de erros no treino.
- **C menor ($0,1$)**: Margem mais larga e tolerante; usa mais vetores de suporte (66 SVs) e teve acurácia $0,800$.
- **C maior ($100$)**: Margem rígida e estrita; usa menos vetores de suporte (12 SVs) e obteve acurácia $0,967$.

---

### Item b)
**Pergunta**: Por que o kernel RBF superou o linear nos dados em formato de lua? Por que esses dados não provam que RBF é melhor para as íris?  
**Resposta**:  
O RBF superou o linear nas luas porque a fronteira real é highly não-linear (curva). Isso não se aplica às íris porque as espécies de íris são naturalmente (quase) separáveis por hiperplanos lineares.

---

### Item c)
**Pergunta**: Por que as diferenças entre kernels na validação das íris 'não são conclusivas'? O que usar no lugar?  
**Resposta**:  
Porque a validação possui apenas 30 flores: uma variação de 1 única flor altera a acurácia em $3,3\%$. Para comparações robustas, deve-se utilizar a **validação cruzada repetida**.

---

### Item d)
**Pergunta**: Liste a ordem dos passos da prova simulada (Wine) e explique por que o resultado de 0,972 no teste é confiável.  
**Resposta**:  
1. Divisão estratificada (Treino/Validação/Teste).
2. Avaliação de Baseline.
3. Modelagem com Pipelines de padronização.
4. Comparação na Validação.
5. Reajuste no desenvolvimento e teste único.
- **Confiabilidade**: O teste foi mantido intocado e o pré-processamento foi adjusted estritamente no treino.

---

## 📊 Visualização de Resultados

![Gráfico Questão 10](grafico_q10_svm_luas.png)

- 🔗 **Link direto para a imagem**: [grafico_q10_svm_luas.png](grafico_q10_svm_luas.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
