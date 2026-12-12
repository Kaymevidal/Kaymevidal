<div align="center">

# Kayo Meira Vidal

**Desenvolvedor Backend — Java &amp; Spring Boot · Python**

[![Disponível para contratação](https://img.shields.io/badge/DISPON%C3%8DVEL_PARA_CONTRATA%C3%87%C3%83O-success?style=for-the-badge&logo=checkmarx&logoColor=white)](mailto:kayomeiravidal@gmail.com)
[![Remoto full-time](https://img.shields.io/badge/REMOTO_FULL--TIME-2F81F7?style=for-the-badge&logo=googlemeet&logoColor=white)](#contato)
[![Início imediato](https://img.shields.io/badge/IN%C3%8DCIO_IMEDIATO-orange?style=for-the-badge&logo=rocket&logoColor=white)](#contato)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kayovidal)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kayomeiravidal@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5515996889614)

</div>

---

## Sobre

Desenvolvedor Backend focado em **Java + Spring Boot** e **Python**, buscando a primeira
posição formal como **Desenvolvedor Backend Júnior ou Estagiário**, em regime **100%
remoto**, com disponibilidade imediata.

- **Freelancer Backend (7+ meses)** — desenvolvimento e manutenção de APIs REST em
  Java 17/21 e Spring Boot 3.x para múltiplos clientes, da modelagem de dados ao deploy.
- **Suporte Técnico — Prefeitura Municipal (4 meses)** — atuação em ambiente de produção
  e infraestrutura de TI de um órgão público.
- **Estudante de Análise e Desenvolvimento de Sistemas** — UNINTER, cursando.

O que procuro: uma equipe onde eu possa aprender com revisão de código e assumir
responsabilidade sobre o que entrego.

## Como eu trabalho

As decisões abaixo estão aplicadas nos repositórios públicos deste perfil, não são
declarações de intenção:

- **Separação de camadas levada a sério.** No OrçaFood, o módulo de domínio é Java puro e
  o `maven-enforcer-plugin` quebra o build se alguém adicionar qualquer dependência de
  framework nele. Foi o que permitiu trocar a interface desktop original pela web sem
  reescrever regra de negócio.
- **Testes onde o erro custa caro.** Testes parametrizados com tabela de casos nas regras
  de cálculo, e testes de persistência contra PostgreSQL real em vez de banco em memória.
- **Ambiente reprodutível.** Docker e Docker Compose nos projetos que precisam de banco,
  com instruções de execução que funcionam a partir do clone.
- **Migrations versionadas** com Flyway nos projetos que vão para produção.
- **Documentação que corresponde ao código.** Quando algo não está implementado, o README
  diz que não está.

## Stack

**Backend**
![Java](https://img.shields.io/badge/Java_17_|_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)

**Dados**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Hibernate](https://img.shields.io/badge/JPA_|_Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**Infra e ferramentas**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Frontend, quando o projeto pede**
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)

## Projetos

### [OrçaFood](https://github.com/Kaymevidal/orcamix) — compras e cotação para restaurantes

SaaS que conecta restaurante e fornecedor: contagem de estoque dividida por funcionário,
cálculo de necessidade de compra, rodada de cotação por link e comparação de preços até o
pedido. Funcionários e fornecedores participam por link, sem cadastro e sem login.

Maven multi-módulo em arquitetura hexagonal, com a regra de dependência verificada no
build. SQL explícito com `JdbcClient`, sem JPA. Isolamento entre estabelecimentos
garantido no código e reforçado por chaves compostas no banco. Deploy automatizado com
backup antes de cada atualização e rollback automático.

`Java 21` `Spring Boot` `PostgreSQL` `Flyway` `Thymeleaf + htmx` `Docker` `Caddy`

### [AssinaAE](https://github.com/Kaymevidal/AssinaAE) — assinatura digital de contratos

Profissional e cliente assinam o mesmo PDF; o cliente nunca faz login, recebe o link por
e-mail. A assinatura é desenhada em canvas, posicionada sobre a pré-visualização real do
PDF e embutida no documento a cada confirmação. Conversão DOCX ⇄ PDF no servidor.

`Java 17` `Spring Boot` `React` `PostgreSQL` `Flyway` `PDFBox` `Docker` `CI`

### [Sistema de Escala](https://github.com/Kaymevidal/sistema-de-escala) — escalonamento de equipes

Geração de escalas respeitando limite de dias consecutivos, descanso obrigatório e mínimo
de pessoal por turno. Dois serviços separados: o backend em Django e um serviço de
autenticação em Spring Boot que emite JWT, validado localmente pelo backend.

`Python / Django` `Java / Spring Boot` `React + TypeScript` `PostgreSQL` `Docker`

### [Job Automation Pro](https://github.com/Kaymevidal/job-automation) — triagem de vagas com IA local

Aplicativo desktop que coleta vagas, pontua a compatibilidade com o perfil e adapta o
currículo usando um LLM rodando localmente via Ollama — sem enviar dados a terceiros.

`Python` `PyQt6` `Ollama` `Docker`

### [Script IA Remota](https://github.com/Kaymevidal/Script-IA-Remota) — servidor de IA headless

Servidor Flask que expõe um modelo local do Ollama por HTTP, com respostas em streaming
via Server-Sent Events e histórico de conversas.

`Python` `Flask` `SSE` `Ollama`

### [Rede Social Minimalista](https://github.com/Kaymevidal/Rede-social-minimalist) — API REST de estudo

API com usuários, posts, curtidas, seguidores e feed paginado. Projeto de estudo de
modelagem e design de API; a camada de autenticação ainda não foi implementada e o README
declara isso abertamente.

`Java 21` `Spring Boot 3` `JPA / Hibernate` `MySQL` `Docker`

## Contato

Disponível imediatamente para oportunidades remotas como Desenvolvedor Backend Júnior ou
Estagiário.

[![LinkedIn](https://img.shields.io/badge/Conectar_no_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kayovidal)
[![Email](https://img.shields.io/badge/Enviar_email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kayomeiravidal@gmail.com)
[![WhatsApp](https://img.shields.io/badge/Chamar_no_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5515996889614)

Itapetininga, SP — Brasil
