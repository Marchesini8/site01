# Site Mercado Livre (projeto local)

## Requisitos
- Node.js 18 ou superior
- npm

## Instalação
```bash
npm install
```

## Configuração
Copie `.env.example` para `.env` e preencha as credenciais da integração de pagamento PIX, caso queira habilitar o checkout real.

## Executar
```bash
node server.js
```

Acesse: http://localhost:3000

Verificação do servidor: http://localhost:3000/health

> Nunca envie o arquivo `.env` ao GitHub. Ele contém credenciais privadas.