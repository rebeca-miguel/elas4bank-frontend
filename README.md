# Elas4Bank – Front-end

Interface web do Elas4Bank, feita em **React 19 + TypeScript**, com **Vite**.
O back-end (Java + Spring Boot) fica no repositório [elas4bank-backend](https://github.com/rebeca-miguel/elas4bank-backend).

## Como rodar

Pré-requisitos: [Node.js](https://nodejs.org/) 20 ou mais novo e o back-end rodando em `http://localhost:8080`.

```bash
npm install        # só na primeira vez
npm run dev        # abre em http://localhost:5173
```

Em desenvolvimento, o Vite repassa as chamadas da API para o Spring na porta 8080 (proxy configurado em `vite.config.ts`), então não é preciso liberar CORS no back-end.

### Outros comandos

```bash
npm test           # testes automatizados (Vitest + Testing Library)
npm run build      # confere os tipos e gera o site em dist/
npm run preview    # abre localmente a versão gerada pelo build
```

## O que o site oferece

**Área da cliente:** entrar, saldo e extrato, Pix e TED, depósito, pagamento de contas, lançamentos futuros, cartão e extrato do cartão, serviços, dicas de segurança, celular seguro e configurações (acessibilidade e idioma: português, inglês e espanhol). A Eva, assistente virtual, fica disponível em todas as telas.

**Área da atendente:**
- **Operações por categoria:** painéis separados de operações aprovadas, suspeitas e golpes.
- **Aprovação pela atendente:** uma operação suspeita pode ser aprovada depois de confirmar a identidade e a autorização da cliente, presencialmente ou por telefone. O back-end registra no extrato que a operação foi aprovada pela atendente e por qual canal.
- **Lista negra:** quando uma cliente sinaliza uma operação como golpe, o destino (conta e CPF) entra numa lista de destinos denunciados. Novas operações para o mesmo destino aparecem com um alerta para a atendente.
- Cadastro de cliente com abertura de conta e lista das contas criadas.

## Organização

```
src/
├── api/          # tipos que espelham os DTOs do back-end, cliente HTTP e serviços por recurso
├── auth/         # login de demonstração (cliente e atendente)
├── components/   # componentes reutilizáveis: layout, alertas, campos, Eva flutuante, acessibilidade
├── hooks/        # estado compartilhado: conta ativa, operações, lista negra, status da API
├── i18n/         # traduções e seletor de idioma
├── pages/        # uma tela por rota
├── styles/       # estilos globais
├── test/         # configuração dos testes
├── utils/        # formatação, validações, golpes e segurança
└── config.ts     # valores que dependem do back-end
```

## Decisões de projeto

- **Contrato com o back-end:** `src/api/types.ts` espelha os DTOs do Java. As telas nunca chamam `fetch` direto: tudo passa por `src/api/http.ts`, que padroniza tempo limite, leitura da resposta e erros.
- **Validação em duas camadas:** o front valida para dar resposta rápida (CPF com dígitos verificadores, e-mail, maioridade, valores), mas a regra que vale é sempre a do back-end.
- **Antifraude:** quando a API bloqueia uma transferência, a tela mostra um alerta próprio com o motivo, e a operação vai para a categoria de suspeitas.
- **Rotas com `HashRouter`** (`/#/extrato`): atualizar a página funciona em qualquer tela, em qualquer servidor de arquivos estáticos.

## Segurança e LGPD

- O React escapa todo texto exibido (proteção contra XSS); o projeto não usa `dangerouslySetInnerHTML`.
- Nenhuma chave ou segredo no front: a chave da IA fica no back-end, em variável de ambiente.
- CPF exibido mascarado e dados mínimos guardados no navegador.

## Limitações conhecidas (versão de demonstração)

- **Login:** o back-end ainda não tem autenticação. As senhas ficam só no navegador, guardadas como resumo (hash SHA-256), nunca em texto puro. Em produção: Spring Security, senha com BCrypt no servidor e HTTPS.
- **Aprovação pela atendente:** sem autenticação no back-end, a API não tem como confirmar que quem aprovou é mesmo uma atendente. Em produção, essa ação exigiria login com perfil de atendente.
- **Operações e lista negra:** ficam guardadas no navegador. Numa versão real, seriam tabelas no banco de dados do back-end, compartilhadas por todas as atendentes.
