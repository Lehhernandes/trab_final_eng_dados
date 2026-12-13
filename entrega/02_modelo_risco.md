# 02 — Modelo de risco

Limite sugerido: 600 palavras. Todos os números vêm da tela *Predição* ou de `artifacts/model/metadata.json`.

## 1. Corte temporal

O modelo treina nas versões 1 a 14, valida nas versões 15 a 17 e é avaliado no teste final nas versões 18 a 20, sempre em ordem cronológica e sem embaralhar. Embaralhar misturaria versões futuras no treino, e o modelo "aprenderia" com informação que não existiria na hora de prever, o que daria um desempenho otimista demais. Os atributos (churn, frequência de commits, tamanho e defeitos anteriores) existem no fechamento da versão v, mas o rótulo de defeito só é conhecido em v+1. Por isso nada do futuro pode entrar: nem rótulos de versões posteriores, nem resultado do Gate, status do cenário ou identificadores. Imputação, padronização e regressão são ajustadas só no treino.

## 2. Métricas reportadas

| Conjunto | Matriz de confusão (TN, FP / FN, TP) | Precisão | Recall | F1 |
|---|---|---|---|---|
| Validação | 66, 42 / 15, 27 | 0,391 | 0,643 | 0,486 |
| Teste final | 75, 26 / 21, 28 | 0,519 | 0,571 | 0,544 |
| Linha de base (classe mais frequente) | 101, 0 / 49, 0 | 0,000 | 0,000 | 0,000 |

A linha de base é a do teste final; cada conjunto tem 150 observações.

## 3. Interpretação das métricas

A precisão diz quantos alertas eram reais: no teste, 28 de 54 módulos sinalizados tiveram defeito, e os outros 26 são falsos positivos, isto é, esforço de revisão gasto à toa. O recall diz quantos defeitos reais o modelo encontrou: 28 dos 49, ficando 21 falsos negativos, defeitos que passariam sem alerta. O F1 resume os dois e fica em 0,54, então o modelo erra bastante nos dois sentidos. Na validação a precisão foi menor (0,39) e o recall maior (0,64), porque o modelo sinalizou mais módulos.

A linha de base sempre prevê "sem defeito", a classe mais frequente. Ela nunca emite alerta, então não tem verdadeiros positivos e precisão e recall ficam em zero. Ainda assim acerta 101 de 150 casos, só por prevalência, o que mostra que olhar apenas a acurácia enganaria. O modelo supera a linha de base em F1, mas a margem é modesta.

O teste final ficou intocado: limiar, cenários e hiperparâmetros não foram escolhidos olhando para ele. Se tivessem sido, o resultado do teste deixaria de ser uma medida honesta de desempenho em dados novos.

## 4. Escores dos candidatos: estimativa, não certeza nem culpa

| Candidato | Módulos alterados | Escore(s) | Acima do limiar 0,80? |
|---|---|---|---|
| CAND-A | cupons, carrinho | 0,091647 (cupons) e 0,091647 (carrinho) | Não, abaixo do limiar nos dois |
| CAND-B | cupons, carrinho, estoque, checkout | 0,978231 em cada um dos quatro módulos | Sim, bloqueia em todos |
| CAND-C | checkout | 0,999724 (checkout) | Sim, bloqueia |

Entre os candidatos, só o CAND-A fica abaixo do limiar; os escores coincidem entre os módulos de um mesmo candidato, o que indica que o laboratório usa os mesmos atributos para todos eles. O escore é uma estimativa estatística de prioridade, calculada sobre dados sintéticos. Não é certeza de defeito, não é uma probabilidade calibrada e não prova causa: as contribuições mostradas são associações do modelo linear, não explicações do que gerou o problema. Passar um teste ou corrigir um defeito também não muda o escore, que só muda com novos atributos ou nova versão do modelo. Um candidato acima de 0,80 deve ser lido como "investigar primeiro", e nunca como veredito sobre o código ou culpa de pessoas ou módulos.