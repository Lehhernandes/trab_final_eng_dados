# 01 — Dados e indicadores

Limite sugerido: 900 palavras. Cite o identificador `DATA-...` da sua preparação de dados (tela *Dados*).

## 1. Problemas encontrados nos dados brutos e decisão de tratamento

Identificador da preparação: `DATA-f8a7891d387b46b2a7d3e77b669c0725` (1010 linhas brutas, 1000 tratadas).

| Problema | Onde observei (tela ou arquivo) | Quantidade | Decisão (preservar, corrigir, marcar) e justificativa |
|---|---|---|---|
| IDs de registro duplicados | Tela *Dados*; `data/raw/module_versions.csv` | 10 na base (0,99% de 1010); 1 em cupons (1 de 21 linhas brutas) | **Corrigir:** manter o primeiro registro por ID. Duplicata conta a mesma mudança duas vezes e infla o churn; em cupons ela repetia 194 linhas. |
| Churn ausente | Tela *Dados* | 12 (1,19%); 0 em cupons | **Corrigir:** imputar a mediana do próprio módulo, o que preserva o volume de linhas mas suaviza valores extremos. Não altera cupons. |
| Vínculos de defeito inconsistentes | Tela *Dados* | 6 (0,59%); 0 em cupons | **Marcar** sem descartar: uma mensagem de fix não comprova correção, e apagar a linha esconderia o problema. |
| Correções declaradas sem teste | Tela *Dados* | 41 de 188 declaradas (21,8%); 0 em cupons | **Marcar:** declaração sem teste não comprova correção, então só conta como verificada a que tem defeito, teste e vínculo coerente (142 na base). |

**Sensibilidade ao tratamento.** Se os duplicados tivessem ficado, o churn de cupons seria 4957 em vez de 4763 (cerca de 4% a mais). Frequência (97) e defeitos (5) não mudariam. A conclusão qualitativa sobre cupons (muita mudança, poucos defeitos) se mantém, mas o número que alimenta as etapas seguintes seria outro. Já os tratamentos de churn ausente e de vínculos não alteram cupons, porque nenhuma dessas linhas pertence ao módulo.

## 2. As quatro leituras do módulo atribuído

Módulo: cupons · Janela: versões 1 a 20. Como calculei: valores tratados lidos na tela *Métricas* (filtro cupons); valores brutos calculados em planilha (Google Planilhas) sobre `data/raw/module_versions.csv`, com SUMIF e COUNTIF filtrando o módulo cupons (4957 no bruto e 4763 no tratado).

### Leitura 1 — Churn

- Valor bruto: 4957 (com 1 registro duplicado; pela tabela de eventos, 4781 antes de deduplicar o `change_id`) · Valor tratado: 4763
- O que significa: soma de linhas adicionadas + removidas em cupons nas versões 1 a 20, sem dupla contagem, o que dá cerca de 49 linhas por commit (4763 ÷ 97).
- O que NÃO significa: não é perda de clientes (a própria tela avisa), nem quantidade de defeitos, nem medida de qualidade.

### Leitura 2 — Frequência de mudanças

- Valor: 97 (igual no bruto e no tratado, porque o evento duplicado compartilhava o mesmo commit)
- O que significa: 97 commits distintos em 20 versões, cerca de 4,9 por versão.
- O que NÃO significa: não é volume de código alterado (isso é o churn) nem indica que as mudanças foram arriscadas.

### Leitura 3 — Defeitos

- Valor: 5 (igual no bruto e no tratado)
- O que significa: contagem de rótulos sintéticos de defeito atribuídos a cupons, nunca imputados.
- O que NÃO significa: não é densidade de defeitos (a tela avisa) nem o total de defeitos reais, só os registrados. Os 6 vínculos inconsistentes da base não afetam cupons.

### Leitura 4 — Correção declarada × correção verificada

- Declaradas: 2 · Verificadas: 2
- O que significa: as duas correções declaradas em cupons têm defeito, teste e vínculo coerente, o critério do laboratório para "verificada".
- O que NÃO significa: com apenas 2 casos, não dá para generalizar. E "verificada" indica vínculo coerente, não que o teste seja forte: na base inteira, 41 das 188 declaradas não têm teste e 142 são verificadas.

## 3. Como as leituras se relacionam sem se confundirem

Churn e frequência descrevem o quanto e quantas vezes o módulo mudou, e os defeitos descrevem o que foi rotulado como falha, então são medidas diferentes. Cupons tem churn alto (4763) e 97 commits, mas só 5 defeitos: muita mudança dá mais superfície para erro, porém não prova mais defeitos. A leitura 4 não mede risco, mede o quanto se pode confiar nas correções declaradas. Por isso nenhuma leitura isolada sustenta a decisão de release, e o valor delas vem de olhar as quatro juntas, sempre lembrando que os dados são sintéticos.