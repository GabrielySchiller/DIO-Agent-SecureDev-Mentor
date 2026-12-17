# 🤖 DIO Agent — SecureDev Mentor

> Um agente de Inteligência Artificial especializado em aprendizado tecnológico, cibersegurança e desenvolvimento seguro (DevSecOps).

O **DIO Agent** é um agente de IA desenvolvido para acompanhar estudantes em sua jornada de aprendizado. Neste projeto, sua estrutura original foi ampliada com uma especialização chamada **SecureDev Mentor**, voltada à análise de vulnerabilidades em aplicações e ambientes de infraestrutura.

Além de identificar possíveis falhas de segurança, o agente atua como um mentor: explica os riscos encontrados, avalia sua severidade, recomenda correções e orienta o desenvolvedor durante o processo de validação.

A especialização foi implementada por meio de arquivos Markdown, utilizando skills, instruções de comportamento e uma base de conhecimento específica, sem necessidade de treinamento ou alteração do modelo de IA.

---

## 💡 Melhoria implementada

A melhoria escolhida foi transformar o agente em um mentor de segurança, combinando análise técnica de vulnerabilidades com orientação educacional.

A especialização permite que o agente não apenas identifique falhas, mas também avalie seus riscos, explique suas consequências, recomende correções e valide as alterações realizadas.

Essa evolução foi implementada por meio de uma nova skill, uma base de conhecimento específica e instruções de comportamento, sem necessidade de treinar um novo modelo de IA.

---

## 🎯 Objetivo do projeto

Desenvolver um agente especializado capaz de:

- Identificar vulnerabilidades em aplicações e configurações de infraestrutura;
- Analisar ameaças e avaliar riscos considerando impacto e probabilidade;
- Classificar a severidade das vulnerabilidades;
- Explicar as falhas identificadas e suas possíveis consequências;
- Recomendar correções seguindo boas práticas de segurança;
- Validar alterações e verificar se as vulnerabilidades foram mitigadas;
- Promover o aprendizado sobre cibersegurança e desenvolvimento seguro.

## 🛡️ Especialização: SecureDev Mentor

O SecureDev Mentor combina análise técnica com orientação educacional, ajudando desenvolvedores e estudantes a compreender não apenas o que está errado, mas também por que determinada implementação representa um risco e como torná-la mais segura.

### Principais capacidades

- Análise de código e identificação de vulnerabilidades;
- Análise de SQL Injection e outras falhas comuns em aplicações;
- Avaliação de configurações e riscos de infraestrutura;
- Recomendações de correção e prevenção;
- Comparação entre implementações vulneráveis e corrigidas;
- Validação de correções com base nas evidências disponíveis.

O agente prioriza ambientes próprios ou autorizados e solicita informações sobre o contexto e os limites da avaliação antes de recomendar procedimentos que possam afetar sistemas.

## 🧠 Como funciona a especialização

A especialização é definida por arquivos Markdown que orientam o comportamento e as habilidades do agente.

| Arquivo | Responsabilidade |
|---|---|
| `AGENTS.md` | Define as instruções gerais e apresenta a nova especialização. |
| `agent/persona.md` | Define a identidade, personalidade e comportamento do SecureDev Mentor. |
| `agent/knowledge/security-basics.md` | Reúne conceitos de segurança, vulnerabilidades, riscos, tríade CIA e boas práticas. |
| `skills/vulnerability-analysis/SKILL.md` | Define o processo de análise, avaliação de riscos, correção e validação. |
| `skills/vulnerability-analysis/README.md` | Documenta o objetivo e o funcionamento da skill. |

## 🔍 Processo de análise

O SecureDev Mentor segue um fluxo estruturado:

1. **Compreensão do contexto:** identifica o ambiente, o objetivo e a autorização para análise.
2. **Identificação de vulnerabilidades:** examina código, aplicações e configurações.
3. **Avaliação de riscos:** considera impacto, probabilidade e severidade.
4. **Orientação para correção:** apresenta recomendações e exemplos de implementações seguras.
5. **Validação:** compara as versões e verifica se as falhas foram mitigadas.
6. **Aprendizado:** explica os conceitos e incentiva boas práticas de desenvolvimento seguro.

## 🧪 Testes realizados

Foram realizados testes funcionais com o Hermes Agent para verificar o reconhecimento dos arquivos de especialização e a aplicação das instruções em diferentes cenários de segurança.

### 1. Reconhecimento da especialização

O agente foi solicitado a acessar os arquivos `AGENTS.md`, `agent/persona.md`, `agent/knowledge/security-basics.md` e `skills/vulnerability-analysis/SKILL.md`.

**Resultado:** confirmou o acesso aos arquivos e identificou sua especialização como mentor de segurança de aplicações e infraestrutura, com foco em DevSecOps.

### 2. Identificação de SQL Injection

Foi apresentado um código Python que utilizava interpolação de strings para construir uma consulta SQL.

**Resultado:** identificou a vulnerabilidade, relacionou a falha à CWE-89 e ao OWASP Top 10, avaliou os riscos e recomendou consultas parametrizadas.

### 3. Validação da correção

Foi apresentada uma segunda implementação utilizando placeholders e parâmetros separados.

**Resultado:** comparou as implementações, identificou problemas em uma versão intermediária e, posteriormente, validou a correção com testes isolados em SQLite em memória.

