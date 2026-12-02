# Questão 19 - Aula 19 - Comunicação de resultados: confiança

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Calcule total de flores, acertos, erros e acurácia geral. Em quais faixas estão os erros?  
**Resposta**:  
Pela Tabela 19.2:
- **Total**: $3 + 25 + 44 + 48 = 120\text{ flores}$.
- **Acertos**: $1 + 22 + 44 + 48 = 115\text{ acertos}$.
- **Erros**: $5\text{ erros}$ ($2$ na faixa $< 0,60$ e $3$ na faixa $0,60 \text{ a } 0,80$).
- **Acurácia Geral**: $\frac{115}{120} \approx 0,958$ ($95,8\%$).

---

### Item b)
**Pergunta**: Proponha a regra 'confiança < 0,80 vai ao botânico'. Quantas flores seriam encaminhadas e quantos erros captura? Custo?  
**Resposta**:  
- **Encaminhadas**: $3 + 25 = 28\text{ flores}$ ($23,3\%$ das 120).
- **Erros capturados**: Captura **todos os 5 erros** do modelo ($100\%$).
- **Custo**: O especialista revisa 28 flores para corrigir 5 erros.

---

### Item c)
**Pergunta**: Escreva um resumo de até 5 linhas para gestor usando os números do notebook.  
**Resposta**:  
*'Avaliamos 150 flores de íris com modelos de machine learning. No teste com 30 flores nunca vistas, o modelo obteve 93,3% de acurácia (IC 95%: 83% a 100%). A espécie setosa é identificada perfeitamente, enquanto o pequeno percentual de erros ocorre entre versicolor e virginica. O comprimento da pétala é previsto com erro médio de 0,2 cm. Casos com confiança inferior a 80% devem ser validados por um especialista.'*

---

### Item d)
**Pergunta**: Aplique a rubrica (notas 4, 3, 3, 4) e converta para 0 a 10.  
**Resposta**:  
$\text{Nota} = \frac{4 + 3 + 3 + 4}{4 \times 4} \times 10 = \frac{14}{16} \times 10 = 8,75$ (ou $8,8$ em 10).

---

## 📊 Visualização de Resultados

![Gráfico Questão 19](grafico_q19_confianca_acerto.png)

- 🔗 **Link direto para a imagem**: [grafico_q19_confianca_acerto.png](grafico_q19_confianca_acerto.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
