<p align="center">
  <img src="logo.png" alt="Logo do R.U.P.U. – Restaurante Universitário Para Universitários" width="560">
</p>

# R.U.P.U. – Restaurante Universitário Para Universitários

Protótipo navegável de um aplicativo que reúne as informações do Restaurante Universitário (RU) da UESC. O projeto foi desenvolvido como trabalho da disciplina de **Interação Humano-Máquina (IHM)** e tem dois objetivos: resolver um problema real do campus e demonstrar, em uma interface concreta, os conceitos estudados em sala.

[Abrir o protótipo no GitHub Pages](https://pedrosmagal.github.io/rupu-prototipo/)

> **Status:** protótipo acadêmico sem backend. Cardápio, horários, contas, votos e movimentações usam dados de demonstração. As alterações nos dados de demonstração são descartadas ao recarregar a página.

## Sumário

1. [Problema e público](#1-problema-e-público)
2. [Funcionalidades](#2-funcionalidades)
3. [Decisões de design](#3-decisões-de-design)
4. [Aplicação dos conceitos de IHM](#4-aplicação-dos-conceitos-de-ihm)
5. [Decisões por tela](#5-decisões-por-tela)
6. [Decisões de conteúdo e regras de negócio](#6-decisões-de-conteúdo-e-regras-de-negócio)
7. [Decisões técnicas](#7-decisões-técnicas)
8. [Como executar e testar](#8-como-executar-e-testar)
9. [Limitações conhecidas](#9-limitações-conhecidas)
10. [Próximos passos](#10-próximos-passos)
11. [Fontes e créditos](#11-fontes-e-créditos)

## 1. Problema e público

O projeto parte da dificuldade de consultar o cardápio, saber se o RU está aberto e descobrir se ainda há fichas antes de se deslocar pelo campus.

**Público principal:** estudantes de graduação e pós-graduação que usam o RU com frequência, geralmente com pressa entre aulas e com o celular na mão.

Dessa realidade vieram três prioridades de projeto:

- **Responder rápido às perguntas mais comuns** sobre a refeição, o funcionamento do RU e as fichas disponíveis.
- **Funcionar bem no celular**, em pé, com uma mão e com pouca atenção.
- **Reduzir o atrito de entrar no RU**, representando a entrada com saldo e QR code.

## 2. Funcionalidades

| Área | O que o protótipo oferece |
|---|---|
| **Início** | Saudação pelo primeiro nome, cenário demonstrativo do almoço, fichas disponíveis, atalho para o QR e avaliação opcional |
| **Cardápio** | Refeições de hoje, filtros por dieta, pratos agrupados e contagem de itens |
| **Carteira** | Saldo, QR de entrada com uso único, recarga simulada por Pix ou Cartão, opção de desfazer, extrato e detalhes das movimentações |
| **Notícias** | Enquete com escolha e confirmação do voto, resultado parcial, alteração do voto e lista de comunicados |
| **Avisos** | Comunicados de funcionamento, detalhe do fechamento, preferências de notificações, tema e ajuda |
| **Acesso** | Login e cadastro por matrícula e senha, validação dos campos e recuperação simulada de senha |
| **Conta** | Dados do perfil, informações de privacidade, exclusão da conta de teste e saída da sessão |
| **Ajuda do RU** | Botão **?** no cabeçalho, seleção de tema, tópicos sobre QR, recarga e conta, e princípios de IHM da tela atual |

## 3. Decisões de design

### 3.1 Cores

As cores principais vêm do **manual de identidade visual da Pró-Reitoria de Extensão (PROEX) da UESC**, que se baseia no Brasão da universidade.

| Cor | Hex | Papel no app |
|---|---|---|
| Azul | `#2259A6` | Links, opções selecionadas e navegação ativa |
| Azul-marinho | `#142C51` | Identificação institucional e cartões de destaque de horário e saldo |
| Laranja | `#FEA621` | Ações principais, como entrar ou adicionar saldo |
| Vermelho | `#C2000B` | Erros de formulário, QR indisponível e avisos de fechamento |
| Verde | `#166534` | Confirmações e estados positivos, acompanhado de texto |

Fundo `#F2F5FA`, cartões `#FFFFFF`, bordas `#C5D0E0`, texto principal `#0D1320` e texto secundário `#48556B` compõem a base neutra.

### 3.2 Logo e cabeçalho

O logo do R.U.P.U. mostra um prato com garfo e faca sob um capelo de formatura, com uma curva laranja ao redor. O arquivo [`logo.png`](logo.png) contém a marca completa.

O cabeçalho de todas as telas usa o emblema à esquerda, **Restaurante Universitário** e **UESC** em duas linhas e o botão **?** à direita. Dentro da Ajuda, uma seta no mesmo lugar retorna à tela anterior.

### 3.3 Tema

Escolha **Claro**, **Escuro** ou **Sistema** em **Avisos** ou na **Ajuda do RU**, pelo botão **?** disponível antes do login. A opção **Sistema** segue a preferência de cores do dispositivo (`prefers-color-scheme`). A escolha é lembrada quando o armazenamento local do navegador está disponível.

No escuro, o app usa fundo `#0B1220` e azul claro `#7FB0F2` para links e seleções. O laranja permanece como cor das ações principais.

### 3.4 Tipografia

A fonte **Inter** está incorporada ao HTML, com a fonte do sistema como alternativa. Os títulos de página usam 24 px, o texto de apoio costuma usar 14 px e a navegação usa 12 px. Valores do saldo e outras métricas usam números tabulares.

### 3.5 Layout e navegação

- **Seis destinos** em uma barra inferior em qualquer tamanho de janela.
- **Aba ativa** marcada pela cor e pelo fundo do ícone, com `aria-current="page"`.
- **Cartões** agrupam dados relacionados. A ação **Adicionar Saldo** fica na base do cartão de saldo azul-marinho.
- **Recarga em etapas** com cabeçalho persistente, preenchimento, revisão e recibo. Durante a recarga, a navegação inferior fica oculta.

### 3.6 Ergonomia

- Alvos frequentes de pelo menos 44 px, foco de teclado visível e áreas seguras do dispositivo.
- Ações principais de largura total nos formulários e revisão do valor antes do pagamento simulado.
- Estados de erro e sucesso acompanhados por texto.

## 4. Aplicação dos conceitos de IHM

### 4.1 As 8 Regras de Ouro de Shneiderman

| # | Regra | Como aparece no app |
|---|---|---|
| 1 | Buscar consistência | Cabeçalho e navegação recorrentes, com rótulos estáveis para ações |
| 2 | Atalhos para usuários frequentes | **Mostrar meu QR code** no Início e preenchimento dos dados de teste no Login |
| 3 | Feedback informativo | Recibo de recarga, mensagem de leitura do QR e confirmação da avaliação |
| 4 | Diálogos com fechamento | Seleção, revisão e conclusão da recarga |
| 5 | Prevenção de erros e tratamento simples | Validação de matrícula e senha e revisão da recarga antes de confirmar |
| 6 | Reversão fácil de ações | **Desfazer** no recibo e **Alterar voto** na enquete |
| 7 | Locus de controle interno | Avaliação opcional e preferências de notificação configuráveis |
| 8 | Reduzir carga de memória de curto prazo | O filtro ativo continua visível e a revisão da recarga repete método, valor e saldo final |

### 4.2 As 10 Heurísticas de Nielsen

| # | Heurística | Onde está |
|---|---|---|
| 1 | Visibilidade do estado do sistema | Status do almoço, fichas restantes, condição do QR e confirmação de voto |
| 2 | Correspondência com o mundo real | Linguagem como “fichas”, “catraca” e “almoço” e saudação pelo primeiro nome |
| 3 | Controle e liberdade do usuário | Voltar, cancelar, desfazer e mostrar ou ocultar a senha |
| 4 | Consistência e padrões | Ícones acompanhados de rótulos, cabeçalho comum e hierarquia recorrente |
| 5 | Prevenção de erros | Revisão de recarga, validação de campos e confirmação do voto |
| 6 | Reconhecer em vez de lembrar | Dados de teste visíveis, formas de pagamento com ícones e filtros com seleção explícita |
| 7 | Flexibilidade e eficiência de uso | Atalho do QR, filtros por dieta e envio de formulário pelo teclado |
| 8 | Design estético e minimalista | Saldo e preço em destaque, com ação contextual no próprio cartão |
| 9 | Ajudar a reconhecer, diagnosticar e corrigir erros | Mensagens específicas para matrícula inválida, não encontrada, já cadastrada e senha curta |
| 10 | Ajuda e documentação | Botão **?** com tópicos de suporte e notas de IHM para a tela atual |

### 4.3 Outros conceitos de IHM usados

- **Gestalt:** proximidade entre informações relacionadas, semelhança entre ações e contraste entre fundo e cartões.
- **Lei de Fitts:** alvos de toque grandes e navegação móvel ao alcance do polegar.
- **Lei de Hick:** seis destinos, três refeições, três filtros e três valores de recarga.
- **Acessibilidade:** foco visível, controles rotulados, mensagens anunciadas por regiões de status e respeito à preferência de movimento reduzido.

## 5. Decisões por tela

### 5.1 Login, cadastro e recuperação de senha

- **Login por matrícula**, porque é o identificador que o aluno já conhece. O formulário trata campos obrigatórios e a combinação de matrícula ou senha incorreta.
- **Cadastro com matrícula e senha.** A base simulada reconhece matrículas de teste disponíveis e mostra o primeiro nome. O formulário diferencia matrícula fora do formato de nove dígitos, não encontrada ou já cadastrada e senha com menos de seis caracteres.
- **Recuperação simulada.** A tela mostra um endereço de exemplo mascarado. É possível abrir o link no próprio protótipo, simular sua expiração, informar e confirmar a nova senha e testar o novo acesso.

### 5.2 Início

- O cenário de demonstração mostra **Almoço**, **Aberto**, o horário **11h às 14h** e **132 de 400** fichas, com barra de progresso.
- **Mostrar meu QR code** abre a Carteira.
- A avaliação de **1 a 5** é opcional. A nota dá acesso a motivos de seleção rápida e a um comentário livre.

### 5.3 Cardápio

- O protótipo mostra **as refeições de hoje**, com abas para café da manhã, almoço e jantar.
- Os filtros **Todos**, **Vegetariano** e **Tradicional** mantêm a refeição selecionada e atualizam a contagem.
- Os alimentos são agrupados por categoria. Pratos vegetarianos recebem um selo.

### 5.4 Carteira

- O cartão de saldo mostra o valor disponível, o preço da refeição (**R$ 1,00**) e o botão **Adicionar Saldo**.
- Na recarga, selecione **R$ 10, R$ 20 ou R$ 50** e **Pix** ou **Cartão**. A etapa de revisão informa a forma de pagamento e o saldo final. O recibo oferece **Desfazer**.
- A catraca simulada debita **R$ 1,00** e bloqueia uma segunda leitura. **Reiniciar QR de demonstração** libera outra leitura e mantém o débito anterior.
- **Simular saldo insuficiente** abre um cenário separado com **R$ 0,50** e QR indisponível. **Voltar ao cenário inicial da carteira** retoma o saldo e o histórico do cenário principal.
- **Ver extrato** lista as movimentações. Cada item abre o detalhe com tipo e valor.

### 5.5 Notícias e Avisos

- **Notícias** permite escolher uma opção, confirmar o voto, ver o resultado parcial e alterar a escolha depois. **Ver todos** abre a lista de comunicados.
- **Avisos** reúne mudanças de funcionamento, o detalhe do fechamento de 20/11 e a Ajuda do RU.
- **Notificações** permite ajustar os avisos de fichas, abertura e fechamento durante a sessão.

### 5.6 Conta, privacidade e dados

- **Dados do perfil.** A aba **Conta** mostra o primeiro nome, a matrícula e o e-mail mascarado da demonstração.
- **Privacidade e dados.** O protótipo explica quais dados usa, para quê e por quanto tempo. Cadastro, carteira, QR, votos, avaliações e preferências de notificação ficam na memória da página, separados por conta. O tema é uma preferência do navegador e fica separado dos dados da conta.
- **Sair da conta** encerra o acesso e conserva os dados da conta enquanto a página estiver aberta. Ao entrar novamente na mesma conta, é possível retomar a demonstração.
- **Excluir conta e dados** pede confirmação. A ação remove o cadastro de teste, o saldo, as movimentações e o QR da Carteira, o voto, a avaliação e as preferências de notificação daquela conta, e volta ao Login. Recarregar a página reconstitui os dados fixos da demonstração.

A tela demonstra como apresentar informações de tratamento e dar acesso e controle sobre dados em uma interface. Em um serviço real, os pedidos dos titulares precisam chegar ao controlador, que deve avaliar as bases legais, a retenção e as exceções à eliminação. [Direitos dos titulares (ANPD)](https://www.gov.br/anpd/pt-br/assuntos/titular-de-dados-1/direito-dos-titulares)

## 6. Decisões de conteúdo e regras de negócio

| Decisão | Valor no protótipo |
|---|---|
| Preço da refeição | R$ 1,00 |
| Cenário de funcionamento | Almoço aberto, das 11h às 14h |
| Fichas | 132 de 400 no cenário inicial |
| Fechamento | Comunicado de exemplo para 20/11, com reabertura na segunda-feira, 23/11, às 7h |
| QR de entrada | Um uso no cenário do almoço, com débito de R$ 1,00 |
| Saldos iniciais | R$ 18,50 no cenário principal e R$ 0,50 no cenário de saldo insuficiente |
| Matrícula e senha | Matrícula de nove dígitos e senha com pelo menos seis caracteres no cadastro |

## 7. Decisões técnicas

- **Um único [`index.html`](index.html)**, com HTML, CSS, JavaScript, fonte e emblema incorporados. Pode ser aberto localmente, inclusive offline.
- **JavaScript puro** para navegação e dados de demonstração em memória. A preferência de tema usa `localStorage` quando disponível.
- **Variáveis CSS** para cores e temas claro e escuro. O layout usa uma coluna de até 390 px, centralizada em janelas mais largas.
- **QR ilustrativo** gerado por um padrão determinístico para a simulação de entrada.
- **GitHub Pages** serve o `index.html` da branch `main`.

## 8. Como executar e testar

Abra o [protótipo no GitHub Pages](https://pedrosmagal.github.io/rupu-prototipo/) ou baixe o repositório e abra `index.html` no navegador.

No Login, clique em **Preencher dados de teste** e em **Entrar**. As credenciais de demonstração são matrícula `202410129` e senha `123456`. Para criar conta, use `202410130`, `202320045` ou `202510077`.

1. **Acesso.** Envie o Login vazio e teste uma senha incorreta. Em **Crie uma conta**, teste matrícula curta, inexistente e já cadastrada, além de uma senha com menos de seis caracteres.
2. **Recuperação.** Use **Esqueci a senha**, informe `202410129` e envie o link. Teste **Simular link expirado** ou **Abrir link simulado** e redefina a senha.
3. **Início e Cardápio.** Envie uma avaliação e alterne refeição e dieta. Confira o filtro ativo e a contagem.
4. **Carteira.** Adicione R$ 20 por Pix ou Cartão, confira o resumo e use **Desfazer** no recibo. Simule duas leituras na catraca e confira o débito no extrato. Abra também o cenário de saldo insuficiente.
5. **Notícias e Avisos.** Confirme um voto, altere a escolha, abra o comunicado de fechamento e mude uma preferência de notificação.
6. **Tema e acessibilidade.** Abra **?** no Login e alterne entre **Claro**, **Escuro** e **Sistema**. Depois de entrar, teste o mesmo controle em **Avisos**. Recarregue a página para conferir se a escolha de tema foi mantida. Abra um tópico da Ajuda e teste a navegação por teclado.
7. **Conta e privacidade.** Abra **Conta** e confira o perfil e a seção **Privacidade e dados**. Faça uma movimentação de teste e use **Sair da conta**. Entre com outra matrícula de teste e confira que o saldo e o QR correspondem à segunda conta. Volte à primeira conta e confira que a movimentação continua lá. Depois, em **Excluir conta e dados**, teste **Cancelar** e, em uma conta de demonstração, confirme a exclusão. Confira o retorno ao Login e tente entrar com a matrícula excluída antes de recarregar.

Para conferir o layout, abra o protótipo em janelas de 320, 390 e 1024 px. Depois de entrar, o Início mantém uma coluna e a navegação inferior nas três larguras. Também é possível abrir o arquivo offline.

## 9. Limitações conhecidas

- Os dados da UESC, o horário do almoço e o estoque são demonstrativos. O protótipo funciona com quatro matrículas de exemplo.
- Login, redefinição, Pix, Cartão e catraca são simulações no navegador. E-mails e notificações ficam representados na interface.
- O QR é ilustrativo e a leitura é acionada pelo botão de simulação.
- Os dados das contas ficam em memória, inclusive a exclusão. Ao recarregar a página, o protótipo repõe o cenário inicial da demonstração.

## 10. Próximos passos

- Backend com autenticação segura, recuperação de senha e integração com a base de alunos da UESC.
- Integração com o sistema do RU para fichas, fila e cardápio em tempo real.
- Pagamento por Pix e Cartão com gateway real e comprovante.
- QR code dinâmico e de curta duração, validado na catraca.
- Notificações push e testes de usabilidade, contraste e leitores de tela.

## 11. Fontes e créditos

- Cores: *Identidade Visual da Pró-Reitoria de Extensão da UESC (PROEX)*.
- Princípios: Ben Shneiderman, *Oito Regras de Ouro do Design de Interfaces* e Jakob Nielsen, *10 Heurísticas de Usabilidade*.
- Diretrizes de acessibilidade: WCAG 2.x (W3C).
- Fonte: **Inter**, distribuída sob a SIL Open Font License. A licença está incluída no [`index.html`](index.html).
- Logo do R.U.P.U.: criado para este projeto ([`logo.png`](logo.png)).
- Projeto acadêmico da disciplina de Interação Humano-Máquina. Nome, marca e dados da UESC pertencem à instituição. Este é um protótipo acadêmico independente.
