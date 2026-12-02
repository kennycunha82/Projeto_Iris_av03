# Questão 16 - Aula 16 - Hierárquico, DBSCAN e comparação de métodos

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Por que a ligação 'single' teve a maior silhueta (0,503) mesmo sendo a pior? O que o dendrograma mostra?  
**Resposta**:  
Porque a ligação *single* forma encadeamentos (*chaining*) e isola pontos soltos em grupos unitários, inflamando artificialmente a silhueta média. O dendrograma mostra a hierarquia completa de fusões dos grupos.

---

### Item b)
**Pergunta**: No DBSCAN, o que são eps e min_samples? Por que eps=0,3 foi rejeitado e eps=0,7 escolhido?  
**Resposta**:  
- `eps`: Raio de vizinhança; `min_samples`: Mínimo de pontos na vizinhança para formar núcleo denso.
- `eps=0,3` gerou $80\%$ de ruído.
- `eps=0,7` resultou em 8 ruídos = $5,3\%$ ($8/150$), atendendo ao critério de $\le 10\%$ de ruído.

---

### Item c)
**Pergunta**: Em luas e círculos, K-Means teve ARI de 0,247 e -0,003 vs DBSCAN 1,000. Explique.  
**Resposta**:  
O K-Means assume partições esféricas/convexas. O DBSCAN agrupa por continuidade de densidade, conseguindo mapear geometrias arbitrárias ou aninhadas.

---

### Item d)
**Pergunta**: Nas íris, qual método você recomendaria para 'três espécies' e qual para 'estrutura natural'?  
**Resposta**:  
- **Para 3 espécies**: K-Means ($k=3$) ou Hierárquico Ward ($ARI \approx 0,62$).
- **Para estrutura natural**: DBSCAN ($eps=0,7$), pois reflete a densidade real dos dados em 2 blocos principais.

---

## 📊 Visualização de Resultados

![Gráfico Questão 16](grafico_q16_dendrograma_dbscan.png)

- 🔗 **Link direto para a imagem**: [grafico_q16_dendrograma_dbscan.png](grafico_q16_dendrograma_dbscan.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
