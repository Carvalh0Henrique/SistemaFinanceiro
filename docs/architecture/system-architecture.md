# Arquitetura Tecnica - Sistema Financeiro

## 1. Objetivo

Definir a arquitetura tecnica de referencia do Sistema Financeiro com base na stack obrigatoria do projeto, adotando a **Abordagem A: Monolito modular em monorepo**.  
Essa abordagem prioriza entrega rapida, separacao clara por dominio e evolucao incremental sem acoplamento prematuro de microservicos.

## 2. Stack Oficial

### Frontend (`apps/web`)
- React 18+
- Tailwind CSS 3+
- React Router v6
- TanStack React Query
- React Hook Form + Zod
- Axios
- date-fns

### Backend (`apps/api`)
- Node.js 20+ LTS
- Express 4+
- Prisma ORM
- Zod
- JWT (`jsonwebtoken`)
- bcrypt
- Winston

### Banco de Dados
- PostgreSQL 15+
- `created_at` e `updated_at` em todas as tabelas
- Soft delete com `deleted_at` em `Parceiro`, `Conta`, `Movimentacao`
- Constraints unicas em tabelas associativas

### Testes
- Backend: Jest + Supertest
- Frontend: Vitest + React Testing Library
- E2E: Playwright
- Meta de cobertura: minimo 80% nas regras de negocio

## 3. Visao de Alto Nivel

O sistema sera organizado em um monorepo com tres unidades principais:

1. **Web App (`apps/web`)**: interface, validacoes de formulario e orquestracao de chamadas HTTP.
2. **API (`apps/api`)**: regras de negocio, autenticacao, autorizacao, persistencia, jobs e auditoria.
3. **Shared (`packages/shared`)**: contratos de dados e schemas compartilhados para reduzir divergencia entre front e back.

### Fluxo principal
1. Usuario interage com telas React.
2. Formularios validam com RHF + Zod.
3. Requisicao segue via Axios para API Express.
4. API valida payload com Zod, autentica com JWT e aplica autorizacao.
5. Servico de dominio executa regras e persiste via Prisma.
6. API retorna DTO padronizado; React Query atualiza cache e UI.

## 4. Estrutura de Pastas de Referencia

```txt
/
├── apps/
│   ├── web/
│   │   └── src/
│   │       ├── components/
│   │       ├── pages/
│   │       ├── hooks/
│   │       ├── services/
│   │       ├── schemas/
│   │       └── utils/
│   └── api/
│       └── src/
│           ├── modules/
│           │   ├── auth/
│           │   ├── usuario/
│           │   ├── parceiro/
│           │   ├── conta/
│           │   ├── movimentacao/
│           │   ├── parcela/
│           │   ├── pagamento/
│           │   ├── banco/
│           │   ├── tipo-pagamento/
│           │   └── log/
│           ├── middlewares/
│           ├── prisma/
│           └── utils/
└── packages/
    └── shared/
        ├── src/types/
        └── src/schemas/
```

## 5. Arquitetura do Backend (Monolito Modular)

Cada modulo em `modules/<dominio>` deve conter no minimo:

- `<dominio>.routes.ts`: definicao de rotas Express.
- `<dominio>.schema.ts`: validacao Zod de body/query/params.
- `<dominio>.service.ts`: regras de negocio e orquestracao.
- `<dominio>.repository.ts` (opcional quando necessario): encapsular consultas complexas Prisma.
- `<dominio>.test.ts`: testes de unidade e/ou integracao.

### Fronteiras de responsabilidade
- **Routes**: sem regra de negocio; apenas bind de rota, validacao e resposta HTTP.
- **Service**: unico ponto para regras de negocio, invariantes e transacoes.
- **Repository**: detalhes de consulta e performance de banco.
- **Prisma client**: centralizado em `src/prisma`.

### Dominios centrais
- **Auth/Usuario**: login, refresh token, hash de senha, controle de sessao.
- **Parceiro/Conta**: cadastro e vinculacao parceiro-conta com regras de unicidade.
- **Movimentacao/Parcela/Pagamento/Juros**: ciclo financeiro principal (emissao, vencimento, liquidacao, juros).
- **TipoPagamento/Banco**: parametrizacoes financeiras e combinacoes permitidas.
- **Log**: trilha de auditoria.

## 6. Arquitetura do Frontend

### Organizacao por modulo funcional
- `pages/<modulo>/`: telas por contexto de negocio.
- `components/`: componentes reutilizaveis e independentes de pagina.
- `services/`: camada de API (Axios) com metodos semanticos.
- `schemas/`: validacoes Zod para formularios.
- `hooks/`: hooks de negocio e data fetching com React Query.

### Padrao de consumo de API
- Todas as chamadas passam por `services/http.ts` (instancia Axios).
- Interceptors para token, tratamento de erro e renovacao de sessao.
- React Query controla cache, retry, invalidacao e sincronizacao.

## 7. Contratos Compartilhados (`packages/shared`)

Responsavel por evitar desvio entre frontend e backend.

