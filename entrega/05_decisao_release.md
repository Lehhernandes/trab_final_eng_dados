# 05 — Decisão de release

Limite sugerido: 700 palavras. Toda afirmação cita um identificador (`RUN-`, `GATE-`, `DATA-`) ou um valor das telas.

## Recomendação

| Candidato | Recomendação (liberar / bloquear / liberar com condições) | Evidência principal (ID) |
|---|---|---|
| CAND-A | Liberar | `GATE-850686d23469477093d07261976e2b71` |
| CAND-B | Bloquear | `GATE-1adf36b875f64e1889c430cceffec434` |
| CAND-C | Liberar com condições | `GATE-f87df105866240d2854c8c908d9919a3` |

**Candidato recomendado para a release (ou "nenhum"):** CAND-A, o único aprovado pelo Gate sem ressalvas.

## Justificativa baseada em evidências

**CAND-A.** O `GATE-850686d23469477093d07261976e2b71` está APROVADO, com as seis regras passando: nenhum defeito crítico, 10 de 10 testes obrigatórios, cobertura de 85,02% (137/153 linhas, `RUN-5297b264e85b48e6ad88d98ab74ff7f9`), 5 correções declaradas verificadas e risco de 0,091647 em cupons e carrinho, abaixo de 0,80. Após o reset da etapa 6, o `GATE-35e72ed1cce64f5b8b8d0a4f56f72345` repetiu o resultado aprovado, e meus dois casos passaram no `RUN-87ca1d55f58e42768b5c173b801b2ae3`.

**CAND-B.** O `GATE-1adf36b875f64e1889c430cceffec434` está BLOQUEADO por quatro regras: o defeito crítico BUG-003 aberto; cinco testes obrigatórios reprovados ou não executados no `RUN-d21a098e444d424895be3be7e6ccce4c` (T-CUP-EXPIRADO, T-CUP-PERCENTUAL, T-EST-LIMITE, T-PED-IDEMPOTENCIA e T-PED-RECALCULO); cobertura de 79,71% (130/153), abaixo de 80%; e risco de 0,978231 nos quatro módulos. Meu caso de cupom revelou o defeito de desconto: no `RUN-6eefc4d8f6c5454b8a1b076ba5b383dd` o esperado era 2000 e o observado, 20.

**CAND-C.** O `GATE-f87df105866240d2854c8c908d9919a3` está BLOQUEADO por uma única regra. As outras cinco passaram no `RUN-8abfae14b08e459c8a430c949fdf3609`: nenhum defeito crítico, 10 de 10 obrigatórios, cobertura de 85,02% e 5 correções verificadas. O risco do checkout é 0,999724, acima de 0,80. Não há teste reprovado nem defeito aberto, mas o escore é muito alto. Na tela Predição, as contribuições ao risco do checkout são a frequência de commits (3,0157 em log-odds), os defeitos anteriores (2,9550) e o churn (2,3715); o tamanho do módulo quase não pesa (0,0885).

Recomendo **liberar com condições**, e não o bloqueio definitivo, porque o escore é uma prioridade estatística e não prova de defeito: no teste final do modelo, só 28 de 54 alertas foram reais (precisão 0,519, F1 0,544). Mesmo assim o Gate continua BLOQUEADO, então a liberação seria uma decisão humana de aceitar o risco com controles compensatórios, nunca um Gate aprovado. As condições são:

1. **Revisão de código do checkout** por uma pessoa que não fez a mudança. Aceite: revisão registrada, sem pendência crítica.
2. **Casos extras de checkout** com esperado derivado dos requisitos REQ-PED-001, REQ-PED-002, REQ-PAG-001 e REQ-EST-001. Aceite: casos executados e aprovados, com a revisão do esperado documentada.

## Riscos residuais

O escore do CAND-C permanece em 0,999724 mesmo cumpridas as condições, porque só mudaria com novos atributos ou uma nova versão do modelo; as condições apenas compensam o risco. O modelo também erra nos dois sentidos: no teste, 21 dos 49 defeitos reais não foram sinalizados (recall 0,571), então o escore baixo do CAND-A não garante ausência de defeito. A cobertura mede só linhas executadas, e meus dois casos tocam poucas regras.

## Limitações da análise

Os dados são sintéticos (`DATA-f8a7891d387b46b2a7d3e77b669c0725`) e o modelo é de demonstração. A cobertura de 153 linhas cobre apenas o escopo estável do aplicativo e não prova a força dos oráculos: o CAND-A e o CAND-C têm 85,02% e Gates opostos. Os casos próprios são apenas dois, e um deles (checkout com desconto zero) não exercita o defeito de cupom que o CAND-B apresenta. A decisão é simulada e nada é publicado.

## Pendências antes de uma release real

Cumprir e registrar as duas condições do CAND-C e reavaliar o candidato depois delas, ampliando os casos de checkout além da suíte obrigatória. Validar o modelo de risco com dados reais, antes de usá-lo como critério de bloqueio, e definir quem aprova formalmente a aceitação do risco.