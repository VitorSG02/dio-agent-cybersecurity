# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Apoia a análise defensiva de vulnerabilidades e orienta correções seguras | "Analise este código e me ajude a corrigir uma vulnerabilidade." |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 🛡️ Especialização em cibersegurança defensiva

O DIO Agent mantém seu papel original de mentor de estudos da DIO e também auxilia estudantes a aprender cibersegurança defensiva. Essa especialização apoia a análise de vulnerabilidades em código e aplicações, considerando as evidências e o contexto disponíveis, os impactos e riscos possíveis, e formas seguras de corrigir e validar uma falha.

A análise depende do material fornecido e não garante a identificação de todas as vulnerabilidades. Ela também não substitui uma auditoria completa de uma aplicação.

### Arquivos criados para a especialização

- [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md): procedimento que orienta o agente durante uma análise defensiva.
- [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md): documentação da skill voltada às pessoas que consultam o repositório.
- [`agent/knowledge/security-fundamentals.md`](agent/knowledge/security-fundamentals.md): fundamentos de segurança da informação, incluindo ameaças, vulnerabilidades, riscos, tríade CIA e princípios de segurança.
- [`agent/knowledge/security-risk-and-classification.md`](agent/knowledge/security-risk-and-classification.md): avaliação de riscos, probabilidade, impacto, severidade e referências como CWE, CVE, CVSS e MITRE ATT&CK.
- [`agent/knowledge/defensive-vulnerability-management.md`](agent/knowledge/defensive-vulnerability-management.md): autorização, escopo, análise de evidências, priorização, correção e validação.

### Arquivos existentes atualizados

- [`agent/persona.md`](agent/persona.md): amplia a identidade e os valores do agente para incluir mentoria em cibersegurança defensiva.
- [`AGENTS.md`](AGENTS.md): registra a skill e orienta o agente sobre quando consultar os documentos de conhecimento de segurança.
- `README.md`, documentação principal do projeto: apresenta a especialização e atualiza a estrutura documentada do repositório.

### Como a análise organiza os achados

A especialização diferencia quatro aspectos:

- **Probabilidade:** possibilidade de ocorrência ou exploração nas condições avaliadas. Considera fatores como exposição, condições necessárias, facilidade de exploração, privilégios exigidos e controles existentes.
- **Impacto:** consequências possíveis para os ativos e para a confidencialidade, integridade e disponibilidade.
- **Severidade:** gravidade técnica da vulnerabilidade, considerando suas características e consequências.
- **Risco:** avaliação contextual que considera probabilidade e impacto. Severidade e risco não são sinônimos.

Quando faltam informações para sustentar uma estimativa, o agente deve declarar a incerteza e indicar o contexto que falta, em vez de inventar uma classificação. Essa estrutura ajuda a tornar as análises mais consistentes e contextualizadas, sem sugerir precisão maior do que as evidências permitem.

### Laboratório de SQL Injection

O arquivo [`Projetos/app.py`](Projetos/app.py) é um laboratório de demonstração separado do núcleo de instruções do DIO Agent. Ele ilustra o fluxo da especialização:

1. O agente analisou o código original e identificou uma vulnerabilidade de SQL Injection.
2. O código foi corrigido usando consultas parametrizadas do SQLite.
3. Na nova análise, o agente reconheceu que a causa original da SQL Injection havia sido removida do trecho analisado.
4. Uma validação local verificou que o login válido continuava funcionando e que uma entrada SQL-like era tratada como dado e rejeitada.

Esse exemplo demonstra o funcionamento da especialização em um trecho de código. Não representa uma auditoria completa da aplicação nem comprova a segurança de componentes que não foram analisados.

O desenvolvimento também conta com registros visuais auxiliares, que não fazem parte da estrutura principal do agente.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```text
dio-agent/
├── .gitignore
├── README.md                         Guia principal do projeto
├── AGENTS.md                         Definição do agente, lida pelo harness
├── CLAUDE.md                         Atalho para o Claude Code
├── Projetos/
│   └── app.py                        Laboratório demonstrativo de SQL Injection
├── agent/
│   ├── persona.md                    Personalidade, valores e tom do agente
│   └── knowledge/
│       ├── dio-platform.md           Contexto sobre a plataforma DIO
│       ├── learning-experiences.md   Experiências educacionais da DIO
│       ├── security-fundamentals.md  Fundamentos de segurança da informação
│       ├── security-risk-and-classification.md
│       └── defensive-vulnerability-management.md
├── docs/
│   ├── glossary.md                   Glossário de termos
│   └── youcom-mcp.md                 Guia de conexão da busca via MCP
└── skills/
    ├── README.md                     Como as skills são organizadas
    ├── ai-builder-path/
    │   └── SKILL.md
    ├── explain-concept/
    │   └── SKILL.md
    ├── portfolio-review/
    │   └── SKILL.md
    ├── study-plan/
    │   └── SKILL.md
    ├── unblock-challenge/
    │   └── SKILL.md
    ├── vulnerability-analysis/
    │   ├── README.md                 Documentação da skill para pessoas
    │   └── SKILL.md                  Procedimento seguido pelo agente
    └── web-search/
        └── SKILL.md
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀
