# Guia Completo: Docker + Deploy Automatizado na Hostinger

> Tudo que você precisa saber para usar Docker em qualquer projeto e subir para produção com um `git push`.

---

## PARTE 1 — DOCKER: O QUE VOCÊ PRECISA SABER

### O que é Docker (sem enrolação)

Docker empacota seu projeto inteiro (código + dependências + sistema operacional) numa "caixa" chamada **container**. Essa caixa roda igual em qualquer lugar: seu PC, o PC do colega, ou o servidor de produção.

Sem Docker: "funciona na minha máquina" → quebra no servidor.
Com Docker: funciona igual em todo lugar.

### Os 3 conceitos que importam

```
Dockerfile  → Receita de como montar a caixa (imagem)
Image       → A caixa pronta (snapshot do seu app)
Container   → A caixa rodando (instância viva da imagem)
```

Analogia: Dockerfile é a receita do bolo, Image é o bolo pronto, Container é a fatia servida no prato.

### Os 4 arquivos Docker do seu projeto

```
meu-projeto/
├── docker/
│   ├── Dockerfile.dev      # Para desenvolvimento (hot reload)
│   ├── Dockerfile.prod     # Para produção (multi-stage com Nginx)
│   └── nginx.conf          # Configuração do servidor web
├── docker-compose.yml      # Orquestra containers em dev
├── docker-compose.prod.yml # Orquestra containers em prod
└── .dockerignore            # Arquivos que o Docker deve ignorar
```

### Dockerfile.dev — Desenvolvimento

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install
EXPOSE 4321
CMD ["npm", "run", "dev"]
```

**O que faz:** Instala Node, copia dependências, roda `npm run dev`.
O código fonte é montado via volume (docker-compose), então toda vez que você salva um arquivo, o browser atualiza automaticamente.

### Dockerfile.prod — Produção (Multi-Stage Build)

```dockerfile
# Stage 1: Build com Node
FROM node:22-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Serve com Nginx
FROM nginx:1.27-alpine AS runtime
RUN rm /etc/nginx/conf.d/default.conf
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**O que faz:**
1. Compila seu projeto com Node (stage 1)
2. Copia APENAS os arquivos estáticos finais para uma imagem Nginx limpa (stage 2)
3. Resultado: imagem final de ~30MB (sem Node, sem node_modules, sem código fonte)

**Por que multi-stage?** Segurança (não expõe código fonte), performance (Nginx serve estático muito mais rápido que Node), tamanho (30MB vs 500MB+).

### docker-compose.yml — Orquestração

Docker Compose gerencia um ou mais containers com um único comando.

**Dev:**
```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile.dev
    ports:
      - "4321:4321"     # porta-local:porta-container
    volumes:
      - .:/app          # monta código fonte (hot reload)
      - /app/node_modules  # protege node_modules do container
```

**Prod:**
```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile.prod
    ports:
      - "80:80"
    restart: unless-stopped
```

### Comandos Docker essenciais

```bash
# ===== DIA A DIA =====
docker compose up                  # Inicia dev (com logs no terminal)
docker compose up -d               # Inicia dev em background
docker compose down                # Para tudo
docker compose up --build          # Rebuilda (após mudar package.json)
docker compose logs -f             # Ver logs em tempo real

# ===== PRODUÇÃO =====
docker compose -f docker-compose.prod.yml up -d --build   # Deploy prod
docker compose -f docker-compose.prod.yml down             # Para prod

# ===== DIAGNÓSTICO =====
docker ps                          # Containers rodando
docker ps -a                       # Todos os containers (incluindo parados)
docker logs <container_id>         # Logs de um container específico
docker exec -it <container_id> sh  # Entrar dentro do container

# ===== LIMPEZA =====
docker system prune -a             # Remove tudo que não está em uso
docker image prune                 # Remove imagens sem uso
docker volume prune                # Remove volumes sem uso
```

### .dockerignore — O que NÃO vai pro container

```
node_modules
dist
.git
.github
.vscode
*.md
.env*
```

Sem isso, o Docker copia `node_modules` local (que pode ter binários do Windows) para dentro do container Linux e quebra tudo.

---

## PARTE 2 — HOSTINGER VPS + DOCKER

### O que você precisa comprar

**Hostinger VPS com Docker** (não é hospedagem compartilhada!).
O plano mais barato (KVM 1) já é suficiente para projetos de teste.
Link: https://www.hostinger.com/docker-hosting

Ao criar o VPS, escolha o template **Ubuntu 24.04 com Docker** — já vem com Docker e Docker Compose pré-instalados.

