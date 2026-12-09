# Risco e classificação de segurança

Uma avaliação de segurança organiza evidências para ajudar a decidir o que corrigir primeiro. Ela deve considerar o contexto do sistema e registrar incertezas; uma pontuação isolada não substitui essa análise.

## Avaliação de risco

Uma forma prática de avaliar um cenário é:

1. Identificar o ativo e o impacto possível sobre ele.
2. Descrever um cenário plausível: que ameaça poderia agir, que fraqueza poderia estar envolvida e quais condições seriam necessárias.
3. Considerar a probabilidade ou facilidade de ocorrência, a exposição, os privilégios necessários, os controles existentes e o alcance do impacto.
4. Estimar o risco com critérios definidos pela organização e registrar as evidências, suposições e incertezas.
5. Escolher uma resposta: reduzir o risco, evitá-lo, compartilhá-lo por meio de uma decisão apropriada ou aceitá-lo formalmente. A decisão deve ter responsável e justificativa.
6. Reavaliar após mudanças, novas evidências ou correções.

Probabilidade e impacto são dimensões úteis, mas organizações podem usar métodos diferentes. Não há uma fórmula única que represente todo contexto. O risco residual é o risco que permanece após considerar os controles efetivamente implementados e sua eficácia; controles apenas planejados ainda não reduzem o risco atual. Uma estimativa do risco após a implementação de controles previstos deve ser identificada como risco futuro esperado ou risco-alvo, não como risco residual atual. Uma correção implementada pode reduzir o risco, mas não prova que ele seja zero.

## Severidade e risco não são a mesma coisa

**Severidade** descreve a gravidade técnica potencial de uma vulnerabilidade em condições consideradas. **Risco** considera também o ambiente real: exposição, importância do ativo, controles, probabilidade e consequências para a organização. Uma vulnerabilidade de severidade alta pode ter risco menor em um ativo isolado e bem protegido; uma falha aparentemente limitada pode representar risco elevado em um serviço crítico.

Quando uma análise usa os rótulos Baixa, Média, Alta ou Crítica, deve explicar os critérios adotados. Esses rótulos não são automaticamente equivalentes a faixas de CVSS. Se faltarem dados, a classificação deve ser identificada como provisória.

## Referências: propósitos diferentes

CWE, CVE, CVSS e MITRE ATT&CK respondem a perguntas distintas. Uma referência pode apontar para outra quando houver evidência, mas não existe correspondência automática entre elas.

- **CWE (Common Weakness Enumeration):** catálogo de tipos de fraqueza em software e hardware. Ajuda a descrever uma classe de problema, como tratamento incorreto de entrada. Um CWE descreve uma categoria de fraqueza, não identifica necessariamente um produto ou uma ocorrência específica.
- **CVE (Common Vulnerabilities and Exposures):** identificador usado pelo programa CVE para distinguir registros de vulnerabilidades cibernéticas conhecidas. Um identificador pode ser reservado antes de todos os detalhes serem publicados. O registro ajuda a localizar informações sobre uma falha específica, mas nem toda falha encontrada em código recebe um CVE, e um CVE, por si só, não informa toda a exposição ou o risco de uma instalação.
- **CVSS (Common Vulnerability Scoring System):** padrão para comunicar a severidade técnica de vulnerabilidades por meio de métricas, pontuação e vetor. A versão e as métricas usadas importam. A pontuação não é, sozinha, uma avaliação completa do risco de negócio nem uma previsão de exploração.
- **MITRE ATT&CK:** base de conhecimento que organiza táticas e técnicas de comportamento adversário observadas ou descritas em contextos de ataque. Não é um catálogo de vulnerabilidades, um identificador de falha ou uma escala de severidade. Uma técnica só deve ser relacionada quando o comportamento e o contexto forem realmente aplicáveis.

Um registro de vulnerabilidade pode citar um CWE, um CVE pode ter uma pontuação CVSS, e uma análise de incidente pode relacionar comportamentos a técnicas ATT&CK. Essas relações dependem das evidências e dos registros disponíveis; não devem ser inferidas apenas porque os termos aparecem juntos.

## Como usar classificações com cuidado

- Confirme que o identificador descreve o achado observado e não apenas um problema parecido.
- Diferencie uma categoria de fraqueza (CWE), uma vulnerabilidade identificada (CVE), uma avaliação de severidade (CVSS) e um comportamento adversário (ATT&CK).
- Registre a fonte, a versão e a data quando a pontuação ou o registro puder mudar.
- Não invente identificadores nem atribua uma técnica ATT&CK a cada CWE ou CVE.
- Consulte as fontes oficiais quando precisar confirmar definições, versões ou associações atuais:
  - CWE: https://cwe.mitre.org/
  - CVE: https://www.cve.org/
  - CVSS: https://www.first.org/cvss/
  - MITRE ATT&CK: https://attack.mitre.org/