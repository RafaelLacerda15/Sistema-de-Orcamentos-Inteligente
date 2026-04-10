# 💰 Sistema de Orçamentos Inteligente – Flask + Evolution API (Ello's Brand)

**Micro SaaS completo para geração, gerenciamento e envio automatizado de orçamentos** via WhatsApp.  

Sistema web que permite criar orçamentos profissionais, acompanhar status em tempo real e enviar diretamente pelo WhatsApp usando a Evolution API. Desenvolvido com foco em performance, escalabilidade e experiência de usuário fluida.

Projeto que demonstra domínio em backend Python, integração de APIs externas, banco de dados relacional e deploy production-ready com Docker, Gunicorn e Nginx.

---

### ✨ Principais Funcionalidades

- 📝 **Criação e edição** de orçamentos com itens, valores, descontos e condições  
- 📧 **Envio automático** de orçamentos via WhatsApp (Evolution API)  
- 🔄 **Rastreamento de status** (Rascunho, Enviado, Aprovado, Rejeitado, Pago)  
- 📊 **Dashboard** em tempo real com métricas de conversão e faturamento  
- 👥 **Gerenciamento de clientes** e histórico de orçamentos  
- 📱 **Interface responsiva** (HTML + CSS + JavaScript)  
- 🐳 **Containerização completa** com Docker, Gunicorn e Nginx  
- 🗄️ **PostgreSQL** como banco de dados principal  

---

### 🛠️ Tecnologias Utilizadas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Evolution API](https://img.shields.io/badge/Evolution%20API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

### 🚀 Quick Start

#### Com Docker (recomendado – ambiente completo)

```bash
# 1. Clone o repositório
git clone https://github.com/RafaelLacerda15/sistema-orcamentos-flask.git
cd sistema-orcamentos-flask

# 2. Configure as variáveis de ambiente
cp .env.example .env

# 3. Inicie todos os serviços
docker-compose up -d

# 4. Acesse a aplicação
# → http://localhost
