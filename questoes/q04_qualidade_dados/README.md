# Questão 04 - Aula 4 - Qualidade dos dados: faltantes, duplicadas e outliers

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Calcule os limites do IQR para larg_sepala (Q1=2,80 e Q3=3,30). Os valores 4,4 cm e 2,0 cm são candidatos a outlier?  
**Resposta**:  
$\text{IQR} = Q3 - Q1 = 3,30 - 2,80 = 0,50\text{ cm}$.
- Limite Inferior: $Q1 - 1,5 \times \text{IQR} = 2,80 - 0,75 = 2,05\text{ cm}$.
- Limite Superior: $Q3 + 1,5 \times \text{IQR} = 3,30 + 0,75 = 4,05\text{ cm}$.
- **Conclusão**: Ambos os valores ($4,4\text{ cm} > 4,05\text{ cm}$ e $2,0\text{ cm} < 2,05\text{ cm}$) estão fora dos limites e são **sim candidatos a outlier** pelo critério estatístico do IQR.

---

### Item b)
**Pergunta**: O notebook decided MANTER os outliers e as 3 linhas duplicadas. Justifique as duas decisões.  
**Resposta**:  
- **Outliers**: São variações biológicas naturais e legítimas da espécie (ex.: *setosas* com sépalas mais largas), não erros de medição.
- **Duplicadas**: As medições foram arredondadas para 1 casa decimal em cm; é biologicamente comum que duas flores distintas coincidam nas quatro medidas.

---

### Item c)
**Pergunta**: Ordene as estratégias da tabela pelo erro RMSE e explique o padrão. Por que calcular médias e vizinhos só no treino?  
**Resposta**:  
1. **k-NN (5 vizinhos)**: $0,211\text{ cm}$
2. **Regressão iterativa**: $0,261\text{ cm}$
3. **Média dentro da espécie**: $0,322\text{ cm}$
4. **Média da coluna**: $0,946\text{ cm}$
5. **Mediana da coluna**: $1,010\text{ cm}$
- **Padrão**: Métodos que utilizam relações multivariadas entre colunas erram muito menos.
- **Calculado só no treino**: Para evitar contaminação do conjunto de teste com estatísticas globais (vazamento de dados).

---

### Item d)
**Pergunta**: Por que, após converter os valores impossíveis, restaram 14 células ausentes e não 12?  
**Resposta**:  
Porque além das 12 células apagadas intencionalmente, 2 células com valores fisicamente impossíveis (sinal trocado e vírgula deslocada) foram convertidas para NaN durante a higienização ($12 + 2 = 14$).

---

## 📊 Visualização de Resultados

![Gráfico Questão 04](grafico_q04_imputacao_rmse.png)

- 🔗 **Link direto para a imagem**: [grafico_q04_imputacao_rmse.png](grafico_q04_imputacao_rmse.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
