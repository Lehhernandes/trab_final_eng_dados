# 04 — Cobertura e Quality Gate

Limite sugerido: 900 palavras. Cada seção de candidato deve citar ao menos um `RUN-...` e um `GATE-...` dele.

## Regras e estados do Gate

| Regra | Aprovação |
|---|---|
| Defeitos críticos | lista aberta vazia |
| Testes obrigatórios | lista não vazia; todos presentes na revisão atual e aprovados |
| Cobertura | denominador real > 0 e percentual ≥ 80% |
| Correções declaradas | o mesmo caso falha no cenário original e passa no cenário de referência |
| Risco predito | todo módulo alterado com escore válido estritamente < 0,80 |
| Integridade das evidências | candidato, cenário, código, casos, execução, modelo e configuração compatíveis |

Estados finais: `APROVADO` (todas as regras aplicáveis aprovadas); `BLOQUEADO` (há violação conhecida, mesmo com outras lacunas); `EVIDENCIAS_INSUFICIENTES` (sem violação conhecida, mas há falta ou erro). Status de cada regra: **aprovada** (critério atendido), **reprovada** (violação), **ausente** (dado insuficiente para avaliar, o que nunca equivale a aprovada, a 0% ou a 100%) e **não aplicável** (a regra não se aplica ao candidato, como a de correções quando nenhuma é declarada).

## Candidatos

### CAND-A

- Execução completa (RUN-...): `RUN-5297b264e85b48e6ad88d98ab74ff7f9` · Cobertura (linhas cobertas/consideradas e %): 137/153, 85,02%
- Avaliação do Gate (GATE-...) e estado final: `GATE-850686d23469477093d07261976e2b71`, **APROVADO**
- Regras determinantes e por quê: as seis regras passaram: nenhum defeito crítico aberto, 10 de 10 testes obrigatórios aprovados, cobertura 85,02% ≥ 80%, 5 correções declaradas reproduzidas e verificadas, escores de cupons e carrinho em 0,091647 (< 0,80) e evidências íntegras. Nenhuma regra reprovou nem faltou, então o estado é aprovado.

### CAND-B

- Execução completa (RUN-...): `RUN-d21a098e444d424895be3be7e6ccce4c` · Cobertura (linhas cobertas/consideradas e %): 130/153, 79,71%
- Avaliação do Gate (GATE-...) e estado final: `GATE-1adf36b875f64e1889c430cceffec434`, **BLOQUEADO**
- Regras determinantes e por quê: quatro regras reprovaram. Há o defeito crítico BUG-003 aberto; cinco testes obrigatórios estão reprovados ou não executados (T-CUP-EXPIRADO, T-CUP-PERCENTUAL, T-EST-LIMITE, T-PED-IDEMPOTENCIA e T-PED-RECALCULO); a cobertura de 79,71% fica abaixo de 80%; e o risco é 0,978231 nos quatro módulos alterados, acima de 0,80. A regra de correções é não aplicável, porque o candidato não declara correções. Uma violação já bastaria para bloquear. A falha do meu caso de cupom neste candidato (desconto 20 em vez de 2000) é coerente com a reprovação do T-CUP-PERCENTUAL.

### CAND-C

- Execução completa (RUN-...): `RUN-8abfae14b08e459c8a430c949fdf3609` · Cobertura (linhas cobertas/consideradas e %): 137/153, 85,02%
- Avaliação do Gate (GATE-...) e estado final: `GATE-f87df105866240d2854c8c908d9919a3`, **BLOQUEADO**
- Regras determinantes e por quê: cinco regras passaram (sem defeito crítico, 10 de 10 obrigatórios, cobertura 85,02%, 5 correções verificadas e integridade). Só o risco predito reprovou: o checkout tem 0,999724, acima do limiar de 0,80. Mesmo com todo o resto aprovado, essa única violação bloqueia o candidato.

## Cobertura: o que o número diz e o que não diz

O aplicativo mede cobertura de linhas com coverage.py no escopo estável `loja.domain` e `loja.services`, com 153 linhas consideradas. Só um conjunto que contém todos os testes obrigatórios conta como execução completa e alimenta o Gate; uma seleção parcial não. Outras ferramentas podem medir um escopo maior, como as aplicações inteiras, e dar percentuais diferentes. Por isso não se comparam nem se somam percentuais com escopo, revisão e denominador diferentes.

Cobertura mede quais linhas foram executadas, não se o resultado foi verificado com um esperado forte: um teste pode passar por todas as linhas sem checar nada relevante. Os dados mostram isso: o CAND-A e o CAND-C têm a mesma cobertura (85,02%) e estados opostos, aprovado e bloqueado. Cobertura é, portanto, uma condição necessária do Gate, mas não prova a qualidade do oráculo nem do candidato.

## Evidência ausente (etapa 6)

- Avaliação do Gate após o reset (GATE-..., do arquivo `evidencias_pos_reset.json`): `GATE-1d11c16a0ea047178262bcf9abe6a2be`, do CAND-A logo após o reset e sem nenhuma execução, com estado **EVIDENCIAS_INSUFICIENTES**.
- Regras com evidência ausente e o que faltava: quatro regras ficaram ausentes. Em testes obrigatórios, cobertura e integridade, faltava uma execução completa compatível com o candidato, o cenário e a revisão dos casos. Em correções declaradas, faltava comparar o mesmo caso entre cenários (BUG-001 a BUG-005): falhando no cenário com os defeitos e passando no corrigido. Defeitos críticos e risco passaram, porque não dependem de execução. O Assistente, perguntado "Quais evidências faltam?", listou as mesmas quatro regras.
- Diferença entre "ausente" e "não aplicável" e por que ausente nunca equivale a aprovado: não aplicável significa que a regra não vale para o candidato, como as correções declaradas quando ele não declara nenhuma (caso do CAND-B). Ausente significa que a regra vale, mas falta dado para avaliá-la. A falta de evidência não prova que o critério foi atendido, e tratá-la como aprovada, 0% ou 100% inventaria um resultado. Por isso o estado foi EVIDENCIAS_INSUFICIENTES e não liberei a release simulada.
- Ação que supriu a evidência e novo estado: executei a suíte obrigatória completa no CAND-A (`RUN-a602ac33794c465b988cb49ccdcf1f24`, 137/153, 85,02%), o que supriu testes, cobertura e integridade; o `GATE-25e7e3ab00434b208563a5dd316bf57d` ainda ficou EVIDENCIAS_INSUFICIENTES, só com correções ausentes. Executei então a suíte completa no CAND-B, cenário com defeitos (`RUN-026b38dbfd134bb79dab53490d402281`, 130/153, 79,71%), que forneceu o lado "falha" da comparação. A nova avaliação do CAND-A, `GATE-35e72ed1cce64f5b8b8d0a4f56f72345`, deu **APROVADO**, com as seis regras aprovadas.