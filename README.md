[README.md](https://github.com/user-attachments/files/22214567/README.md)
# Betting MVP - TypeScript Multi-service (minimal)

Este repositório contém um MVP didático multi-serviço em TypeScript:
- services/auth
- services/events
- services/bets
- services/wallet
- infra: postgres + redis + reverse-proxy (simple)

Também inclui:
- stub **Odds Provider Adapter** (mock feed) em `services/events` que publica eventos/odds.
- stub **PSP integration** (Stripe sandbox example) em `services/wallet` (webhook + deposit endpoint).

> Este projeto é um ponto de partida para desenvolvimento. Não usar em produção sem auditoria, KYC, segurança, tests etc.

## Requisitos
- Docker & Docker Compose
- Node 20 (se quiser rodar local sem Docker)

## Rodando com Docker (recomendado)
1. Copie `.env.example` para `.env` e ajuste (chaves Stripe apenas para testes).
2. `docker-compose up --build`
3. Serviços disponíveis:
   - Auth: http://localhost:3100
   - Events: http://localhost:3200
   - Bets:  http://localhost:3300
   - Wallet: http://localhost:3400

## Fluxo de teste (rápido)
1. Registrar em Auth: `POST /auth/register` {email,password}
2. Login: `POST /auth/login` -> token JWT
3. Deposit (sandbox): `POST /wallet/deposit` (ou use Stripe webhook endpoint simulado)
4. Listar eventos/odds: `GET /events`
5. Fazer aposta: `POST /bets` (Authorization header)
6. Settle (admin): `POST /events/settle` (admin endpoint in events service)

