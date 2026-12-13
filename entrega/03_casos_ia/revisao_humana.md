# Revisão humana dos dois casos

Limite sugerido: 700 palavras. Copie o bloco abaixo uma vez para cada caso (use o `identifier` do caso no título).

### CT-CUP-001-CUPOM-VIGENTE

- **Requisito e trecho do requisito que fundamenta o esperado:** REQ-CUP-001 (cupom existente, ativo e vigente no instante de referência) e REQ-CUP-002 (percentual: `desconto = subtotal × valor // 100`, com mínimo, teto e desconto nunca acima do subtotal). Dados do `PUC20`: 20%, mínimo 0, teto 5000 centavos.
- **Como derivei o esperado a partir do requisito (conta ou regra):** subtotal 10000 × 1 = 10000; desconto 10000 × 20 // 100 = 2000, abaixo do teto de 5000 e com mínimo atendido; total 10000 − 2000 = 8000. Calculei antes de executar.
- **O que a IA propôs:** aplicar o `PUC20` no último dia de vigência (limite inclusivo), como caso de fronteira, esperando desconto 2000 e total 8000. O JSON usava entradas que o laboratório não aceita (`scenario`, `coupon_valid_from`, `coupon_valid_until`, `application_date`, `cart`) e as chaves `coupon_accepted` e `error`.
- **O que alterei e por quê (ou "nada", com a verificação feita):** como o instante de referência é fixo, o limite do último dia não é simulável. Removi as entradas inválidas, usei `items`, troquei `coupon_accepted` por `accepted`, tirei `error` e mudei o tipo de `boundary` para `relevant_risk`. Os valores esperados (10000, 2000, 8000) ficaram como a IA propôs, porque a minha conta confirmou cada um.
- **Revisão do caso executada no aplicativo (vN):** v2.
- **Execução (RUN-...), candidato e cenário:** `RUN-6eefc4d8f6c5454b8a1b076ba5b383dd` no CAND-B (cenário alfa); `RUN-87ca1d55f58e42768b5c173b801b2ae3` no CAND-A (cenário beta).
- **Esperado × observado:** no CAND-B, esperado desconto 2000 e total 8000, observado desconto 20 e total 9980 (reprovou). No CAND-A, observado igual ao esperado (aprovou).
- **Interpretação do resultado (passou/falhou: o que isso prova e o que não prova):** a reprovação no CAND-B indica defeito do sistema, não do oráculo, porque o esperado foi derivado do requisito e conferido à mão; mantive o esperado e não o ajustei ao observado. Ela não prova a causa nem que outros cupons estejam errados. A aprovação no CAND-A mostra o comportamento correto só para este caso, sem exercitar teto, mínimo ou cupom fixo, e não prova que o esperado estava certo.

### CT-PED-001-CHECKOUT-TOTAIS

- **Requisito e trecho do requisito que fundamenta o esperado:** REQ-PED-001 (o checkout registra totais coerentes com o carrinho), com REQ-EST-001 para o débito de estoque e REQ-PAG-001 para o status confirmado.
- **Como derivei o esperado a partir do requisito (conta ou regra):** subtotal 10000 × 2 = 20000, sem cupom (desconto 0) e total 20000; um pedido confirmado (`order_count` 1); estoque 5 − 2 = 3. Conferi cada campo contra o `docs/REQUISITOS.md`.
- **O que a IA propôs:** repetir o checkout com a mesma chave de idempotência e esperar um único pedido e estoque 3. Isso cobre o REQ-PED-002, não o PED-001, e usava entradas e chaves fora do schema.
- **O que alterei e por quê (ou "nada", com a verificação feita):** troquei a operação para `checkout` com `unit_price_cents` 10000, `quantity` 2 e `stock` 5, e reescrevi o esperado com base nos requisitos. Deixei o `payment_result` de fora de propósito, porque o REQ-PED-001 não o determina. Registro que o esperado deste caso foi redigido com ajuda de IA e depois conferido por mim campo a campo.
- **Revisão do caso executada no aplicativo (vN):** v2.
- **Execução (RUN-...), candidato e cenário:** os mesmos dois RUN, no CAND-B (cenário alfa) e no CAND-A (cenário beta).
- **Esperado × observado:** igual nos dois candidatos (subtotal 20000, desconto 0, total 20000, `order_count` 1, `stock_after` 3).
- **Interpretação do resultado (passou/falhou: o que isso prova e o que não prova):** aprovou nos dois candidatos, mas isso prova pouco. Como o desconto é zero, o caso não exercita o defeito de cupom visto no CAND-B e passou lá mesmo assim. O status confirmado supõe pagamento aprovado, que as entradas não declaram.