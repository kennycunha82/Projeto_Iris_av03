# Questão 11 - Aula 11 - Métricas de classificação: matriz de confusão, AUC e custo

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Para versicolor, determine VP, FN, FP e VN e calcule precisão, recall e F1.  
**Resposta**:  
Pela Matriz de Confusão (Tabela 11.1):
- **VP** = 9, **FN** = 1, **FP** = 1, **VN** = 19.
- **Precisão**: $\frac{VP}{VP + FP} = \frac{9}{9 + 1} = 0,900$ ($90,0\%$).
- **Recall**: $\frac{VP}{VP + FN} = \frac{9}{9 + 1} = 0,900$ ($90,0\%$).
- **F1-Score**: $2 \times \frac{0,900 \times 0,900}{0,900 + 0,900} = 0,900$ ($90,0\%$).

---

### Item b)
**Pergunta**: Calcule a acurácia global e explique a diferença entre média macro e média ponderada.  
**Resposta**:  
- **Acurácia Global**: $\frac{10 + 9 + 9}{30} = \frac{28}{30} \approx 0,933$ ($93,3\%$).
- **Média Macro**: Média aritmética simples entre as métricas das 3 classes (peso igual).
- **Média Ponderada**: Média ponderada pelo número de ocorrências reais de cada classe.

---

### Item c)
**Pergunta**: O que a AUC mede? Por que ela não depende de um limiar?  
**Resposta**:  
A AUC mede a capacidade de ordenação probabilística do modelo entre as classes. Não depende de um limiar específico porque é calculada integrando a curva sobre **todos os limiares de decisão possíveis**.

---

### Item d)
**Pergunta**: Com custo 5 por FN e 1 por FP, calcule o custo total nos limiares 0,50 (2 FN, 1 FP) e 0,70 (6 FN, 0 FP). Qual o limiar teórico?  
**Resposta**:  
- **Limiar 0,50**: $\text{Custo} = (2 \times 5) + (1 \times 1) = 10 + 1 = 11$.
- **Limiar 0,70**: $\text{Custo} = (6 \times 5) + (0 \times 1) = 30 + 0 = 30$.
- **Limiar Teórico**: $\frac{FP}{FP + FN} = \frac{1}{1 + 5} = \frac{1}{6} \approx 0,167$.

---

## 📊 Visualização de Resultados

![Gráfico Questão 11](grafico_q11_matriz_confusao.png)

- 🔗 **Link direto para a imagem**: [grafico_q11_matriz_confusao.png](grafico_q11_matriz_confusao.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
