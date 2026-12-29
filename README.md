# Resistência do concreto: o R² de 0,91 que vira 0,86 num traço novo

Dá para estimar a resistência do concreto antes do ensaio, só com o traço e a idade? Dá, com erro médio de 3,5 MPa. **Mas só se o modelo já conhecer aquele traço.** Num traço inédito, que é o caso da obra, o erro sobe para 4,4 MPa.

![Resultado](images/hero.png)

## Onde estava o problema
A primeira versão deste projeto separava treino e teste por sorteio, que é o que todo tutorial ensina. Só que o mesmo traço aparece várias vezes na base, rompido com 3, 7, 28 dias. São 1.005 ensaios e apenas 427 traços. No sorteio, **74% dos ensaios de teste eram de um traço que já estava no treino**, com outra idade. É como estudar com a prova na mão.

Refiz deixando traços inteiros de fora:

| Prova (Random Forest) | MAE (MPa) | R² |
|---|---|---|
| Sorteio, o traço pode repetir | 3,5 | 0,91 |
| **Traço inédito** | **4,4** | **0,86** |

O modelo continua útil, já que chutar a mediana erra 14 MPa. Mas o número para levar a uma concreteira é o segundo. O primeiro só vale para prever outra idade de um traço que ele já viu.

## Comparação entre modelos
Mesma divisão por sorteio para todos, 80% treino e 20% teste:

| Modelo | MAE (MPa) | R² |
|---|---|---|
| Chute pela mediana | 13,97 | −0,02 |
| Regressão linear | 8,90 | 0,58 |
| KNN | 7,13 | 0,72 |
| **Random Forest** | **3,50** | **0,91** |

Cimento, idade e superplastificante são os mais ligados à resistência.

## Na obra
A resistência só é confirmada no ensaio, em geral aos 28 dias, e até lá o traço é ajustado no escuro. A estimativa antecipa a conversa e evita superdimensionar o cimento, um dos insumos mais caros. **Não substitui o ensaio**, que segue obrigatório.

## Dados e como rodar
[Concrete Compressive Strength](https://www.kaggle.com/datasets/elikplim/concrete-compressive-strength-data-set), do repositório UCI: ensaios reais de laboratório, com a composição em kg/m³. Tirei 25 linhas repetidas.

`concrete_strength_regression.ipynb` abre no Google Colab ou no Jupyter e baixa a base sozinho. Python com pandas e scikit-learn.

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*
