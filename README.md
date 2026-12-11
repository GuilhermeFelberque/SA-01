# 🖥️ Sistema de Gestão de Chamados

Sistema web desenvolvido para gerenciamento de chamados de suporte técnico, com controle de usuários, prioridades, níveis de atendimento e acompanhamento de solicitações.

O projeto foi desenvolvido utilizando **Java e Spring Boot**, com banco de dados MySQL e interface web responsiva.

## 📌 Sobre o Projeto

O Sistema de Gestão de Chamados tem como objetivo organizar e facilitar o atendimento de solicitações de suporte técnico, permitindo registrar problemas, encaminhar chamados para equipes responsáveis, acompanhar prazos e documentar soluções.

A aplicação utiliza três níveis de suporte:

- **N1:** Primeiro nível de atendimento e resolução de problemas básicos.
- **N2:** Suporte técnico intermediário para problemas que exigem análise especializada.
- **N3:** Especialistas responsáveis por problemas complexos.

## 🚀 Tecnologias Utilizadas

- Java 17
- Spring Boot 3.3.5
- Spring Security
- Spring Data JPA
- Thymeleaf
- Bootstrap 5
- MySQL 8
- Maven

## ⚙️ Funcionalidades

### 👥 Gerenciamento de Usuários
- Cadastro e autenticação de usuários.
- Controle de acesso por perfil.
- Perfis de solicitante, técnico e supervisor.
- Controle de permissões.

### 🎫 Gestão de Chamados
- Abertura e acompanhamento de chamados.
- Classificação por categorias.
- Diferenciação entre incidentes, solicitações e melhorias.
- Definição de impacto e urgência.
- Cálculo automático de prioridade.
- Controle de status.
- Atribuição de responsáveis.

### 🔄 Fluxo de Atendimento
- Organização dos atendimentos em N1, N2 e N3.
- Escalonamento entre níveis de suporte.
- Histórico de movimentações.
- Registro obrigatório da solução antes do encerramento.
- Aprovação ou reprovação da solução pelo solicitante.

### ⏱️ SLA e Prioridades
- Definição de prazos de atendimento.
- Controle de níveis de prioridade.
- Monitoramento de chamados pendentes.
- Alertas de vencimento de SLA.
- Escalonamento automático de chamados conforme as regras configuradas.

### 📚 Base de Conhecimento
- Artigos com orientações técnicas.
- Registro de soluções para problemas recorrentes.
- Consulta de procedimentos de atendimento.

### 💻 Suporte Remoto
- Solicitação de acesso remoto.
- Aprovação ou recusa pelo solicitante.
- Registro de diagnóstico técnico.

### 📊 Dashboard
- Painel de acompanhamento.
- Indicadores de chamados.
- Visualização da situação dos atendimentos.
- Acompanhamento do desempenho do suporte.

## 🗄️ Banco de Dados

O projeto utiliza MySQL para armazenar:

- Usuários e permissões.
- Chamados.
- Categorias.
- Níveis de suporte.
- Histórico de atendimentos.
- Artigos da base de conhecimento.
- Informações de prioridades e prazos.

O banco utilizado é `chamados_db`.

## 🛠️ Como Executar o Projeto

### Pré-requisitos

Antes de executar, instale:

- Java JDK 17 ou superior.
- MySQL 8.
- Maven 3.8 ou superior.

### 1. Clonar o repositório

```bash
git clone URL_DO_SEU_REPOSITORIO
```

### 2. Entrar na pasta do projeto

```bash
cd SA-01-main/sistema-chamados
```

### 3. Configurar o banco de dados

O sistema utiliza as seguintes configurações padrão:

- Host: localhost
- Porta: 3306
- Banco: chamados_db
- Usuário: root

Caso seu MySQL tenha senha, configure a variável `DB_PASSWORD`.

### 4. Inicializar o banco pela primeira vez

No PowerShell:

```powershell
$env:DB_USER="root"
$env:DB_PASSWORD="SUA_SENHA_DO_MYSQL"
$env:DB_INIT="always"
mvn spring-boot:run
```

**Atenção:** `DB_INIT=always` recria as tabelas e carrega os dados de demonstração. Utilize somente na primeira instalação ou quando desejar restaurar a base de demonstração.

### 5. Executar normalmente nas próximas vezes

```powershell
$env:DB_INIT="never"
mvn spring-boot:run
```

### 6. Acessar o sistema

Abra o navegador e acesse:

http://localhost:8080

## 🔐 Usuários de Demonstração

O projeto possui contas fictícias para testar os diferentes perfis.

| Perfil | Login |
|---|---|
| Supervisor | supervisor@softhouse.com |
| Técnico N1 | ana.n1@softhouse.com |
| Técnico N2 | carla.n2@softhouse.com |
| Técnico N3 | daniel.n3@softhouse.com |
| Solicitante | joao@alfavarejo.com.br |

As senhas individuais de demonstração estão documentadas no projeto. Utilize-as apenas em ambiente de testes e nunca em uma instalação real.

## 📂 Estrutura do Projeto

```text
sistema-chamados/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── br/com/equipe3/chamados/
│       │       ├── model/
│       │       ├── repository/
│       │       ├── service/
│       │       ├── web/
│       │       └── config/
│       │
│       └── resources/
│           ├── templates/
│           ├── schema.sql
│           ├── data.sql
│           └── application.properties
│
├── docs/
│   ├── DOCUMENTACAO.md
│   └── fluxograma-atendimento.png
│
├── sql/
│   ├── 01_schema.sql
│   └── 02_data.sql
│
├── pom.xml
└── README.md
```

## 📄 Documentação

A documentação técnica completa está disponível na pasta `docs`, contendo:

- Arquitetura da solução.
- Organização dos usuários e grupos.
- Categorias e prioridades.
- Regras de atendimento.
- Fluxograma do processo.
- Simulação de chamados.
- Indicadores e resultados.

## 🎯 Objetivo Acadêmico

Projeto desenvolvido como atividade prática da área de Desenvolvimento de Sistemas, com o objetivo de aplicar conhecimentos de programação Java, banco de dados, desenvolvimento web, segurança da informação e organização de processos de suporte técnico.

---

**Sistema de Gestão de Chamados – Equipe 3**

Desenvolvido para fins educacionais.
