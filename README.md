# NickolAI · vitrine

Painel pessoal em produção, com finanças, hábitos, projetos e agenda, construído com **segurança como requisito desde o primeiro dia**.

O código é privado, porque o sistema guarda dados pessoais reais. Este repositório mostra a arquitetura, as decisões de segurança e a estratégia de testes.

**Stack:** React 19 · TypeScript · Vite · Supabase (Postgres, Auth e RLS) · Cloudflare Workers · GitHub Actions

## Arquitetura

```mermaid
flowchart LR
  U[Navegador<br/>React 19 + Vite] -->|página e arquivos, com CSP| W[Cloudflare Workers]
  U -->|login com segunda etapa| A[Supabase Auth]
  U -->|consultas com a sessão do usuário| DB[(Supabase Postgres<br/>RLS forçado)]
  subgraph CI[GitHub Actions]
    T[tipos · lint · testes de unidade<br/>pgTAP · ponta a ponta · auditoria] --> M[aplica migrações do banco]
    M --> P[publica a branch producao]
  end
  P --> W
  M --> DB
```

## Segurança

- **Login com segunda etapa (MFA):** os dados só abrem depois da segunda etapa concluída.
- **Row Level Security ligado e forçado** em todas as tabelas, com políticas por usuário. O dono de cada linha é preenchido pelo banco, nunca pelo navegador.
- **Testes pgTAP de isolamento**, que provam que um usuário não enxerga nem altera os dados de outro.
- **Funções privilegiadas isoladas** num schema privado, sem acesso público.
- **Content Security Policy** sem scripts inline e nenhuma chave secreta no front-end.
- **Cadeia de dependências controlada:** versões exatas, publicadas há pelo menos duas semanas. O CI barra vulnerabilidades altas ou críticas, e as Actions são fixadas por hash.
- **Mensagens de erro de login neutras**, que não revelam se um e-mail existe.

## Qualidade

- **Mais de 150 arquivos de teste automatizado:** unidade (Vitest), ponta a ponta (Playwright) e banco (pgTAP).
- **CI em toda mudança:** verificação de tipos, lint, testes, orçamento de tamanho do pacote e auditoria de dependências.
- **Publicação só com tudo verde:** o CI aplica as migrações do banco e copia a `main` para a branch `producao`, que é a única publicada.

## Como foi construído

Especificação e plano escritos antes do código. Desenvolvimento assistido por IA, com revisões independentes de banco, interface e testes, além de revisão de código e de segurança ao fim de cada etapa. Mais de 230 commits desde outubro de 2026.

---

Feito por [Nickolas Vidoto Takahashi](https://www.linkedin.com/in/nickolasvidoto).
