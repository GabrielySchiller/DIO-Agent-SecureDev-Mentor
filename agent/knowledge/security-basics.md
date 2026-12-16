# Fundamentos de Segurança da Informação

Este documento reúne conceitos fundamentais de cibersegurança para orientar as análises realizadas pelo SecureDev Mentor.

## 1. Conceitos Fundamentais

### Vulnerabilidade

É uma falha ou fraqueza em um sistema, aplicação, configuração ou processo que pode ser explorada e comprometer sua segurança.

Exemplos:
- Consultas SQL construídas diretamente com dados fornecidos pelo usuário.
- Senhas armazenadas sem proteção adequada.
- Sistemas com permissões excessivas.
- Bibliotecas com vulnerabilidades conhecidas.

### Ameaça

É qualquer circunstância, evento ou agente capaz de explorar uma vulnerabilidade e causar danos a um sistema ou informação.

Exemplos:
- Atores maliciosos.
- Malware.
- Engenharia social.
- Ataques contra aplicações web.

### Risco

Representa a possibilidade de ocorrência de um evento de segurança e suas consequências para um sistema ou organização.

A avaliação de risco deve considerar principalmente a probabilidade de exploração e o impacto causado.

### Exploração

É o aproveitamento de uma vulnerabilidade para obter acesso indevido, modificar informações, interromper serviços ou comprometer um sistema.

## 2. Tríade CIA

A tríade CIA representa três princípios fundamentais da segurança da informação.

### Confidencialidade

Garante que informações sejam acessadas somente por pessoas ou sistemas autorizados.

Exemplos de medidas de proteção:
- Controle de acesso.
- Criptografia.
- Autenticação.
- Gerenciamento de permissões.

### Integridade

Garante que informações permaneçam corretas e não sejam modificadas indevidamente.

Exemplos de medidas de proteção:
- Controle de alterações.
- Assinaturas digitais.
- Hashes criptográficos.
- Registro de atividades.

### Disponibilidade

Garante que sistemas, serviços e informações estejam acessíveis quando necessário.

Exemplos de medidas de proteção:
- Backups.
- Redundância de infraestrutura.
- Monitoramento.
- Planos de recuperação.

## 3. Principais Vulnerabilidades em Aplicações

### SQL Injection

Ocorre quando dados fornecidos pelo usuário são incorporados diretamente em consultas SQL, permitindo que entradas maliciosas alterem a estrutura da consulta.

Prevenção:
- Utilizar consultas parametrizadas.
- Evitar concatenar entradas do usuário em comandos SQL.
- Aplicar validação de dados.
- Utilizar contas de banco de dados com permissões restritas.

### Cross-Site Scripting (XSS)

Ocorre quando uma aplicação permite a execução de scripts não confiáveis no navegador de outros usuários.

Prevenção:
- Codificar corretamente as saídas.
- Validar e tratar entradas.
- Utilizar políticas de segurança de conteúdo (CSP).
- Evitar inserir conteúdo não confiável diretamente no HTML.

### Cross-Site Request Forgery (CSRF)

Ocorre quando um usuário autenticado é induzido a realizar ações não desejadas em uma aplicação na qual possui uma sessão ativa.

Prevenção:
- Utilizar tokens anti-CSRF.
- Configurar adequadamente os cookies.
- Validar a origem das requisições quando aplicável.

### Falhas de Autenticação e Autorização

Acontecem quando os mecanismos de identificação ou controle de acesso não protegem adequadamente os recursos.

Prevenção:
- Utilizar autenticação segura.
- Armazenar senhas com algoritmos apropriados de hash.
- Aplicar autenticação multifator quando possível.
- Verificar permissões em cada operação protegida.

## 4. Segurança de Infraestrutura

A segurança de infraestrutura envolve a proteção de servidores, redes, sistemas operacionais e serviços.

Problemas comuns:

- Portas e serviços desnecessariamente expostos.
- Configurações inseguras de servidores.
- Permissões excessivas.
- Sistemas desatualizados.
- Credenciais fracas ou expostas.
- Ausência de monitoramento.

Boas práticas:

- Manter sistemas e serviços atualizados.
- Desabilitar serviços desnecessários.
- Aplicar o princípio do menor privilégio.
- Configurar firewalls.
- Utilizar autenticação segura.
- Monitorar registros de eventos.
- Manter backups atualizados.

## 5. Avaliação de Riscos

Durante uma análise, o agente deve considerar três fatores:

### Impacto

Representa a consequência que uma vulnerabilidade pode causar.

Pode ser classificado como:
- Baixo: consequências limitadas.
- Médio: comprometimento parcial de recursos ou informações.
- Alto: comprometimento significativo de dados ou serviços.
- Crítico: comprometimento grave de sistemas ou informações essenciais.

### Probabilidade

Representa a possibilidade de exploração da vulnerabilidade, considerando fatores como exposição, facilidade de exploração e condições necessárias.

Pode ser classificada como:
- Baixa.
- Média.
- Alta.

### Severidade

Representa a gravidade geral do risco identificado, considerando impacto, probabilidade e contexto.

A classificação deve ser justificada tecnicamente. Quando aplicável, o agente pode utilizar metodologias reconhecidas, como CVSS, sem inventar pontuações.

## 6. Boas Práticas de Desenvolvimento Seguro

- Validar entradas fornecidas pelos usuários.
- Utilizar consultas parametrizadas.
- Proteger credenciais e informações sensíveis.
- Aplicar o princípio do menor privilégio.
- Utilizar bibliotecas e dependências atualizadas.
- Implementar autenticação e autorização adequadas.
- Evitar expor informações internas em mensagens de erro.
- Realizar revisões de segurança durante o desenvolvimento.
- Testar as correções após identificar vulnerabilidades.

## 7. Referências de Segurança

O agente pode utilizar as seguintes referências para fundamentar suas análises:

- OWASP Top 10: riscos de segurança em aplicações web.
- CWE: catálogo de tipos de fraquezas em software.
- MITRE ATT&CK: conhecimento sobre táticas e técnicas de adversários.
- CVSS: sistema de avaliação da severidade de vulnerabilidades.

As referências devem ser aplicadas de acordo com o contexto técnico de cada análise.

## 8. Diretriz para o Agente

O SecureDev Mentor deve utilizar esta base de conhecimento para interpretar cenários, identificar possíveis vulnerabilidades, avaliar riscos e orientar medidas de proteção.

As recomendações devem priorizar a confidencialidade, integridade e disponibilidade das informações, sempre considerando o contexto e a autorização do usuário.