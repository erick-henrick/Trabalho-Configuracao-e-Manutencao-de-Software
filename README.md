# 🍕 Pizzaria Angular - Sistema de Gerenciamento

> **Projeto acadêmico** de Configuração e Manutenção de Software - Faculdade Nova Roma
>
> Refatoração e melhoria de código legado para um sistema de gerenciamento de pizzaria

---

## 📋 Visão Geral

Este projeto demonstra a evolução de um código legado através de boas práticas de **manutenção de software** e **refatoração**. O sistema foi desenvolvido utilizando **Angular 17** com o template administrativo **Sakai**, implementando funcionalidades completas para gerenciar operações de uma pizzaria.

### ✨ Objetivo do Trabalho

- ✅ Análise e compreensão de código legado
- ✅ Refatoração e otimização de código existente
- ✅ Implementação de novas funcionalidades
- ✅ Aplicação de padrões de desenvolvimento moderno
- ✅ Boas práticas de versionamento e documentação

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Versão | Propósito |
|-----------|--------|----------|
| **Angular** | 17.0+ | Framework principal |
| **TypeScript** | 5.2+ | Linguagem tipada |
| **PrimeNG** | 17.2.0 | Componentes UI |
| **Firebase** | 11.0.2 | Backend e autenticação |
| **RxJS** | 7.8+ | Programação reativa |
| **PrimeFlex** | 3.3.1 | Sistema de grid |
| **FullCalendar** | 6.0.3 | Calendário interativo |
| **Chart.js** | 3.3.2 | Visualização de dados |

---

## 🎯 Funcionalidades Principais

O sistema inclui as seguintes funcionalidades de gerenciamento:

- 📊 **Dashboard**: Visualização de métricas e dados em tempo real
- 🍕 **Gestão de Cardápio**: CRUD completo de produtos e pizzas
- 👥 **Gerenciamento de Clientes**: Registro e histórico de pedidos
- 📦 **Controle de Pedidos**: Status, rastreamento e entrega
- 💰 **Relatórios Financeiros**: Análise de vendas e faturamento
- 📅 **Agendamento**: Integração com calendário para entregas
- 📈 **Estatísticas**: Gráficos e indicadores de desempenho
- 🔐 **Autenticação**: Login seguro com Firebase

---

## 🚀 Como Começar

### Pré-requisitos

- **Node.js** >= 18.x
- **npm** >= 9.x
- **Angular CLI** >= 17.x (opcional, mas recomendado)

```bash
# Instalar Angular CLI globalmente (opcional)
npm install -g @angular/cli@17
```

### Instalação

1. **Clone o repositório:**
```bash
git clone https://github.com/erick-henrick/Trabalho-Configuracao-e-Manutencao-de-Software.git
cd Trabalho-Configuracao-e-Manutencao-de-Software
```

2. **Instale as dependências:**
```bash
npm install --legacy-peer-deps
```

> **Nota:** O flag `--legacy-peer-deps` é necessário devido à compatibilidade de dependências do template Sakai.

### Desenvolvimento

**Inicie o servidor de desenvolvimento:**
```bash
npm start
```

A aplicação estará disponível em `http://localhost:4200/`

**Alternativamente, use o Angular CLI diretamente:**
```bash
ng serve
```

### Build para Produção

```bash
npm run build
```

Os arquivos compilados estarão em `dist/`

### Scripts Disponíveis

```bash
npm start       # Inicia o servidor de desenvolvimento
npm run build   # Compila para produção
npm run lint    # Executa linter (ESLint)
npm test        # Executa testes unitários
npm run e2e     # Executa testes end-to-end
```

---

## 📁 Estrutura do Projeto

```
Trabalho-Configuracao-e-Manutencao-de-Software/
├── src/
│   ├── app/                 # Módulos da aplicação
│   ├── assets/             # Imagens, ícones e outros recursos
│   ├── environments/       # Configurações por ambiente
│   └── styles/             # Estilos globais (CSS/SCSS)
├── package.json            # Dependências do projeto
├── angular.json            # Configuração do Angular
├── tsconfig.json          # Configuração do TypeScript
├── .eslintrc.json         # Regras do linter
├── CHANGELOG.md           # Histórico de versões
└── README.md              # Este arquivo
```

---

## 🏗️ Arquitetura

O projeto segue a arquitetura **modular do Angular**, com separação clara de responsabilidades:

- **Components**: Componentes reutilizáveis da UI
- **Services**: Lógica de negócio e chamadas à API
- **Models**: Interfaces e tipos TypeScript
- **Guards**: Proteção de rotas e autenticação
- **Interceptors**: Manipulação de requisições HTTP

---

## 🔧 Configuração do Firebase

O projeto utiliza Firebase para backend. Para configurar:

1. Crie um projeto em [Firebase Console](https://console.firebase.google.com/)
2. Configure suas credenciais no arquivo `src/environments/environment.ts`:

```typescript
export const environment = {
  production: false,
  firebase: {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_AUTH_DOMAIN",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_STORAGE_BUCKET",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
  }
};
```

---

## 📚 Principais Conceitos Implementados

### Refatoração de Código Legado
- Modernização de sintaxe JavaScript para TypeScript
- Separação de responsabilidades
- Remoção de duplicações de código
- Implementação de padrões de design (Singleton, Factory, etc.)

### Boas Práticas
- ✅ Tipagem forte com TypeScript
- ✅ Componentes funcional e otimizado
- ✅ Reatividade com RxJS
- ✅ Lazy loading de módulos
- ✅ Tratamento de erros robusto
- ✅ Documentação de código

---

## 📝 Licença

Este projeto é licenciado sob a **Licença MIT** - veja o arquivo [LICENSE.md](LICENSE.md) para detalhes.

---

## 👥 Membros da Equipe

- **Erick Enrick** - Desenvolvedor Principal

---

## 📞 Suporte e Contato

Para dúvidas ou sugestões sobre o projeto:

- 📧 Abra uma [issue](https://github.com/erick-henrick/Trabalho-Configuracao-e-Manutencao-de-Software/issues)
- 🔗 Visite meu [GitHub](https://github.com/erick-henrick)

---

## 📖 Recursos Adicionais

- [Documentação do Angular](https://angular.io/docs)
- [PrimeNG Components](https://primeng.org/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [RxJS Documentation](https://rxjs.dev/)

---

**Desenvolvido com ❤️ como trabalho acadêmico de Configuração e Manutenção de Software**
