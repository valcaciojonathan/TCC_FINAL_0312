# 🌱 AirSense — Sistema de Monitoramento de Ar e Clima

O **AirSense** é um projeto desenvolvido como Trabalho de Conclusão de Curso (TCC), com o objetivo de monitorar condições ambientais que influenciam o desenvolvimento das plantas.

A plataforma reúne informações como temperatura, umidade do ar, umidade do solo e luminosidade, permitindo acompanhar as condições do ambiente por meio de uma interface intuitiva.

O projeto também conta com uma experiência interativa para demonstrar conceitos de monitoramento ambiental e conscientização sobre os cuidados com as plantas.

---

## 🎯 Objetivo do projeto

Desenvolver um sistema capaz de auxiliar no acompanhamento das condições ambientais, contribuindo para uma melhor compreensão dos fatores que influenciam o desenvolvimento das plantas.

## 🚀 Funcionalidades

- **Dashboard:** visualização geral das informações ambientais.
- **Monitoramento:** acompanhamento dos indicadores de temperatura, umidade e luminosidade.
- **Alertas:** identificação e apresentação de condições que necessitam de atenção.
- **Histórico:** organização das informações de monitoramento.
- **Login e cadastro:** autenticação e gerenciamento de acesso dos usuários.
- **Experiência AirSense:** simulador ambiental, informações sobre plantas e desafio interativo de conhecimentos.

## 🛠️ Tecnologias utilizadas

### Frontend
- React.js
- JavaScript
- Material UI (MUI)
- Axios
- React Router DOM

### Backend
- Java
- Spring Boot
- Spring Data JPA
- MySQL

## 📁 Estrutura do projeto

```text
AirSense/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   └── ...
│   └── package.json
│
├── backend/
│   ├── src/
│   │   └── main/
│   └── ...
│
└── README.md
```

*Estrutura ilustrativa: os nomes das pastas podem variar conforme a organização atual do projeto.*

## ⚙️ Como executar o projeto

### 1. Pré-requisitos

Antes de iniciar, tenha instalado:

- Node.js e npm
- Java JDK
- MySQL
- Git

### 2. Clonar o repositório

```bash
git clone URL_DO_SEU_REPOSITORIO
```

Entre na pasta do projeto:

```bash
cd AirSense
```

### 3. Executar o frontend

Entre na pasta do frontend:

```bash
cd frontend
```

Instale as dependências:

```bash
npm install
```

Inicie a aplicação:

```bash
npm start
```

O frontend será disponibilizado em:

```text
http://localhost:3000
```

### 4. Configurar e executar o backend

Configure o banco de dados MySQL e as credenciais de conexão no arquivo de configuração do Spring Boot.

Crie o banco de dados:

```sql
CREATE DATABASE airsense;
```

Na pasta do backend, execute a aplicação pelo Maven:

```bash
./mvnw spring-boot:run
```

No Windows, também é possível utilizar:

```bash
mvnw.cmd spring-boot:run
```

**Observação:** as configurações de banco de dados e demais variáveis necessárias devem ser ajustadas de acordo com o ambiente de execução. Não publique senhas ou credenciais no GitHub.

## 👨‍💻 Equipe de desenvolvimento

Projeto desenvolvido por:

- Jonathan
- Gustavo
- Gabryel
- Maysa

## 🎓 Sobre o projeto

O AirSense foi desenvolvido como Trabalho de Conclusão de Curso (TCC), integrando conhecimentos de desenvolvimento web, programação, banco de dados e tecnologia aplicada ao monitoramento ambiental.

---

**AirSense — Tecnologia e inteligência a favor do desenvolvimento das plantas.** 🌿