Conteudos recomendados:
- Tipos base de DTOs (`Request` / `Response`).
- Enums de dominio (status de parcela, tipo de movimentacao, etc.).
- Schemas Zod reutilizaveis entre web e api quando aplicavel.

Regra: alteracoes de contrato devem ser versionadas no mesmo commit das alteracoes consumidoras.

## 8. Modelo de Dados e Persistencia

### Diretrizes
- Modelagem Prisma aderente ao ERD atual (`db/.mermaid`).
- Chaves primarias e estrangeiras explicitas.
- Tabelas associativas com constraint unica composta.
- Soft delete em entidades obrigatorias.
- Indices para consultas por vencimento, parceiro e status financeiro.

### Entidades principais
- Usuario
- Parceiro
- Endereco
- Telefone
- Conta
- ParceiroConta
- Movimentacao
- Parcela
- Pagamento
- Juros
- Banco
- TipoPagamento
- TipoPagamentoBanco
- Log

## 9. Seguranca (Security by Design)

### API
- Validacao de entrada com Zod em 100% das rotas.
- JWT de curta duracao + refresh token com expiracao e revogacao.
- Hash de senha com bcrypt.
- Rate limiting em endpoints sensiveis (`/auth/*`).
- Middleware de autorizacao por papel/permissao em rotas criticas.
- Sanitizacao de erros para nao expor stack traces em producao.

### Web
- Nao persistir access token em `localStorage`.
- Preferir cookie `HttpOnly`/`Secure` para sessao quando arquitetura permitir.
- Limpeza de cache e estado no logout.

### Infra
- Segredos somente via variaveis de ambiente.
- Containers nao-root.
- HTTPS/TLS em todos os ambientes externos.

## 10. Observabilidade e Auditoria

- Logging estruturado com Winston (JSON em producao).
- Correlation ID por requisicao para rastreabilidade.
- Niveis padrao: `error`, `warn`, `info`, `debug`.
- Auditoria de eventos financeiros e administrativos em tabela `Log`.
- Nunca registrar dados sensiveis (senha, token, dados bancarios completos).

## 11. Jobs Agendados

1. **Atualizar parcelas vencidas (diario)**  
   Atualiza status de parcelas com vencimento passado.
2. **Limpeza de logs antigos (semanal)**  
   Remove registros acima da janela de retencao configurada.
3. **Remocao de refresh tokens expirados (diario)**  
   Limpa sessoes invalidas/expiradas.

Execucao recomendada:
- Scheduler interno no `apps/api` com lock para evitar concorrencia duplicada em horizontal scaling.
- Timezone padrao `America/Sao_Paulo` e parametros por env vars.

## 12. Ambientes e Configuracao

Variaveis obrigatorias:
- `DATABASE_URL`
- `JWT_SECRET`
- `JWT_EXPIRATION`
- `REFRESH_TOKEN_EXPIRATION`
- `NODE_ENV`
- `PORT`
- `FRONTEND_URL`
- `TIMEZONE`
- `MAX_INSTALLMENTS`
- `OVERDUE_CHECK_HOUR`

Separar arquivos por ambiente (`.env.development`, `.env.test`, `.env.production`) e nunca versionar segredos.

## 13. Estrategia de Testes

### Backend
- **Unidade** para services e funcoes puras de regra de negocio.
- **Integracao** com Supertest para contratos HTTP.
- **Banco** com cenarios de transacao e constraints.

### Frontend
- Testes de componentes criticos e formularios.
- Testes de hooks de dados (React Query) com mocks controlados.
- Validacao de fluxo de erro/sucesso em telas de negocio.

### E2E
- Fluxos criticos:
  - autenticacao
  - cadastro de parceiro/conta
  - criacao de movimentacao com parcelas
  - pagamento e atualizacao de status financeiro

## 14. Estrategia de Deploy

### Topologia recomendada
- Deploy independente de `web` e `api`.
- Banco PostgreSQL gerenciado.
- Migrations Prisma executadas no pipeline de API antes do start.

### Pipeline minimo
1. Instalar dependencias.
2. Lint + testes unitarios/integracao.
3. Build.
4. Testes E2E (ambiente de homologacao).
5. Deploy controlado por ambiente.

## 15. Evolucao Arquitetural

A arquitetura adota monolito modular como estado inicial e suporta evolucao para servicos separados quando houver:
- gargalo real de escala por dominio,
- necessidade de ciclos de deploy totalmente independentes,
- ou requisitos fortes de isolamento regulatorio.

Quando necessario, a extraçao deve iniciar por modulos de alta autonomia (ex.: `pagamento`), mantendo contratos estaveis definidos em `packages/shared`.

## 16. Decisoes Arquiteturais (ADR Resumido)

- **ADR-001**: Monolito modular em monorepo foi escolhido por menor custo operacional inicial e alinhamento com estrutura obrigatoria do projeto.
- **ADR-002**: Contratos compartilhados em `packages/shared` para reduzir quebra de integracao entre front e back.
- **ADR-003**: Validacao dupla (frontend e backend) para defesa em profundidade.
- **ADR-004**: Soft delete em entidades financeiras chave para rastreabilidade e recuperacao segura.
