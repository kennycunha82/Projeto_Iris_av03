# Questão 09 - Aula 9 - Random Forest

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Explique as duas fontes de aleatoriedade da Random Forest e por que ela é mais estável que uma árvore sozinha.  
**Resposta**:  
1. **Amostragem Bootstrap**: Cada árvore é treinada em um sorteio com reposição das observações.
2. **Sorteio de Features**: Em cada nó, sorteia-se um subconjunto aleatório das variáveis.
- **Estabilidade**: Árvores individuais erram em pontos diferentes; a votação média compensa esses erros e reduz a variância do modelo (acurácia média individual = 0,911 vs floresta = 0,933).

---

### Item b)
**Pergunta**: O que é a acurácia OOB e por que ela é útil? Qual fração das amostras fica fora de cada bootstrap?  
**Resposta**:  
A acurácia OOB (*Out-of-Bag*) avalia o modelo testando cada observação apenas nas árvores em que ela não foi sorteada no Bootstrap. Funciona como uma validação cruzada gratuita. Aproximadamente **36,8%** ($1/e$) das amostras ficam OOB em cada árvore.

---

### Item c)
**Pergunta**: Na regressão (Floresta R2 0,983 vs Regressão Linear R2 0,982), qual modelo você escolheria e por quê? Qual limitação da floresta?  
**Resposta**:  
Escolheria a **Regressão Linear** pela extrema simplicidade e facilidade de explicabilidade dos coeficientes. A limitação da Random Forest de regressão é a **incapacidade de extrapolar** valores além do menor e maior valor vistos no treino.

---

### Item d)
**Pergunta**: A importância de larg_petala (0,440) tem desvio de 0,356 entre as árvores. O que esse desvio alto indica?  
**Resposta**:  
Indica que a relevância atribuída flutua bastante entre árvores individuais dependendo de quais variáveis concorrentes (como `comp_petala`) foram sorteadas em cada nó, devido à forte colinearidade.

---

## 📊 Visualização de Resultados

![Gráfico Questão 09](grafico_q09_importancia_rf.png)

- 🔗 **Link direto para a imagem**: [grafico_q09_importancia_rf.png](grafico_q09_importancia_rf.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
