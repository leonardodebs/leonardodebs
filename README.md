<h1 align="center">Olá! Eu sou Leonardo 👋</h1>

<p align="center">
  <b>DevOps & Cloud  Engineer</b><br>
  AWS • Oracle OCI • Terraform • DevOps
</p>

<p align="center">
  <a href="https://leonardodebs.dev">🌐 Portfólio</a> •
  <a href="https://www.linkedin.com/in/leonardo-debs/">💼 LinkedIn</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900" />
  <img src="https://img.shields.io/badge/Oracle_OCI-F80000?style=for-the-badge&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" />
</p>

---

DevOps Cloud Engineer atuando com AWS e Oracle OCI em ambientes multi-cliente de produção. Trabalho na interseção entre infraestrutura, cloud computing e automação, construindo soluções escaláveis, seguras e versionadas como código.

## 🔹 Sobre mim

* 🎓 Tecnólogo em Segurança da Informação (Senac Goiás)
* 🔐 DevOps Engineer na Vobys Gestão de Pessoas: sustentação da plataforma de Folha de Pagamento em clientes do setor público, com banco Oracle, observabilidade e resposta a incidentes
* 📜 AWS Certified Cloud Practitioner (CLF-C01), expirada em out/2025
* ☁️ Trajetória de baixo para cima: do suporte técnico a Coordenador de TI, hoje focado em cloud e DevOps
* 🏗️ Terraform e automação com Python, com pipelines CI/CD em GitHub Actions e GitLab CI
* 🐧 Ambientes Linux e migrações híbridas de on-premise para cloud
* 🤖 Explorando IA generativa aplicada à infraestrutura
* 📍 Goiânia, GO, Brasil

## 🛠️ Tecnologias & Ferramentas

**Cloud**
AWS (EC2, VPC, S3, IAM, Lambda, RDS, CloudWatch, Route 53, ELB) • Oracle OCI (VCN, Compute, Object/Block Storage, Functions, Monitoring) • Noções de Azure e GCP

**IaC & Automação**
Terraform (módulos reutilizáveis, remote state, tfvars por cliente) • Ansible • Python • Bash • HCL

**CI/CD & Containers**
GitLab CI/CD • GitHub Actions com OIDC • Docker • Kubernetes

**Desenvolvimento**
Python • JavaScript • Node.js • React • SQL

**Observabilidade**
Prometheus • Grafana • Zabbix • AWS CloudWatch • OCI Monitoring • node_exporter • cAdvisor

**Segurança**
IAM least privilege • Secrets Manager • GuardDuty • CloudTrail • AWS Config • Hardening Linux • Firewall • WAF • SIEM

**Bancos de Dados**
PostgreSQL (self-managed e Amazon RDS) • DynamoDB • MySQL

**Sistemas, Redes & Virtualização**
Linux (Ubuntu, Red Hat, Rocky, CentOS) • Windows Server • VMware vSphere ESXi • Hyper-V • VPN • pfSense • MikroTik • NGINX

**Ferramentas**
Git • VS Code • DBeaver • GLPI

## 🏅 Certificações & Formação

* 🎓 **AWS Certified Cloud Practitioner** (CLF-C01), Amazon Web Services, expirada em out/2025
* 🎓 **Tecnólogo em Segurança da Informação**, Senac Goiás

## 🔭 No momento

* 🧠 Explorando IA aplicada à infraestrutura: LLMs, RAG e agentes para operações
* 📦 Aprofundando Kubernetes, GitOps e observabilidade em cloud
* 🛠️ Publicando projetos de automação (Terraform, Python/Boto3) no OCI e AWS

## ☁️ Projetos Cloud, DevOps & IA

### 📰 Tech Insights Blog (TechPulse AI) ⭐

Blog técnico **totalmente automatizado**. Um workflow diário no GitHub Actions ingere feeds RSS por categoria, gera análises com **Claude Haiku 4.5**, valida em um quality gate com retry e feedback, publica via SSG e faz cross-post no LinkedIn. Zero intervenção manual.

**Stack:** GitHub Actions • Claude Haiku 4.5 • React + Vite • TypeScript • Supabase

