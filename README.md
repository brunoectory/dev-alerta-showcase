# 🚨 DevAlerta — Case Study & Arquitetura

[![Node.js](https://img.shields.io/badge/Node.js-22_TypeScript-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React_18-TypeScript-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Vite-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Jest](https://img.shields.io/badge/Tests-Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)](https://jestjs.io/)

> **Serviço SaaS enxuto para monitoramento de uptime, webhooks de deploy (GitHub Actions) e picos de erro 500 — com alertas diretos no WhatsApp usando um único número central, verificação OTP e SDK próprio (`devalerta-node`).**
>
> 🔒 *Produto SaaS proprietário — o código-fonte permanece privado; este repositório documenta a arquitetura, fluxos e decisões técnicas.*

---

## 🎯 O Problema e a Solução

Desenvolvedores e pequenas equipes precisam saber imediatamente quando uma API sai do ar, um deploy quebra ou ocorre um pico de erros `500` — sem configurar ferramentas complexas nem pagar caro por plataformas corporativas.

O **DevAlerta** resolve isso em minutos:

- **Zero atrito para o usuário:** o desenvolvedor informa apenas o número de WhatsApp e valida com **código OTP de 6 dígitos**, sem precisar escanear QR Code ou parear instância própria.
- **Gateway centralizado (`Baileys`):** toda a mensageria roda em um único número central operado pelo backend.
- **Worker anti-falso-positivo:** valida **3 falhas consecutivas** antes de disparar o alerta de queda, evitando notificações falsas por oscilações pontuais de rede.
- **Webhooks de Deploy (GitHub Actions):** notifica sucesso ou falha de pipelines direto no WhatsApp.
- **SDK Node.js (`devalerta-node`):** biblioteca leve para capturar picos de erro `500` diretamente nas aplicações Express/Node.js do cliente.

---

## 🏗️ Arquitetura do Sistema

```mermaid
flowchart LR
    DEV["👨‍💻 Desenvolvedor\n(Painel React + Vite)"] -->|HTTPS + JWT| NGINX["Nginx Proxy"]
    NGINX --> API["Backend API\n(Node.js 22 + Express + TS)"]
    GH["GitHub Actions\n(Webhook Deploy)"] -->|POST Webhook| API
    SDK["App Cliente\n(SDK devalerta-node)"] -->|Pico de Erro 500| API

    API --> WORKER["Worker de Uptime\n(Anti-falso-positivo: 3 falhas)"]
    API --> OTP["Verificação OTP\n(Código 6 dígitos)"]
    WORKER --> WA["Gateway WhatsApp\n(Baileys • Número Central)"]
    OTP --> WA
    WA --> PHONE["📱 WhatsApp do Desenvolvedor"]
```

---

## 🛠️ Stack Tecnológica

- **Backend:** Node.js 22, TypeScript, Express, JWT, `@whiskeysockets/baileys`, Worker de monitoramento, Jest.
- **Frontend:** React 18, TypeScript, Tailwind CSS, Vite, Nginx.
- **SDK:** `devalerta-node` (Node.js / TypeScript).
- **Infraestrutura:** Docker, Docker Compose.

---

## 📬 Contato

Desenvolvido por **Bruno Ectory** — [LinkedIn](https://www.linkedin.com/in/bruno-ectory) • [Portfólio](https://brunoectory.github.io) • [brunoectoryy@gmail.com](mailto:brunoectoryy@gmail.com)
