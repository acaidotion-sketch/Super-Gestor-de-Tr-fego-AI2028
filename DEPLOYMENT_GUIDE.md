# 🚀 Guia de Deploy na Vercel

## ✅ Pré-requisitos

- Conta na [Vercel](https://vercel.com)
- Git instalado
- Repositório GitHub, GitLab ou Bitbucket

## 📋 Checklist Antes do Deploy

- [ ] Arquivo `.env` configurado localmente (NÃO fazer commit)
- [ ] `package.json` com todas as dependências
- [ ] `vercel.json` na raiz do projeto
- [ ] `api/index.js` presente
- [ ] Todas as rotas em `routes/automationRoutes.js`
- [ ] Todos os serviços em `services/`

## 🔧 Passo 1: Preparar o Repositório

```bash
# Clonar ou entrar no diretório do projeto
cd super-gestor-v2

# Inicializar Git (se não estiver)
git init

# Adicionar todos os arquivos
git add .

# Fazer commit
git commit -m "Configuração para Vercel"

# Adicionar remote (substitua URL)
git remote add origin https://github.com/seu-usuario/super-gestor-v2.git

# Push para main
git branch -M main
git push -u origin main
```

## 🌐 Passo 2: Deploy via Vercel Dashboard

### Opção A: Conectar via GitHub (Recomendado)

1. Acesse [vercel.com/dashboard](https://vercel.com/dashboard)
2. Clique em **"Add New..."** → **"Project"**
3. Clique em **"Import Git Repository"**
4. Selecione seu repositório GitHub
5. Clique em **"Import"**

### Opção B: Deploy Manual

1. Instale Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Faça login:
   ```bash
   vercel login
   ```

3. Deploy:
   ```bash
   vercel
   ```

## ⚙️ Passo 3: Configurar Variáveis de Ambiente

No painel da Vercel:

1. Vá para **Settings** → **Environment Variables**
2. Adicione cada variável:

```
ANTHROPIC_API_KEY = sk-ant-...
META_ACCESS_TOKEN = EAAx...
META_AD_ACCOUNT_ID = act_123456789
CORS_ORIGIN = https://seu-frontend.com
NODE_ENV = production
```

3. Clique em **"Save"**

## 🔄 Passo 4: Redeploy

Após configurar as variáveis:

1. Vá para **Deployments**
2. Clique nos **3 pontos** do último deploy
3. Selecione **"Redeploy"**

## ✨ Passo 5: Testar

Acesse sua URL da Vercel:

```bash
# Health check
curl https://seu-projeto.vercel.app/health

# Listar campanhas
curl https://seu-projeto.vercel.app/api/campaigns
```

## 🐛 Troubleshooting

### Erro: "Cannot find module"

**Solução:**
```bash
# Reinstale dependências localmente
npm install

# Faça commit
git add package-lock.json
git commit -m "Update dependencies"
git push

# Redeploy na Vercel
```

### Erro: "404 Not Found"

**Verificar:**
1. Arquivo `vercel.json` existe?
2. Arquivo `api/index.js` existe?
3. Variáveis de ambiente estão configuradas?

**Solução:**
```bash
# Verificar estrutura
ls -la api/
ls -la vercel.json

# Se tudo estiver OK, redeploy
```

### Erro: "CORS error"

**Solução:**
Configure a variável `CORS_ORIGIN` no painel da Vercel com a URL do seu frontend:

```
CORS_ORIGIN = https://seu-frontend.com
```

Depois redeploy.

### Timeout em requisições

**Solução:**
Aumente o timeout em `vercel.json`:

```json
"config": {
  "maxLambdaSize": "50mb",
  "maxDuration": 60
}
```

Faça commit e push para redeploy.

## 📊 Monitorar Deploy

No painel da Vercel:

- **Deployments**: Ver histórico de deploys
- **Logs**: Ver logs em tempo real
- **Analytics**: Ver performance e requisições
- **Settings**: Configurar domínio customizado

## 🔐 Segurança

- ✅ Nunca commite `.env`
- ✅ Use variáveis de ambiente para dados sensíveis
- ✅ Ative "Automatic Git Sync" para deploy automático
- ✅ Configure proteção de branch em GitHub

## 🎯 Próximos Passos

1. **Domínio Customizado**: Vá para Settings → Domains
2. **SSL/TLS**: Automático (Vercel fornece)
3. **Analytics**: Monitore performance em Analytics
4. **Webhooks**: Configure em Settings → Git → Deploy Hooks

## 📞 Suporte

- [Docs Vercel](https://vercel.com/docs)
- [Status Vercel](https://www.vercel-status.com)
- [Community](https://github.com/vercel/vercel/discussions)

---

**Última atualização**: 2026-03-08