### Acessando seu VPS pela primeira vez

```bash
# No seu terminal (PowerShell/CMD no Windows, Terminal no Mac/Linux)
ssh root@SEU_IP_DO_VPS

# Primeira vez vai pedir pra confirmar a conexão:
# "Are you sure you want to continue connecting?" → digita "yes"
# Depois digita a senha que você definiu no hPanel
```

### Conectando seu domínio ao VPS

1. Vá no **hPanel** da Hostinger → **DNS Zone**
2. Crie/edite o registro **A**:
   - **Type:** A
   - **Name:** @ (ou o subdomínio que quiser, ex: "teste")
   - **Points to:** IP do seu VPS
   - **TTL:** 14400
3. Aguarde propagação (pode levar até 24h, geralmente menos de 1h)

Para subdomínio de teste:
- **Name:** teste
- Resultado: `teste.seudominio.com`

### Testando manualmente (antes de automatizar)

```bash
# 1. Acesse seu VPS
ssh root@SEU_IP_DO_VPS

# 2. Clone seu projeto
git clone https://github.com/SEU_USUARIO/SEU_REPO.git
cd SEU_REPO

# 3. Suba em produção
docker compose -f docker-compose.prod.yml up -d --build

# 4. Teste no navegador
# http://SEU_IP_DO_VPS → deve mostrar seu site
# http://seudominio.com → depois que o DNS propagar
```

---

## PARTE 3 — DEPLOY AUTOMATIZADO (git push → produção)

Existem duas formas de automatizar. A Hostinger tem uma oficial.

### Opção A: GitHub Action oficial da Hostinger (mais simples)

A Hostinger criou a action `hostinger/deploy-on-vps@v2` que faz tudo automaticamente. Essa é a forma mais fácil.

#### Passo 1: Gerar API Key da Hostinger
1. Acesse **hPanel** → **Conta** → **API**
2. Gere uma nova chave de API
3. Guarde essa chave (vai usar no GitHub)

#### Passo 2: Pegar o VM ID
- Seu hostname padrão é algo como `srv123456.hstgr.cloud`
- O VM ID é o número: `123456`
- Ou olhe na URL: `https://hpanel.hostinger.com/vps/123456/overview`

#### Passo 3: Configurar secrets no GitHub
Vá em **Settings → Secrets and variables → Actions** no seu repositório:

| Secret/Variable | Valor | Tipo |
|-----------------|-------|------|
| `HOSTINGER_API_KEY` | Sua chave de API | Secret |
| `HOSTINGER_VM_ID` | Seu VM ID (ex: 123456) | Variable |

#### Passo 4: Criar o workflow

Crie o arquivo `.github/workflows/deploy.yml` no seu repositório:

```yaml
name: Deploy to Hostinger

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - name: Deploy to Hostinger
        uses: hostinger/deploy-on-vps@v2
        with:
          api-key: ${{ secrets.HOSTINGER_API_KEY }}
          virtual-machine: ${{ vars.HOSTINGER_VM_ID }}
          project-name: meu-projeto
          docker-compose-path: docker-compose.prod.yml
          environment-variables: |
            NODE_ENV=production
```

**Pronto!** Agora, toda vez que você der `git push` na branch `main`, o deploy acontece automaticamente.

### Opção B: Deploy via SSH (mais controle)

Se você quer entender o que acontece por baixo dos panos, ou se quiser usar com QUALQUER provedor de VPS (não só Hostinger):

#### Passo 1: Criar chave SSH
```bash
# No seu PC local
ssh-keygen -t ed25519 -C "deploy" -f ~/.ssh/deploy_key
# Não coloque senha (deixe em branco)

# Copiar chave pública para o VPS
ssh-copy-id -i ~/.ssh/deploy_key.pub root@SEU_IP_DO_VPS
```

#### Passo 2: Adicionar secrets no GitHub
| Secret | Valor |
|--------|-------|
| `VPS_HOST` | IP do seu VPS |
| `VPS_USER` | root (ou o usuário que criou) |
| `VPS_SSH_KEY` | Conteúdo do arquivo `~/.ssh/deploy_key` (chave privada) |

#### Passo 3: Criar o workflow

```yaml
name: Deploy via SSH

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - name: Deploy to VPS
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /root/meu-projeto || git clone https://github.com/SEU_USUARIO/SEU_REPO.git /root/meu-projeto
            cd /root/meu-projeto
            git pull origin main
            docker compose -f docker-compose.prod.yml up -d --build
            docker image prune -f
```