🌐 [Site](https://leonardodebs.github.io/tech-insights-blog/) · 🔗 [Repositório](https://github.com/leonardodebs/tech-insights-blog)

### 🏠 Homelab de Infraestrutura, DevOps e SRE

Dois servidores Ubuntu rodando 24/7 em casa, com a stack em Docker e tudo tratado como código: DNS com AdGuard Home + Unbound, observabilidade com Grafana, Prometheus, Uptime Kuma e Beszel, hardening com UFW e fail2ban, backup criptografado com Restic e teste de restauração. Incidentes, decisões e runbooks documentados no próprio repositório.

**Stack:** Ubuntu Server • Docker • Grafana • Prometheus • Restic • Caddy • n8n

🌐 [Documentação](https://leonardodebs.github.io/homelab-infrastructure-server/) · 🔗 [Servidor de infraestrutura](https://github.com/leonardodebs/homelab-infrastructure-server) · 🔗 [Servidor de automação](https://github.com/leonardodebs/homelab-automation-server)

### 📡 Observability Platform with AIOps

Laboratório de **observabilidade com AIOps**. Um agente Python coleta métricas a cada 30s, logs entram via Fluent Bit e Redis Streams, o **AWS Bedrock (Claude)** analisa e detecta anomalias, e alertas inteligentes saem por Slack, Email e PagerDuty, com dashboard em tempo real via WebSocket.

**Stack:** Python • FastAPI • AWS Bedrock • Redis Streams • InfluxDB • PostgreSQL

🔗 [Repositório](https://github.com/leonardodebs/Observability-Platform-with-AIOps)

### 🏗️ AWS Production VPC Architecture

Arquitetura de VPC para produção na AWS seguindo o **Well-Architected Framework**. Multi-AZ com três camadas de subnets (pública, privada e de banco), NAT Gateway por AZ, VPC Endpoints, Flow Logs e configuração por ambiente (dev, staging, prod), provisionada inteiramente com Terraform.

**Stack:** Terraform • AWS VPC • EC2 • IAM • HCL

🔗 [Repositório](https://github.com/leonardodebs/AWS-Production-VPC-Architecture)

### 🌐 OCI Production VCN Architecture

Fundação de rede **OCI** com Terraform, seguindo princípios Well-Architected dentro do Always Free Tier: VCN multi-subnet, security lists, route tables e Internet Gateway como módulos reutilizáveis.

**Stack:** Terraform • Oracle Cloud • OCI VCN • HCL • IaC

🔗 [Repositório](https://github.com/leonardodebs/OCI-Production-VCN-Architecture)

### ⚙️ DevOps Full Stack AWS

Projeto DevOps **end-to-end** na AWS. Aplicação FastAPI empacotada com Docker, infraestrutura provisionada com Terraform, CI/CD automatizado via GitHub Actions e observabilidade com CloudWatch mais stack local Prometheus e Grafana.

**Stack:** Terraform • Docker • GitHub Actions • FastAPI • Prometheus + Grafana

🔗 [Repositório](https://github.com/leonardodebs/devops-full-stack-aws)

### 🔐 AWS Security Audit Tool

**Auditoria de segurança automatizada** para contas AWS: cinco verificações cobrindo S3, IAM, EC2 (multi-região) e CloudTrail, relatórios em JSON e HTML, dashboard React e alertas via SNS. Implantável como Lambda agendada via Terraform, com testes unitários usando moto.

**Stack:** Python • Boto3 • AWS Lambda • AWS SNS • Security

🔗 [Repositório](https://github.com/leonardodebs/AWS-Security-Audit-Tool)

### 🧰 Cloud Automation Toolkit

Orquestração AWS via **CLI (Typer)** e dashboard web em **Streamlit**. Gerencia ciclo de vida de EC2 e EBS, sincronização e políticas de retenção no S3, instâncias e snapshots RDS, auditoria IAM e CloudWatch, construído com Python e Boto3.

**Stack:** Python • Boto3 • Typer • Streamlit • AWS

🔗 [Repositório](https://github.com/leonardodebs/Cloud-Automation-Toolkit-Python-AWS)

### 💰 CloudCost IQ

Dashboard de **observabilidade de custos cloud** para AWS. Consulta o Cost Explorer via IAM role de menor privilégio, detecta anomalias de gasto com algoritmo de média móvel e gera relatório de governança de tags. Backend FastAPI, frontend React e PostgreSQL.

**Stack:** Python • FastAPI • React • AWS Cost Explorer • PostgreSQL

🔗 [Repositório](https://github.com/leonardodebs/Infrastructure-Cost-Intelligence-Dashboard)

### ☁️ Multi-Cloud File Uploader

GUI desktop para **upload de arquivos pesados** como backups de banco de dados (testado com 10 GB+) no Amazon S3 ou Oracle Cloud OCI Object Storage. Progresso em tempo real, credenciais seguras via .env e suporte à OCI S3 Compatibility API.

**Stack:** Python • Boto3 • OCI SDK • Tkinter • .env

🔗 [Repositório](https://github.com/leonardodebs/upar_objetos_buckets_aws_oracle)

### 🏗️ Terraform: Básico ao Avançado

Repositório de **estudos e exemplos práticos de Terraform**, focado no provisionamento automatizado de infraestrutura cloud.

**Conteúdo abordado:**
* 📦 Criação de recursos básicos
* 🌐 Provisionamento de **VPC**
* ⚙️ Automação de infraestrutura
* ☁️ Boas práticas para ambientes AWS

**Stack:** Terraform • Infrastructure as Code • AWS

🔗 [Repositório](https://github.com/leonardodebs/terraform-basico-ao-avancado)

## 💻 Projetos Pessoais

### 💰 My Finance Hub

Aplicação **Full Stack de gestão financeira pessoal** com dashboards e controle de despesas.

**Principais recursos:**
* 📊 Dashboard financeiro
* 👤 Autenticação com **JWT**
* 🏢 Arquitetura **multi-tenant**
* 🗄️ Banco de dados **PostgreSQL**

**Stack:** React • Node.js • PostgreSQL

🔗 [Repositório](https://github.com/leonardodebs/my-finance-hub)

## 📊 Estatísticas

<div align="center">
  <img width="80%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=leonardodebs&theme=github_dark" />
  <br/>
  <img height="200em" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=leonardodebs&theme=github_dark" />
  <img height="200em" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=leonardodebs&theme=github_dark" />
  <br/>
  <img height="200em" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=leonardodebs&theme=github_dark" />
  <img height="200em" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=leonardodebs&theme=github_dark&utcOffset=-3" />
</div>

---

Trato infraestrutura como produto: versionada, modular e projetada para ser mantida por qualquer engenheiro do time. Minha base on-premises em servidores, redes, virtualização VMware e segurança da informação sustenta a especialidade em migrações híbridas e modernização de infraestrutura.

## 🌐 Conecte-se comigo

* 🌐 Portfólio: https://leonardodebs.dev
* 💼 LinkedIn: https://www.linkedin.com/in/leonardo-debs/
