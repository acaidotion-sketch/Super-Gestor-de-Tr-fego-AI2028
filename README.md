# Super Gestor v2 - Backend

Backend Express otimizado para Vercel (serverless) com automação de campanhas Meta Ads e geração de conteúdo com IA.

## 🚀 Quick Start

### Desenvolvimento Local

```bash
# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais

# Rodar servidor
npm run dev
```

Servidor estará disponível em `http://localhost:3000`

### Deploy na Vercel

#### Opção 1: Via CLI

```bash
# Instalar Vercel CLI
npm install -g vercel

# Fazer login
vercel login

# Deploy
vercel
```

#### Opção 2: Via GitHub (Recomendado)

1. Envie o código para um repositório GitHub
2. Acesse [vercel.com](https://vercel.com)
3. Clique em "New Project"
4. Selecione seu repositório
5. Configure as variáveis de ambiente no painel
6. Clique em "Deploy"

## 📋 Variáveis de Ambiente

Configure estas variáveis no painel da Vercel:

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `ANTHROPIC_API_KEY` | Chave da API Anthropic Claude | `sk-ant-...` |
| `META_ACCESS_TOKEN` | Token de acesso Meta Ads | `EAAx...` |
| `META_AD_ACCOUNT_ID` | ID da conta de anúncios | `act_123456789` |
| `CORS_ORIGIN` | Origem permitida para CORS | `https://seu-frontend.com` |
| `NODE_ENV` | Ambiente | `production` |

## 🔌 Endpoints da API

### Health Check
```
GET /health
```

### Campanhas
```
POST   /api/launch-campaign          # Lançar nova campanha
POST   /api/create-ab-test           # Criar teste A/B
POST   /api/scale-campaign           # Escalar campanha vencedora
GET    /api/campaigns                # Listar campanhas
GET    /api/account-performance      # Análise de performance
POST   /api/optimize-campaigns       # Otimização automática
```

### Conteúdo com IA
```
POST   /api/generate-copy            # Gerar copy com IA
POST   /api/generate-creative-concept # Gerar conceito de criativo
POST   /api/build-audience           # Construir audiência
```

### Gerenciamento
```
POST   /api/campaigns/:id/budget     # Atualizar orçamento
POST   /api/campaigns/:id/pause      # Pausar campanha
POST   /api/campaigns/:id/activate   # Ativar campanha
POST   /api/creative/upload-url      # Upload de imagem
GET    /api/rank-ads/:campaign_id    # Ranking de anúncios
```

## 📁 Estrutura de Pastas

```
super-gestor-v2/
├── api/
│   └── index.js              # Servidor Express (entry point)
├── routes/
│   └── automationRoutes.js   # Definição de todas as rotas
├── services/
│   ├── campaignOrchestrator.js
│   ├── optimizationService.js
│   ├── aiCopyService.js
│   ├── creativeService.js
│   ├── metaCampaignService.js
│   ├── metaAdService.js
│   └── metaAdsetService.js
├── package.json
├── vercel.json               # Configuração Vercel
├── .env.example              # Template de variáveis
└── README.md                 # Este arquivo
```

## 🛠️ Troubleshooting

### Erro 404 ao acessar /api/*

1. Verifique se o `vercel.json` está na raiz do projeto
2. Confirme que `api/index.js` existe
3. Verifique as variáveis de ambiente no painel da Vercel

### Erro de módulos não encontrados

```bash
# Reinstale as dependências
rm -rf node_modules package-lock.json
npm install
```

### Timeout em requisições

Aumente o `maxLambdaSize` em `vercel.json`:

```json
"config": {
  "maxLambdaSize": "50mb"
}
```

## 📝 Notas Importantes

- O servidor está otimizado para **serverless** (Vercel)
- Não use variáveis globais para armazenar estado
- Todas as requisições devem ser **stateless**
- Use variáveis de ambiente para configurações sensíveis
- O arquivo `.env` **NÃO** deve ser commitado (já está em `.gitignore`)

## 🔐 Segurança

- Nunca commite o arquivo `.env`
- Use variáveis de ambiente para dados sensíveis
- Valide todas as entradas do usuário
- Implemente rate limiting em produção

## 📞 Suporte

Para dúvidas ou problemas, consulte:
- [Documentação Vercel](https://vercel.com/docs)
- [Documentação Express](https://expressjs.com)
- [API Docs](./API_DOCS.md)

---

**Versão**: 2.0.0  
**Última atualização**: 2026-03-08
