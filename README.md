# Rafael Melinsky · Portfólio clássico

Portfólio pessoal com apresentação, projetos, contato e telas administrativas de demonstração.

## Como explorar

Comece pelos projetos em destaque e abra a listagem completa. Use a área administrativa apenas com dados fictícios.

## Desenvolvimento local

O projeto usa React, TypeScript e Vite. Use Node.js 22.13+ e npm. Na raiz do repositório, execute

```sh
npm ci --legacy-peer-deps
```

Inicie com `npm run dev` e abra o endereço indicado pelo terminal.

## Onde alterar

- [Estrutura da aplicação](src/App.tsx)
- [`src/components/Projects.tsx`](src/components/Projects.tsx)
- [Dependências e comandos](package.json)

O login de demonstração é validado no navegador. Conecte uma autenticação no servidor antes de armazenar informações privadas.

## Validação e publicação

Use `npm run lint` para verificar o código. Gere a versão de produção com `npm run build`. Publique o conteúdo de `dist/`. Configure o servidor para devolver `index.html` ao abrir uma rota do aplicativo diretamente.
