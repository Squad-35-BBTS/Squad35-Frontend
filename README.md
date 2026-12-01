# SGA-LB — Lei do Bem | Frontend

Interface web do **SGA-LB (Sistema de Gestão e Acompanhamento da Lei do Bem)**, desenvolvida pelo **Squad 35** como projeto acadêmico no contexto da residência **BBTS**.

O sistema reúne informações de projetos de Pesquisa, Desenvolvimento e Inovação (PD&I), evidenciação técnica, dedicação de pessoas, dispêndios, governança e preparação de dossiês de apoio ao FORMP&D. O frontend consome a API do projeto e adapta as telas conforme o perfil do usuário.

> **Importante:** as informações e exportações auxiliam a organização de registros. A aplicação não envia formulários ao MCTI e não comprova, por si só, elegibilidade fiscal.

**Backend:** [Squad35-Backend](https://github.com/Squad-35-BBTS/Squad35-Backend).

## Tecnologias

- **React 19** com **TypeScript 6**.
- **Vite 8**, com plugin oficial do React.
- **Tailwind CSS 4** e folhas de estilo CSS do projeto.
- **ESLint 10** e configuração para React/TypeScript.
- **Fetch API** para comunicação com o backend REST, com autenticação **JWT**.
- Ferramentas de acessibilidade e integração visual com o **VLibras**.
- Configuração de publicação como SPA na **Vercel**.

## Arquitetura

```text
Navegador (React / Vite)
         |
         | HTTPS + Bearer JWT
         v
API REST (Express / Node.js)
         |
         | Prisma ORM
         v
PostgreSQL
```

Em ambiente de desenvolvimento, o proxy Vite recebe as chamadas a `/api` e as redireciona ao backend, removendo o prefixo. Em produção, o frontend pode usar a URL HTTPS da API diretamente.

O frontend **não se conecta ao banco de dados** nem deve receber segredos de autenticação ou acesso à infraestrutura. A autorização efetiva é responsabilidade do backend.

## Funcionalidades implementadas

| Área | Recursos |
| --- | --- |
| Acesso e conta | Login, logout, consulta/atualização de perfil, alteração e recuperação de senha |
| Dashboard | Indicadores, visão de portfólio e progresso das etapas dos projetos |
| Iniciativas | Cadastro, edição, visualização, busca e filtros por situação, classificação e ano-base |
| Marcos e evidências | Registro e validação conforme permissões, anexação e download de arquivos |
| Dedicação e despesas | Timesheets, aprovação de horas pelo gestor, registro e visualização de dispêndios |
| Governança | Pareceres técnicos, alertas, pendências, auditoria e gestão de fechamento/reabertura do dossiê |
| Encerramento | Ação de finalização de projetos condicionada às cinco etapas exigidas pelo backend |
| FORMP&D | Complementação técnica por projeto, preenchimento anual, consulta de pendências e relatórios em CSV e HTML/impressão |
| Consulta cadastral | Consulta de CNPJ com validação do número e dados obtidos via API |
| Acessibilidade e aparência | Tema claro/escuro, aumento de texto, alto contraste, links sublinhados, redução de movimento, navegação por teclado, VLibras e layout adaptável |

### Organização por perfis

| Perfil | Principais possibilidades |
| --- | --- |
| **Gestor** | Validação e aprovação, pareceres, auditoria e controle de dossiês |
| **Analista P&D** | Cadastro de projetos, marcos, evidências, dedicação, dispêndios e preparação dos dados permitidos |
| **Auditor** | Consulta de projetos e evidências, sem edição e sem exibição de valores financeiros |
| **Consultoria especializada** | Consulta de projetos e edição restrita a enquadramento e complementação técnica |

As telas são filtradas conforme o retorno de `/auth/permissoes`. A API também valida cada operação e filtra respostas restritas. Um botão oculto no navegador **não é, isoladamente, um controle de segurança**.

## Requisitos

- Node.js **22.12+** na linha 22.x. O `.node-version` indica `22`.
- npm e Git.
- Backend acessível para operação com dados reais; consulte o [README do backend](https://github.com/Squad-35-BBTS/Squad35-Backend/blob/main/README.md).

## Instalação

```bash
git clone https://github.com/Squad-35-BBTS/Squad35-Frontend.git
cd Squad35-Frontend
npm ci
```

### Executar com backend local

Crie `.env` na raiz:

```env
VITE_API_URL=/api
VITE_DEMO_MODE=false
BACKEND_URL=http://localhost:3300
```

1. Configure e inicie o backend na porta padrão `3300`.
2. Na pasta do frontend, execute `npm run dev`.
3. Abra `http://localhost:5173`.

O proxy de `vite.config.ts` encaminha `/api/...` para `BACKEND_URL/...`, eliminando `/api` antes de repassar a chamada. O backend expõe suas rotas **sem** prefixo `/api`.

### Usar backend remoto

Para acessar diretamente a API publicada:

```env
VITE_API_URL=https://SEU_BACKEND.onrender.com
VITE_DEMO_MODE=false
```

Não acrescente `/api` a uma URL de backend que disponibiliza as rotas na raiz. Reinicie o Vite após editar `.env`. A origem do frontend precisa estar liberada em `CORS_ORIGINS` no backend.

### Modo de demonstração

```env
VITE_DEMO_MODE=true
```

O modo demo funciona **somente durante o desenvolvimento** (`import.meta.env.DEV`). Apresenta uma conta e um conjunto restrito de dados fictícios, permite explorar partes da interface e bloqueia gravações. **Não é um backend simulado completo**: consultas sem dados de demonstração previstos em `src/lib/demo.ts` exigem o backend real. Para testar integração, desative a opção e autentique-se em uma conta autorizada.

## Scripts disponíveis

| Comando | Resultado |
| --- | --- |
| `npm run dev` | Inicializa servidor Vite na porta 5173 |
| `npm run build` | Executa checagem TypeScript e gera `dist/` |
| `npm run lint` | Executa ESLint |
| `npm run preview` | Pré-visualiza o build produzido |

Antes de enviar alterações:

```bash
npm run lint
npm run build
```

**O `package.json` atual não declara script `npm test`.** Não há uma suíte automatizada de frontend configurada como comando npm no checkout analisado. O `preview` não usa o proxy de desenvolvimento; para validar o build, configure a URL efetiva da API antes do build.

## Estrutura do projeto

```text
public/
  bbts-logo.png
  favicon.png
  icons.svg
  telas/                     # Protótipos e materiais de referência
  vlibras-position.js
src/
  assets/                    # Recursos visuais
  components/                # Acessos, formulários, FORMP&D, perfil e acessibilidade
  lib/                       # Cliente HTTP, demo, cálculos e utilitários
  App.tsx                    # Fluxos, páginas e operações da aplicação
  main.tsx                   # Entrada React, tema e acessibilidade
  types.ts                   # Tipos principais de domínio
  *.css                      # Estilos e temas
index.html
vite.config.ts                 # Proxy de desenvolvimento
vercel.json                   # Fallback da SPA
package.json
```

O conteúdo de `public/telas/` consiste em telas e recursos de referência; o aplicativo principal é renderizado a partir de `src/main.tsx` e `src/App.tsx`.

## Fluxo de uso resumido

1. O usuário acessa a tela de autenticação e entra com uma conta existente.
2. O frontend consulta a API e carrega as permissões do perfil.
3. O usuário visualiza o portfólio, busca uma iniciativa e confere indicadores e etapas.
4. Perfis autorizados cadastram projetos, registram marcos, anexos, horas e dispêndios.
5. O gestor valida os registros e acompanha pendências, alertas e pareceres.
6. Os responsáveis complementam a preparação técnica e anual do FORMP&D.
7. Os relatórios internos podem ser consultados/exportados; o encerramento exige que as regras do backend sejam cumpridas.

## Acessibilidade

A interface inclui recursos implementados em `src/components/AccessibilityTools.tsx` e arquivos de estilo:

- Ajuste do tamanho do texto (100%, 112,5% e 125%).
- Alto contraste, links sublinhados e redução de movimento.
- Tema claro/escuro.
- Link para pular diretamente ao conteúdo principal.
- Interações por teclado e gerenciamento de foco em formulários/diálogos.
- Inclusão do script público do VLibras para tradução em Libras.

Estes recursos **não significam certificação automática de conformidade WCAG**; o projeto ainda deve ser testado em diferentes navegadores, dispositivos, tecnologias assistivas e fluxos reais.

## Testes manuais sugeridos

Realize verificações com dados fictícios e usuários de cada perfil:

| Cenário | O que conferir |
| --- | --- |
| Conta | Login, logout, atualização de perfil e recuperação (com e-mail configurado) |
| Projeto | Criar, editar, filtrar e reabrir; validar regras de ano-base e estados |
| Evidências | Rejeição de arquivos vazios ou maiores que 5 MiB, download e validação |
| Horas | Aprovação e necessidade de reaprovação após edição |
| Financeiro | Soma precisa (R$ 0,10 + R$ 0,20 = R$ 0,30) e separação de custos |
| Permissões | Auditor/consultoria não podem obter dados financeiros ou editar recursos proibidos |
| Dossiê | Pendências, parecer da revisão, fechamento/reabertura e finalização das etapas |
| FORMP&D | Complementos, avisos de mudanças não salvas, revisão, CSV e impressão |
| Acessibilidade | Teclado, foco, Escape, temas, contraste, redimensionamento e celular |

Para validar segurança, também faça chamadas diretas à API e confira respostas **403** em operações não autorizadas.

## Publicação na Vercel

| Campo | Valor sugerido |
| --- | --- |
| Framework | Vite |
| Instalação | `npm ci` |
| Build | `npm run build` |
| Diretório de saída | `dist` |
| Node | 22.x |

Configure no projeto da Vercel:

```env
VITE_API_URL=https://SEU_BACKEND.onrender.com
VITE_DEMO_MODE=false
```

O arquivo `vercel.json` configura o fallback da SPA para `index.html`. Após publicar, autorize a origem do site nas variáveis `CORS_ORIGINS` e `FRONTEND_URL` do backend. Mudanças em variáveis `VITE_*` exigem **novo build** e publicação.

## Segurança e limites

- As variáveis `VITE_*` são incorporadas ao bundle do frontend: **não armazene segredos nelas**.
- Nunca versione `.env`, `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, senhas, chaves de e-mail ou tokens.
- A sessão é guardada em `sessionStorage` (chave `sgalb.session.v1`); o token é enviado como Bearer nas chamadas autenticadas. Uma resposta `401` encerra a sessão local.
- A aplicação usa timeout de aproximadamente **30 segundos** nas requisições HTTP.
- O modo demo não persiste alterações e não substitui o backend.
- Indicadores e relatórios não substituem a validação técnica/fiscal, nem representam envio oficial ao MCTI.
- Disponibilidade de produção depende da infraestrutura e serviços externos configurados.

---

**Projeto acadêmico — Squad 35 | Residência BBTS**  
[Frontend](https://github.com/Squad-35-BBTS/Squad35-Frontend) · [Backend](https://github.com/Squad-35-BBTS/Squad35-Backend)
