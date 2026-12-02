# Questão 07 - Aula 7 - Regressão logística: probabilidade, odds e limiar

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: A sigmoide é p = 1 / (1 + e^-z). Calcule p para z = 0, z = 2 e z = -2 (e^2 ≈ 7,389).  
**Resposta**:  
- Para $z = 0$: $p = \frac{1}{1 + 1} = 0,50$ ($50\%$).
- Para $z = 2$: $p = \frac{1}{1 + 1/7,389} = \frac{1}{1 + 0,1353} \approx 0,881$ ($88,1\%$).
- Para $z = -2$: $p = \frac{1}{1 + 7,389} = \frac{1}{8,389} \approx 0,119$ ($11,9\%$).

---

### Item b)
**Pergunta**: Interprete o odds ratio de 17,107 para larg_petala.  
**Resposta**:  
Para cada aumento de 1 desvio-padrão na largura da pétala, as chances relativas (*odds*) de a flor ser da espécie *virginica* são multiplicadas por 17,107.

---

### Item c)
**Pergunta**: Quantas virginicas verdadeiras foram encontradas em cada limiar (0,20; 0,50; 0,80)? Explique o compromisso precisão vs recall.  
**Resposta**:  
- Limiar 0,20 (Recall 1,00) $\rightarrow$ **10 virginicas** encontradas.
- Limiar 0,50 (Recall 0,90) $\rightarrow$ **9 virginicas** encontradas.
- Limiar 0,80 (Recall 0,60) $\rightarrow$ **6 virginicas** encontradas.
- **Compromisso**: Limiares menores capturam mais casos positivos (recall alto), mas aceitam mais falsos alarmes (precisão menor); limiares maiores aumentam a precisão mas perdem positivos reais.

---

### Item d)
**Pergunta**: Numa triagem em que deixar passar uma virginica é mais grave que um falso alarme, qual limiar preferiria? Quem decide?  
**Resposta**:  
Preferiria o **limiar 0,20** (garante $100\%$ de recall, sem falsos negativos). A decisão do limiar cabe à gestão/equipe do projeto com base no impacto dos custos operacionais de cada erro.

---

## 📊 Visualização de Resultados

![Gráfico Questão 07](grafico_q07_sigmoide_limiares.png)

- 🔗 **Link direto para a imagem**: [grafico_q07_sigmoide_limiares.png](grafico_q07_sigmoide_limiares.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
