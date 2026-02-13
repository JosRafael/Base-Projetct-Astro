# Astro Starter Template

Template base para projetos web com **Astro + Tailwind + TypeScript + Docker**.

## Estrutura

```
├── src/
│   ├── components/       # Componentes reutilizáveis (.astro)
│   ├── layouts/          # Layouts de página (BaseLayout, etc)
│   ├── pages/            # Rotas automáticas (file-based routing)
│   │   ├── index.astro   # → /
│   │   ├── sobre.astro   # → /sobre
│   │   └── 404.astro     # → página de erro
│   ├── styles/           # CSS global (use Tailwind nos componentes)
│   └── types/            # Tipos TypeScript
├── public/               # Assets estáticos (favicon, imagens, etc)
├── docker/
│   ├── Dockerfile.dev    # Dev: Node + hot reload
│   ├── Dockerfile.prod   # Prod: multi-stage → Nginx (~30MB)
│   └── nginx.conf        # Config do Nginx para produção
├── docker-compose.yml        # Dev environment
├── docker-compose.prod.yml   # Prod environment
└── .github/workflows/        # CI/CD com GitHub Actions
```

## Comandos

### Desenvolvimento (com Docker)

```bash
docker compose up              # Inicia dev server com hot reload
docker compose up --build      # Rebuilda se mudou package.json
docker compose down            # Para o container
```

Acesse: **http://localhost:4321**

### Desenvolvimento (sem Docker)

```bash
npm install
npm run dev
```

### Produção

```bash
# Build e serve com Nginx
docker compose -f docker-compose.prod.yml up -d --build

# Para verificar se está rodando
docker ps

# Para parar
docker compose -f docker-compose.prod.yml down
```

Acesse: **http://localhost** (porta 80)

### Comandos úteis

```bash
# Type check
npx astro check

# Build local (sem Docker)
npm run build

# Preview do build local
npm run preview
```

## Como usar este template

1. Clone/copie este repositório
2. Edite `src/types/config.ts` com nome e descrição do seu projeto
3. Edite `src/layouts/BaseLayout.astro` para o layout que quiser
4. Crie páginas em `src/pages/` (cada arquivo = uma rota)
5. Crie componentes em `src/components/`
6. `docker compose up` e comece a codar

## Adicionando páginas

Cada arquivo `.astro` em `src/pages/` vira uma rota automaticamente:

| Arquivo | URL |
|---------|-----|
| `src/pages/index.astro` | `/` |
| `src/pages/sobre.astro` | `/sobre` |
| `src/pages/blog/index.astro` | `/blog` |
| `src/pages/blog/[slug].astro` | `/blog/qualquer-coisa` (dinâmico) |
