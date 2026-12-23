# 🤖 GuardAI (DIO Agent)

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me), com foco em Segurança da Informação.

O **GuardAI** é uma adaptação do **DIO Agent** que acompanha você na sua jornada de estudos. Além de conhecer as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais), ele ajuda você a analisar riscos, entender vulnerabilidades e aprender boas práticas defensivas para manter seus sistemas mais seguros.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## 🛡️ Adaptações do original

O **GuardAI** é uma adaptação feita sobre o agente criado pela Digital Innovation One (DIO): [dio-agent](https://github.com/digitalinnovationone/dio-agent).

Essa versão foi adaptada para se especializar na busca e compreensão de falhas de segurança, ajudando o estudante a manter o seu sistema seguro ao mesmo tempo que entende o porquê da insegurança e como é possível solucioná-la.

### Arquivos adicionados

- [security-basic.md](agent/knowledge/security-basic.md): Princípios de cibersegurança que devem ser reforçados no conhecimento do estudante.
- [vulnerability-analysis](skills/vulnerability-analysis/SKILL.md): Skill para ajudar o estudante a encontrar vulnerabilidades em seu sistema e compreendê-las.
- [understand-vulnerability](skills/understand-vulnerability/SKILL.md): Skill para que o estudante possa se aprofundar na teoria de alguma vulnerabilidade.

Obs: Os arquivos [AGENTS.md](AGENTS.md) e [persona.md](agent/persona.md) foram alterados para suprir as demais modificações.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o GuardAI funciona em vários harnesses.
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

### 2️⃣ Baixe o GuardAI e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/Lucas13868/GuardAI-DIO.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `GuardAI-DIO`; pelo .zip, `GuardAI-DIO-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO especializado em segurança.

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
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Analisa cenários, avalia riscos e ensina como investigar e corrigir falhas de forma defensiva | "Encontrei uma possível falha no meu servidor, pode me ajudar a analisar?" |
| [Compreensão de vulnerabilidade](skills/understand-vulnerability/SKILL.md) | Guia um estudo em blocos sobre uma vulnerabilidade específica (pré-requisitos, funcionamento e correção) | "Quero estudar SQL Injection em profundidade, passo a passo." |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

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

**🛡️ Análise de vulnerabilidades**

```
Quero analisar uma possível vulnerabilidade de segurança.
- Sistema ou serviço analisado: [ex: servidor web, API em Node.js, aplicação local]
- Ambiente: [estudo/laboratório ou produção]
- Tecnologia envolvida: [ex: Express, Nginx, PostgreSQL, Docker]
- Comportamento ou problema observado: [descreva o alerta, erro ou suspeita]
```

**🔍 Compreensão de vulnerabilidade**

```
Quero estudar uma vulnerabilidade em profundidade.
- Vulnerabilidade ou tema: [ex: SQL Injection, XSS, controle de acesso quebrado]
- Meu nível no assunto: [nunca vi, já ouvi falar, já tenho prática]
```

---

## 🔄 Mantenha o GuardAI atualizado

O GuardAI evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
GuardAI-DIO/
├── README.md                    Este guia
├── AGENTS.md                    Definição do agente (lida pelo harness)
├── CLAUDE.md                    Atalho para o Claude Code
├── agent/
│   ├── persona.md               A personalidade e o tom do agente
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basic.md    Fundamentos de cibersegurança
├── skills/                      Uma pasta por skill, cada uma com o seu SKILL.md
│   ├── vulnerability-analysis/  Análise defensiva de vulnerabilidades
│   ├── understand-vulnerability/ Estudo em blocos de uma vulnerabilidade
│   └── ...                      Demais skills originais do DIO Agent
└── docs/
    ├── glossary.md              Glossário de termos
    └── youcom-mcp.md            Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O **GuardAI** é uma adaptação do [dio-agent](https://github.com/digitalinnovationone/dio-agent) criada para acompanhar você nos Bootcamps e Formações da DIO, unindo mentoria em tecnologia com aprendizado prático e defensivo de Segurança da Informação. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀
