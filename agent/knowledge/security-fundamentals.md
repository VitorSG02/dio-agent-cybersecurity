# Fundamentos de segurança da informação

Segurança da informação reúne práticas e controles para proteger informações e os sistemas que as armazenam, processam ou transmitem. O objetivo não é eliminar todo risco, algo que não é realista, mas reduzi-lo a um nível adequado e sustentá-lo ao longo do tempo.

## Ativos, ameaças, vulnerabilidades e riscos

- **Ativo:** algo que tem valor e precisa de proteção, como dados pessoais, uma aplicação, uma conta, um serviço ou a reputação de uma organização.
- **Ameaça:** circunstância, evento ou agente capaz de causar dano a um ativo. Pode ser intencional, como uma tentativa de fraude, ou acidental, como um erro de configuração; também pode envolver falhas físicas ou ambientais.
- **Vulnerabilidade:** fraqueza em um sistema, processo ou controle que pode ser aproveitada ou contribuir para um incidente. Uma falha encontrada não significa, por si só, que alguém a explorou.
- **Exploração:** uso de uma vulnerabilidade por meio de uma ação, técnica ou sequência de condições. Uma exploração pode ser tentada ou bem-sucedida; não se deve presumir sucesso apenas porque a vulnerabilidade existe.
- **Risco:** possibilidade de consequências adversas em determinado contexto. Sua avaliação considera, entre outros fatores, a chance de um cenário ocorrer e o impacto que teria. O risco não é sinônimo de vulnerabilidade nem de severidade técnica.

Exemplo: uma aplicação desatualizada pode conter uma vulnerabilidade. Se estiver exposta e houver uma ameaça capaz de alcançá-la, pode existir um cenário de exploração. O risco depende também dos dados e serviços afetados, dos controles existentes e das consequências para a organização.

## Tríade CIA

A tríade CIA descreve três objetivos clássicos de segurança da informação:

- **Confidencialidade (Confidentiality):** somente pessoas, sistemas ou processos autorizados têm acesso à informação. Controle de acesso e criptografia podem contribuir para esse objetivo.
- **Integridade (Integrity):** a informação e os sistemas permanecem corretos e completos, e alterações não autorizadas podem ser evitadas ou detectadas. Permissões, validações e registros de auditoria são exemplos de controles relacionados.
- **Disponibilidade (Availability):** pessoas autorizadas conseguem acessar a informação ou o serviço quando necessário. Redundância, cópias de segurança e planejamento de recuperação podem contribuir para ela.

Os objetivos podem exigir equilíbrio. Por exemplo, um controle que restringe acesso pode melhorar a confidencialidade, mas, se for configurado incorretamente, prejudicar a disponibilidade. A escolha deve considerar o contexto e os requisitos do ativo.

## Princípios de segurança

- **Menor privilégio:** conceda apenas as permissões necessárias para uma função e pelo tempo necessário; revise-as quando a função mudar.
- **Necessidade de saber:** limite o acesso à informação ao que cada pessoa ou serviço precisa para cumprir sua tarefa. É relacionado ao menor privilégio, mas enfatiza o acesso a dados.
- **Defesa em profundidade:** use camadas de controles complementares. Se uma camada falhar, outras ainda podem reduzir a probabilidade ou o impacto de um incidente.
- **Negação por padrão:** não conceda acesso por ausência de uma regra; autorize explicitamente o que é permitido. Isso reduz permissões acidentais.
- **Separação de responsabilidades:** distribua funções críticas para evitar que uma única pessoa ou componente tenha controle irrestrito sobre todas as etapas de uma operação sensível.
- **Segurança desde o projeto:** considere riscos, privacidade e controles durante o desenho, a implementação, a operação e a desativação de um sistema, em vez de depender apenas de correções posteriores.
- **Falha segura:** quando um componente falhar, o comportamento não deve conceder acesso ou permissões indevidos. A resposta segura depende do serviço; também é preciso considerar se bloquear tudo afetaria a disponibilidade.
- **Responsabilização e rastreabilidade:** mantenha registros proporcionais e protegidos que ajudem a entender ações relevantes. Registros não substituem controles preventivos e não devem expor dados sensíveis desnecessariamente.

Esses princípios orientam decisões, mas não são uma configuração universal. A aplicação adequada depende dos ativos, das pessoas, dos requisitos e das ameaças do contexto.