**O que esse script faz:**
1. Entra na pasta do projeto (ou clona se não existir)
2. Puxa as últimas alterações
3. Rebuilda e reinicia o container
4. Limpa imagens antigas

---

## PARTE 4 — HTTPS / SSL (obrigatório para produção real)

Seu site precisa de HTTPS. Sem isso, navegadores mostram "não seguro".

### Adicionando SSL com Let's Encrypt

No seu VPS, instale o Certbot:

```bash
# Instalar certbot
apt update && apt install -y certbot

# Parar container temporariamente (certbot precisa da porta 80)
docker compose -f docker-compose.prod.yml down

# Gerar certificado
certbot certonly --standalone -d seudominio.com -d www.seudominio.com

# Os certificados ficam em:
# /etc/letsencrypt/live/seudominio.com/fullchain.pem
# /etc/letsencrypt/live/seudominio.com/privkey.pem
```

Atualize o `docker-compose.prod.yml` para montar os certificados:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile.prod
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /etc/letsencrypt:/etc/letsencrypt:ro
    restart: unless-stopped
```

Atualize o `docker/nginx.conf`:

```nginx
server {
    listen 80;
    server_name seudominio.com www.seudominio.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name seudominio.com www.seudominio.com;

    ssl_certificate /etc/letsencrypt/live/seudominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/seudominio.com/privkey.pem;

    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml;

    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location / {
        try_files $uri $uri/ $uri.html /index.html;
    }
}
```

### Renovação automática do certificado

```bash
# Adicionar cron job no VPS
crontab -e

# Adicionar esta linha (renova todo dia 1 do mês às 3h da manhã):
0 3 1 * * certbot renew --pre-hook "docker compose -f /root/meu-projeto/docker-compose.prod.yml down" --post-hook "docker compose -f /root/meu-projeto/docker-compose.prod.yml up -d"
```

---

## PARTE 5 — CHECKLIST PARA CADA NOVO PROJETO

### Setup inicial (uma vez)

- [ ] Copiar o template base (astro-starter)
- [ ] Editar `src/types/config.ts` com dados do projeto
- [ ] Editar `package.json` (name, version)
- [ ] Criar repositório no GitHub
- [ ] `git init && git add . && git commit -m "init" && git push`

### Configurar deploy (uma vez)

- [ ] Ter VPS Hostinger com Docker
- [ ] Gerar API Key no hPanel
- [ ] Pegar VM ID
- [ ] Adicionar secrets no GitHub (API_KEY + VM_ID)
- [ ] Criar `.github/workflows/deploy.yml`
- [ ] Apontar domínio/subdomínio para IP do VPS (registro A no DNS)
- [ ] Configurar SSL com Let's Encrypt

### Dia a dia

```bash
# Desenvolver
docker compose up

# Edita seus arquivos...
# Browser atualiza automaticamente

# Quando pronto, deploy:
git add .
git commit -m "minha alteração"
git push

# Pronto! GitHub Action cuida do resto.
# Em ~1-2 min seu site está atualizado em produção.
```

---

## PARTE 6 — SOLUÇÃO DE PROBLEMAS

### "docker compose up" não funciona no Windows
→ Abra o Docker Desktop primeiro e espere ele iniciar.
→ Se deu erro de Virtual Machine Platform: rode como admin no PowerShell:
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
```
E reinicie o PC.

### Container sobe mas site não carrega
```bash
docker ps                    # Verifica se está rodando
docker logs <container_id>   # Verifica se tem erro
```

### Porta 80 já está em uso no VPS
```bash
# Descubra quem está usando
sudo lsof -i :80
# Ou
sudo ss -tlnp | grep :80

# Mate o processo se necessário
sudo kill <PID>
```

### Build demora muito
→ Verifique se `.dockerignore` existe e inclui `node_modules` e `.git`.
Sem ele, o Docker copia TUDO pro build context (incluindo .git que pode ter centenas de MB).

### Mudei package.json mas container não atualiza
```bash
docker compose up --build    # Força rebuild
```

### Limpeza geral (quando disco fica cheio)
```bash
docker system prune -a --volumes
```
Cuidado: remove TUDO que não está em uso.

---

## RESUMO RÁPIDO

| Ação | Comando |
|------|---------|
| Dev local | `docker compose up` |
| Prod local (testar) | `docker compose -f docker-compose.prod.yml up -d --build` |
| Deploy (automatizado) | `git push` (GitHub Action faz o resto) |
| Ver logs | `docker logs -f <container>` |
| Parar tudo | `docker compose down` |
| Limpar tudo | `docker system prune -a` |
| Acessar VPS | `ssh root@SEU_IP` |
