# 06 — Uso responsável da IA e reflexão ética

Limite sugerido: 1100 palavras. Responda com argumentação própria e situada nesta atividade (cite IDs ou valores da sua máquina quando couber).

### Declaração de uso de IA

- **Ferramenta e versão:** Claude (Anthropic), Claude Sonnet 5.5, igual ao informado em `00_identificacao.md`.
- **Data e hora do uso:** geração dos casos em 2026-12-13 as 16:47; conversa de apoio em 2026-12-12 e 2026-12-13.
- **Para que usei:** (1) gerar os dois casos de teste, em conversa separada, com o prompt copiado do laboratório; (2) em outra conversa, tirar dúvidas de git, do laboratório e de como preencher os arquivos de entrega e corrigir o JSON dos casos para o schema.
- **Onde está o prompt completo e a resposta bruta:** `03_casos_ia/prompt_completo.txt` e `03_casos_ia/resposta_bruta.txt`
- **Usei IA em outras partes do trabalho?** Sim, nos arquivos de entrega e na correção do JSON descritos acima.
- **Verificações humanas realizadas (lista):** refiz na mão o esperado do caso de cupom (10000, 2000, 8000) e conferi o do caso de checkout campo a campo contra `docs/REQUISITOS.md`; reproduzi em planilha os churns de cupons (4957 bruto e 4763 tratado); conferi na tela *Predição* a matriz de confusão do teste e no `metadata.json` os números da validação; confirmei os cenários dos candidatos; conferi na tela as contribuições do risco do checkout; executei as suítes e anotei os `RUN-` e `GATE-` nas telas do laboratório.

## Perguntas críticas

### P1 — O que exatamente você enviou à IA (contexto, dados, requisitos)? Havia algum dado pessoal real ou sigiloso?

Foi enviado na conversa de testes o prompt copiado do laboratório e na conversa de apoio foram enviados prints dos dados ficticios das telas da loja para ajuda com análise. Como dado sensivel, foram enviados meu nome e matricula, além de prints da saída do terminal para confirmação do uso dos comandos do git.

### P2 — Quais afirmações da IA você verificou, como (requisito, conta, execução) e quais descartou ou corrigiu?

Churn de cupons: os números (4957 e 4763) vieram de uma conta da IA, e eu  reproduzi em planilha. Método: conta independente.
Caso de cupom: o esperado (2000 e 8000) veio da IA, e eu refiz na mão pelo REQ-CUP-002. Método: conta. Resultado: bateu.
Execuções: o resultado de cada caso (o cupom reprovou no CAND-B, com 20 em vez de 2000) veio do laboratório e não da IA, e não alterei o esperado para igualar ao observado.

### P3 — Cite um erro, omissão ou excesso de confiança da IA nesta atividade (ou explique por que não houve e como verificou isso).

Casos inventados pela IA (conversa dos casos): usou entradas que o laboratório não aceita (scenario, datas de vigência, cart) e chaves fora do schema (coupon_accepted, error). O segundo caso testava idempotência, o REQ-PED-002, e não o REQ-PED-001 que lhe coube. Foi um erro de aderência, descoberto pela mensagem de erro do importador.
Inferência errada: A IA deduziu que o tratamento não afetava cupons, e a conta nos CSVs mostrou 1 registro duplicado (194 linhas de churn, 4957 contra 4763).

### P4 — Que decisões foram exclusivamente suas e por que não poderiam ser delegadas à IA?

Decidir qual candidato seria liberado, bloqueado ou liberado com condições foi uma decisão minha, baseado nas análises e com apoio dos resultados do QualityGate. 
A decisão de liberar o CAND-C com condições, foi uma ideia minha, porém utilizei a IA para sugerir as condições e escolhi dentre elas quais eram a melhor opção.

### P5 — Se estes dados fossem reais (clientes, pedidos), que riscos de LGPD surgiriam? Aponte ao menos três (ex.: finalidade, minimização, base legal, compartilhamento com terceiro ou transferência internacional, retenção, direitos do titular) e uma medida para cada.

Retenção: o histórico das conversas e as evidências ficam guardados indefinidamente. Medida: prazo de retenção e rotina de exclusão.
Direitos do titular: se uma pessoa pedir acesso ou eliminação (LGPD, art. 18), é preciso saber onde os dados dela foram parar, inclusive em conversas com a IA e em exportações como o evidencias.json. Medida: inventário dos locais onde cada dado foi copiado.
Finalidade e base legal: dados de pedidos coletados para vender não podem ser reutilizados para treinar ou avaliar um modelo sem finalidade compatível e base legal (LGPD, art. 7). Medida: definir e registrar a finalidade antes do uso, e avaliar se há base legal para a nova finalidade.

### P6 — O escore de risco poderia prejudicar pessoas (por exemplo, se usado para avaliar desenvolvedores)? Qual é o limite ético de uso do escore?

Os alertas ainda têm baixa confiabilidade: no teste final, a precisão foi de 0,519, ou seja, 26 dos 54 módulos sinalizados não tinham defeito, enquanto o recall de 0,571 também deixou passar muitos defeitos reais. Portanto, usar esse resultado para avaliar desenvolvedores poderia gerar punições injustas. Além disso, há um incentivo perverso, já que a frequência de commits tem peso de 3,0157: desenvolvedores poderiam simplesmente agrupar várias mudanças em poucos commits para melhorar o indicador, sem necessariamente melhorar a qualidade do código. O escore serve para priorizar revisão e testes do código, nunca para avaliar, comparar, remunerar ou punir desenvolvedores

### P7 — Se a release recomendada falhar em produção, quem responde: a IA, o Gate ou você? Justifique.

A culpa seria minha, a IA escreveu os testes, mas cabe a mim revisa-los e garantir que estejam de acordo, o mesmo se aplica ao Gate, as métricas já estão pré definidas e exigem uma análise mais a fundo do que simplesmente acatar o que ele diz como regra, até por isso optei pela liberação do CAND-C com condições, mesmo ele sendo bloqueado pelo Gate.

### P8 — O que você faria diferente para reduzir viés e alucinação da IA na geração de casos de teste?

Prompt mais fechado: colocar os valores válidos de scenario_type, as entradas permitidas por operação e um exemplo válido, para a IA não inventar campos, assim como pedir a outra IA ou a uma pessoa para criticar os casos, inclusive os negativos e as exceções, que costumam ser esquecidos.

### LGPD — síntese aplicável a dados reais

Mesmo com dados fictícios nesta atividade, os mesmos riscos existiriam ao utilizar dados reais de clientes, pedidos ou usuários. Eu evitaria enviar à IA dados pessoais que não fossem necessários, definiria previamente a finalidade e a base legal para o uso e estabeleceria regras de retenção e exclusão das informações. Também manteria um inventário de onde os dados foram armazenados ou compartilhados, incluindo conversas com a IA e arquivos de evidências, para permitir o atendimento aos direitos dos titulares. Além disso, verificaria as condições de compartilhamento e transferência dos dados para terceiros, especialmente no uso de serviços de IA. Assim, o uso da IA seria limitado ao necessário, com revisão humana e controles para reduzir riscos de exposição, uso indevido e decisões automatizadas injustas.
