# Questão 02 - Aula 2 - Canvas de projeto, vazamento de dados e critérios de sucesso

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Por que o modelo com codigo_etiqueta não serve, apesar de ter acurácia maior? Qual pergunta de verificação o notebook sugere?  
**Resposta**:  
O modelo não serve para uso em campo porque a coluna `codigo_etiqueta` é gerada **após** a identificação da espécie pelo botânico no herbário, configurando **vazamento de dados (data leakage)**.
- **Pergunta de verificação**: *'Esta informação estará disponível no campo no exato momento em que a previsão precisa ser feita?'*

---

### Item b)
**Pergunta**: Entre as colunas (A) larg_petala, (B) especie_confirmada_pelo_botanico, (C) comp_sepala, indique quais seriam vazamento e justifique.  
**Resposta**:  
Apenas a coluna **(B) especie_confirmada_pelo_botanico** representa vazamento de dados, pois contém o próprio diagnóstico final do especialista. As colunas (A) e (C) são medições físicas legítimas coletadas antes da previsão.

---

### Item c)
**Pergunta**: Com 30 flores no teste, qual é o número máximo de erros permitido para atingir acurácia >= 0,93? E quantos erros por espécie para recall >= 0,90?  
**Resposta**:  
- **Acurácia >= 0,93**: Permite no máximo **2 erros** em 30 flores ($28/30 = 93,3\%$).
- **Recall >= 0,90 por espécie**: Com 10 flores por espécie no teste, permite no máximo **1 erro por espécie** ($9/10 = 90,0\%$).

---

### Item d)
**Pergunta**: Reescreva o critério de sucesso 'o modelo deve ser bom' de forma mensurável no formato do Canvas.  
**Resposta**:  
Critério Mensurável: *'Alcançar acurácia global >= 0,93 e recall >= 0,90 em cada espécie no conjunto de teste (30 flores), superando o baseline de classificação de 0,333.'*

---

## 📊 Visualização de Resultados

![Gráfico Questão 02](grafico_q02_vazamento.png)

- 🔗 **Link direto para a imagem**: [grafico_q02_vazamento.png](grafico_q02_vazamento.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
