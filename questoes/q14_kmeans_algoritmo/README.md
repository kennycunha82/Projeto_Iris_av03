# Questão 14 - Aula 14 - K-Means por dentro

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Descreva os passos do algoritmo K-Means implementado no notebook.  
**Resposta**:  
1. **Inicializar $k$ centroides** aleatórios nos dados.
2. **Atribuir cada ponto** ao centroide mais próximo (distância euclidiana).
3. **Recalcular centroides** como a média geométrica dos pontos atribuídos a cada grupo.
4. **Repetir** os passos 2 e 3 até os centroides convergirem.

---

### Item b)
**Pergunta**: O que é a inércia? Por que as variáveis foram padronizadas antes do agrupamento?  
**Resposta**:  
- **Inércia**: Soma das distâncias quadradas de cada ponto ao centroide do seu cluster.
- **Padronização**: O K-Means usa distância euclidiana; variáveis sem escala equivalente dominariam a métrica de distância.

---

### Item c)
**Pergunta**: Por que a inicialização random teve inércia máxima de 192,037 vs mínima de 140,966? Que regra prática se recomenda?  
**Resposta**:  
Porque a inicialização aleatória comum corre o risco de cair em mínimos locais desfavoráveis. Recomendação: utilizar `k-means++` com `n_init >= 10`.

---

### Item d)
**Pergunta**: Explique o ARI (0 a 1) e por que a espécie só é usada no final.  
**Resposta**:  
- **ARI**: Mede a concordância entre os clusters gerados e a classificação real ($0 = \text{acaso}$, $1 = \text{perfeito}$).
- **Espécie oculta**: O agrupamento é não supervisionado; os grupos devem ser descobertos estritamente a partir da estrutura dos dados.

---

## 📊 Visualização de Resultados

![Gráfico Questão 14](grafico_q14_kmeans_passos.png)

- 🔗 **Link direto para a imagem**: [grafico_q14_kmeans_passos.png](grafico_q14_kmeans_passos.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
