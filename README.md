\# 🏥 PEP Hospital



Sistema de Prontuário Eletrônico do Paciente (PEP) desenvolvido com Spring Boot e React, deployado na AWS.



🌐 \*\*Acesso ao sistema:\*\* \[http://18.220.72.36:3000](http://18.220.72.36:3000)



\## 🚀 Tecnologias



\*\*Backend\*\*

\- Java 17 + Spring Boot 3.2

\- PostgreSQL

\- Hibernate/JPA

\- REST API



\*\*Frontend\*\*

\- React + Vite

\- JavaScript

\- CSS



\*\*Infraestrutura\*\*

\- AWS EC2

\- Ubuntu 24.04



\## 📋 Funcionalidades



\- Cadastro de pacientes com busca de endereço por CEP

\- Internação com seleção de setor (UTI/Enfermaria) e leito

\- Transferência entre setores e leitos

\- Histórico de movimentações

\- Prescrições médicas

\- Relatórios médicos e de enfermagem

\- Dashboard com ocupação de leitos em tempo real



\## 🗂️ Estrutura do Projeto

```

pep-hospital/

├── backend/    # API REST - Spring Boot

└── frontend/   # Interface - React + Vite

```



\## ⚙️ Como rodar localmente



\*\*Backend\*\*

```bash

cd backend

./mvnw spring-boot:run

```



\*\*Frontend\*\*

```bash

cd frontend

npm install

npm run dev

```

