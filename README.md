# Portfólio de Desenvolvedor (juan-portfolio-completo)

## Descrição

Este é um site de portfólio moderno e responsivo, construído com React, TypeScript e Tailwind CSS. O projeto segue uma filosofia de design "Modern Tech Minimalism", com foco em uma apresentação limpa e profissional de projetos e habilidades. A estrutura é baseada em componentes reutilizáveis e utiliza Vite como ferramenta de build para um desenvolvimento rápido e eficiente.

## Tecnologias Utilizadas

- **Framework**: React 19
- **Linguagem**: TypeScript
- **Estilização**: Tailwind CSS 4
- **Componentes UI**: shadcn/ui
- **Ícones**: Lucide React
- **Build Tool**: Vite

## Estrutura do Projeto

```
juan-portfolio-completo/
├── client/               # Código-fonte do frontend React
│   ├── public/
│   │   └── images/       # Imagens e assets estáticos
│   └── src/
│       ├── components/   # Componentes React reutilizáveis (Header, Hero, Projects, etc.)
│       ├── pages/        # Páginas da aplicação (Home)
│       ├── App.tsx       # Configuração de rotas
│       ├── index.css     # Estilos globais
│       └── main.tsx      # Ponto de entrada da aplicação React
├── package.json          # Dependências e scripts do projeto
├── tsconfig.json         # Configurações do TypeScript
└── vite.config.ts        # Configurações do Vite
```

## Configuração e Uso

1.  **Instalar Dependências**:
    Navegue até a pasta `juan-portfolio-completo` e execute:
    ```bash
    npm install
    # ou
    pnpm install
    ```

2.  **Executar em Modo de Desenvolvimento**:
    ```bash
    npm run dev
    # ou
    pnpm dev
    ```
    O site estará disponível em `http://localhost:5173`.

3.  **Build para Produção**:
    ```bash
    npm run build
    # ou
    pnpm build
    ```
    Os arquivos otimizados para produção serão gerados na pasta `dist`.

## Personalização

- **Dados de Contato**: Edite o arquivo `client/src/components/Contact.tsx` para atualizar seu e-mail e links para redes sociais.
- **Projetos**: Adicione novos projetos editando o array `projects` no arquivo `client/src/components/Projects.tsx`.
- **Métricas de Impacto**: Atualize os números no arquivo `client/src/components/Impact.tsx`.

## Deploy

### Opção 1: Manus (Recomendado)
Use a plataforma Manus para fazer deploy automático com domínio personalizado.

### Opção 2: Vercel
```bash
npm install -g vercel
vercel
```

### Opção 3: Netlify
```bash
npm install -g netlify-cli
netlify deploy --prod --dir=dist
```

### Opção 4: GitHub Pages
Configure no seu repositório GitHub e faça deploy automático.

## Próximos Passos

1. ✅ Extrair e instalar dependências
2. ✅ Atualizar dados de contato (email, LinkedIn, GitHub)
3. ✅ Testar localmente (`npm run dev`)
4. ✅ Fazer build (`npm run build`)
5. ✅ Deploy em sua plataforma preferida

## Dicas

- Mantenha as imagens em `client/public/images/`
- Use `npm run dev` para desenvolvimento
- Use `npm run build` antes de fazer deploy
- Todos os componentes usam Tailwind CSS para estilização
- Customize as cores editando `client/src/index.css`

## Problemas Comuns

**Erro: "Module not found"**
```bash
rm -rf node_modules package-lock.json
npm install
```

**Porta 5173 já em uso**
```bash
npm run dev -- --port 3000
```

**Build falha**
```bash
npm run check  # Verifica erros de TypeScript
npm run build  # Tenta fazer build novamente
```
