# Questão 18 - Aula 18 - Reprodutibilidade, interpretabilidade e análise de erros

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Quantos valores de acurácia aparecem sem semente e com semente? Por que fixar a semente é indispensável?  
**Resposta**:  
- **Sem semente**: 2 valores distintos ($0,933$ e $0,900$).
- **Com semente 42**: 1 único valor ($0,933$).
- **Importância**: Garantir que qualquer pessoa consiga reproduzir exatamente os mesmos experimentos.

---

### Item b)
**Pergunta**: Liste os seis arquivos de entrega_projeto_iris/ e suas funções. Cite um item do .gitignore e um que nunca pode subir ao GitHub.  
**Resposta**:  
1. `README.md`: Documentação geral.
2. `iris.csv`: Cópia do conjunto de dados.
3. `metricas.json`: Registros do teste.
4. `modelo_classificacao.joblib`: Modelo treinado.
5. `modelo_regressao.joblib`: Modelo de regressão.
6. `requirements.txt`: Dependências de bibliotecas.
- **.gitignore**: `__pycache__/` ou `*.joblib` grandes.
- **Nunca subir**: Senhas, chaves de API ou dados pessoais (LGPD).

---

### Item c)
**Pergunta**: Compare as três importâncias. Elas concordam? Por que podem discordar?  
**Resposta**:  
Todas concordam que as medidas da pétala lideram. Discordam levemente nos detalhes porque cada método mede um aspecto diferente (|coeficiente|, redução de Gini ou queda por permutação).

---

### Item d)
**Pergunta**: Calcule a acurácia global na CV e o recall por espécie. Onde estão os erros?  
**Resposta**:  
- **Acurácia CV**: $\frac{40 + 38 + 37}{120} = \frac{115}{120} \approx 0,958$.
- **Recalls**: Setosa $1,000$; Versicolor $0,950$; Virginica $0,925$.
- **Erros**: Todos os 5 erros ocorrem exclusivamente na fronteira entre *versicolor* e *virginica*.

---

## 📊 Visualização de Resultados

![Gráfico Questão 18](grafico_q18_importancias_comparadas.png)

- 🔗 **Link direto para a imagem**: [grafico_q18_importancias_comparadas.png](grafico_q18_importancias_comparadas.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