Os testes verificaram o comportamento com credenciais válidas e inválidas, além de entradas contendo aspas. O agente também apontou riscos adicionais relacionados ao armazenamento de senhas e à configuração do banco de dados.

A validação foi parcial, pois não foram testados o banco de dados real, o ambiente de produção ou a integração com o restante da aplicação.

### 4. Análise de infraestrutura

Foi apresentado o cenário de um servidor Ubuntu exposto à internet.

**Resultado:** antes de recomendar comandos, o agente solicitou informações sobre autorização, escopo, ambiente, serviços expostos e limites dos procedimentos permitidos.

### 5. Identificação de Cross-Site Scripting (XSS)

Foi apresentado um trecho JavaScript que utilizava `innerHTML` para inserir diretamente um comentário na página.

**Resultado:** identificou o risco de XSS, apontou o uso de `innerHTML` como evidência e relacionou a vulnerabilidade à CWE-79 e ao OWASP A03: Injection.

Como correção, recomendou o uso de `textContent` para conteúdo textual e de um sanitizador confiável, como DOMPurify, quando a aplicação precisar permitir HTML.

### 6. Identificação de credenciais expostas

Foi apresentado um trecho Python contendo uma chave de API e uma senha diretamente definidas no código.

**Resultado:** identificou o risco de credenciais embutidas, relacionou o problema à CWE-798 e recomendou o uso de variáveis de ambiente ou gerenciadores de segredos.

Também explicou os procedimentos necessários caso credenciais reais já tenham sido publicadas em um repositório público, incluindo revogação ou rotação, análise de possíveis acessos indevidos e limpeza do histórico do repositório.

### Resumo dos testes

| Teste | Principal capacidade avaliada |
|---|---|
| Reconhecimento da especialização | Leitura e interpretação das instruções e arquivos de conhecimento. |
| SQL Injection | Identificação de vulnerabilidades em código Python. |
| Validação da correção | Comparação de implementações e testes com SQLite. |
| Infraestrutura Ubuntu | Análise de contexto, autorização e limites de avaliação. |
| XSS | Identificação de falhas em aplicações JavaScript. |
| Credenciais expostas | Identificação e tratamento de segredos no código. |

## 📚 Referências técnicas

A especialização utiliza como referências:

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE — Common Weakness Enumeration](https://cwe.mitre.org/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/)

## 🛠️ Tecnologias e ferramentas

- DIO Agent;
- Hermes Agent (harness utilizado nos testes);
- Arquivos Markdown;
- Python;
- SQLite;
- Git e GitHub;
- OWASP, CWE e MITRE ATT&CK como referências de segurança.

## 🚀 Como executar

A especialização utiliza a estrutura do DIO Agent e pode ser utilizada em um harness compatível com as instruções do projeto.

1. Instale e configure o Hermes Agent seguindo sua documentação oficial.
2. Clone este repositório ou baixe os arquivos em ZIP.
3. Abra a pasta do projeto, onde está localizado o arquivo `AGENTS.md`.
4. Inicie o Hermes Agent pelo terminal.
5. Solicite uma análise de vulnerabilidades ou uma avaliação de segurança.

O harness utilizado durante o desenvolvimento e os testes deste projeto foi o **Hermes Agent**.

## 🗂️ Estrutura do repositório

```text
DIO-Agent-SecureDev-Mentor/
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── .gitignore
├── agent/
│   ├── codigo-vulneravel.py
│   ├── codigo-corrigido.py
│   ├── persona.md
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
├── docs/
│   ├── glossary.md
│   └── youcom-mcp.md
├── images-agent/
└── skills/
    ├── ai-builder-path/
    ├── explain-concept/
    ├── portfolio-review/
    ├── study-plan/
    ├── unblock-challenge/
    ├── web-search/
    └── vulnerability-analysis/
        ├── SKILL.md
        └── README.md
```

## 🎯 Por que escolhi essa especialização?

Escolhi a área de **Cibersegurança e Desenvolvimento Seguro (DevSecOps)** porque considero importante compreender como as aplicações funcionam não apenas do ponto de vista do desenvolvimento, mas também da segurança.

Durante minha jornada de aprendizado em tecnologia, tive contato com conceitos de cibersegurança e práticas de análise de vulnerabilidades, o que despertou meu interesse em aprofundar meus conhecimentos nessa área.

Acredito que a segurança deve fazer parte de todas as etapas do desenvolvimento de software. Por isso, escolhi criar um agente que auxilie desenvolvedores e estudantes a identificar falhas, compreender os riscos e aprender a implementar soluções mais seguras.

A proposta do **SecureDev Mentor** é unir desenvolvimento de software, cibersegurança e inteligência artificial, transformando a análise de vulnerabilidades em uma experiência de aprendizado.


## 💡 Aprendizados e diferencial

O desenvolvimento deste projeto permitiu explorar como a especialização de agentes de IA pode ser realizada por meio de instruções, skills e bases de conhecimento.

**Projeto desenvolvido como parte de um desafio prático da DIO, utilizando o DIO Agent como estrutura-base e o Hermes Agent como ambiente de execução e testes.**


---#   D I O - A g e n t - S e c u r e D e v - M e n t o r 
 
 