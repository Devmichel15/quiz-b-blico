# Quiz Bíblico 📖

Um quiz interativo sobre a Bíblia desenvolvido com React, TypeScript, Vite e TailwindCSS.

## 🚀 Como Instalar

```bash
npm install
```

## ▶️ Como Rodar o Projeto

### Modo Desenvolvimento

```bash
npm run dev
```

### Build de Produção

```bash
npm run build
```

### Preview da Build

```bash
npm run preview
```

## 📁 Estrutura de Pastas

```
quiz-biblico/
├── src/
│   ├── components/       # Componentes reutilizáveis
│   │   ├── CategoryCard.tsx
│   │   ├── QuestionCard.tsx
│   │   └── ProgressBar.tsx
│   ├── pages/           # Páginas da aplicação
│   │   ├── Home.tsx
│   │   ├── Quiz.tsx
│   │   └── Result.tsx
│   ├── data/            # Base de dados
│   │   └── questions.ts
│   ├── hooks/           # Hooks customizados
│   │   └── useQuiz.ts
│   ├── types/           # Tipos TypeScript
│   │   └── index.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
└── postcss.config.js
```

## ➕ Como Adicionar Mais Perguntas

Edite o arquivo `src/data/questions.ts` e adicione novas perguntas seguindo o formato:

```typescript
{
  id: 501,
  category: "antigo", // "antigo" | "novo" | "reis" | "lugares"
  question: "Sua pergunta aqui?",
  options: ["Opção A", "Opção B", "Opção C", "Opção D"],
  correct: 0 // Índice da resposta correta (0-3)
}
```

## 🎮 Categorias Disponíveis

- **Antigo Testamento**: Perguntas sobre Gênesis, Êxodo e outros livros do AT
- **Novo Testamento**: Perguntas sobre os Evangelhos, Atos e Epístolas
- **Reis**: Perguntas sobre os reis de Israel e Judá
- **Lugares & Geografia**: Perguntas sobre locais e geografia bíblica

## 🛠️ Tecnologias Utilizadas

- React 18
- TypeScript 5
- Vite 5
- TailwindCSS 3
- React Router DOM 6

## 📝 Licença

MIT
"# quiz-b-blico"  
