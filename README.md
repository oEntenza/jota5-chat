<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/logo-fundo-escuro.png">
    <img src="imagens/logo.png" alt="JOTA5 Chat" width="340">
  </picture>
</p>

<p align="center">
  <b>Plataforma omnichannel de atendimento para empresas</b><br>
  WhatsApp, Instagram, Messenger e o chat do site numa caixa de entrada só,<br>
  com chatbot, campanhas, relatórios e CRM.
</p>

<p align="center">
  <a href="https://jota5.com.br/jota5chat/"><b>Conheça o JOTA5 Chat em jota5.com.br/jota5chat</b></a>
</p>

<p align="center">
  <img alt="Em produção" src="https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-16a34a">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React%2019-20232A?logo=react&logoColor=61DAFB">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js%2022-339933?logo=nodedotjs&logoColor=white">
  <img alt="Fastify" src="https://img.shields.io/badge/Fastify%205-000000?logo=fastify&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
</p>

> [!NOTE]
> **Este repositório é uma vitrine.** Aqui estão as telas, a arquitetura e as tecnologias do projeto.
> O código-fonte é privado e não faz parte deste repositório.

![Tela de atendimento do JOTA5 Chat: lista de conversas, a conversa aberta e os dados do contato](imagens/atendimento.webp)

<sub>Todas as telas foram capturadas num ambiente de testes, com uma empresa fictícia (a Ótica Visão Clara). Nomes, telefones, valores e conversas são inventados.</sub>

## Sumário

- [O que é](#o-que-é)
- [Principais recursos](#principais-recursos)
- [Inteligência artificial](#inteligência-artificial)
- [Telas](#telas)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Em números](#em-números)
- [Sobre](#sobre)

## O que é

O **JOTA5 Chat** é um sistema de atendimento ao cliente na nuvem (SaaS), desenvolvido pela JOTA5 e em
produção desde outubro de 2026. Ele junta as conversas de todos os canais da empresa numa tela só, onde a
equipe inteira atende ao mesmo tempo, cada pessoa com o seu login e as suas permissões.

Foi pensado para pequenas e médias empresas que atendem muito pelo WhatsApp: lojas, clínicas, escolas,
corretoras e prestadores de serviço. Em vez de um celular passando de mão em mão, cada atendente usa o
próprio computador ou celular, a fila é dividida por setor e o gestor acompanha tudo em tempo real.

## Principais recursos

### Caixa de entrada omnichannel

- **WhatsApp por QR code** e pela **API oficial** (WhatsApp Cloud API, com templates aprovados na Meta).
- **Instagram Direct** e **Facebook Messenger**, pela API oficial da Meta.
- **Chat do site**: um botão de conversa que a empresa coloca no próprio site.
- Filas por setor, transferência, notas internas, respostas rápidas, mensagens agendadas, reações,
  resposta citando, áudio, fotos, documentos e editor de imagem.
- Várias conversas abertas lado a lado na mesma tela.
- Grupos do WhatsApp atendidos pela plataforma, com controle de quem vê cada grupo.
- Distribuição automática entre os atendentes, horários de atendimento e mensagem fora do horário.
- Protocolo em cada atendimento e pesquisa de satisfação no final.

### Chatbot

Editor visual de fluxos, em que os blocos são arrastados e ligados: mensagem, menu, pergunta, condição
(horário, etiqueta ou palavra-chave), etiquetas, transferência, formulário do WhatsApp (Flows), catálogo de
produtos, pedido de localização, requisição HTTP, webhook e script. Na API oficial, menus e botões viram
mensagens interativas do WhatsApp; nos outros canais, viram opções numeradas.

### Campanhas

Disparos para listas de contatos filtradas por etiqueta, com intervalo entre os envios e templates da API
oficial. Cada campanha mostra quantas mensagens foram enviadas, entregues, lidas e respondidas, e quais falharam.

### Relatórios

Visão geral com atendimentos, tempo da primeira resposta, espera na fila (TME), tempo com atendente (TMA) e
satisfação; desempenho por pessoa, canal e setor; horários de pico; painel da fila em tempo real; e o
histórico completo, com exportação da conversa em PDF.

### FiveCRM

CRM ligado ao atendimento, contratado à parte: funis em quadro (kanban), negócios ligados às conversas,
tarefas com lembrete e calendário, catálogo de produtos, orçamento em PDF com a marca da empresa, metas,
painel de vendas e automações (por exemplo, avisar o responsável quando um negócio fica parado na etapa).

### Equipe e gestão

- Chat interno da equipe, com conversas diretas e grupos.
- Papéis e permissões detalhados, setores e trilha de auditoria.
- Contatos com etiquetas, campos personalizados e importação por planilha.
- Várias empresas do mesmo grupo numa conta só.

### No celular

O sistema é um app web instalável (PWA). Funciona no computador, no tablet e no celular, com notificações e
modo escuro.

### Integrações

API REST com tokens de acesso limitado, webhooks de saída assinados, gatilhos de entrada e a documentação
da API dentro do próprio sistema.

### Segurança

- Verificação em duas etapas com app autenticador.
- **Um aparelho por usuário:** entrar em outro aparelho encerra a sessão anterior.
- Senhas guardadas com Argon2id; sessão curta mantida só em memória, renovada por cookie `HttpOnly`.
- Credenciais dos canais criptografadas no banco e nunca devolvidas pela API.
- Webhooks da Meta conferidos pela assinatura; arquivos privados, entregues por link assinado.
- Os dados de cada empresa ficam isolados: a empresa de cada pedido vem sempre da sessão de quem está logado.

## Inteligência artificial

> [!IMPORTANT]
> Os recursos de IA estão **em fase de testes** e ainda não estão disponíveis para contratação.
> O Assistente está liberado para teste em dezembro de 2026.

A IA entra em pontos específicos do atendimento, sempre como ajuda para a equipe. Cada empresa liga ou
desliga cada função, e o que a IA sugere passa pela pessoa antes de chegar ao cliente (o Atendente IA do
chatbot é a exceção, e segue as regras que a empresa define no fluxo).

- **Atendente IA no chatbot:** responde os clientes com base nas informações que a empresa cadastra
  (bases de conhecimento), com um limite de respostas por atendimento. Quando o cliente pede uma pessoa ou a
  dúvida foge do que ele sabe, passa o atendimento para o setor certo, com uma nota explicando o motivo.
- **Resumo e sentimento:** cada atendimento finalizado ganha um resumo curto e uma marca de positivo ou
  negativo. O histórico filtra só os negativos, e os relatórios mostram a parcela de cada um.
- **Etiquetas e urgência:** a IA aplica as etiquetas que a empresa liberou e marca como urgente quem precisa
  de atenção logo, dizendo por quê. A equipe pode tirar a marca com um clique.
- **Sugestão de resposta e revisão de texto:** quem atende pede uma sugestão, ou a revisão do próprio
  rascunho, e escolhe se usa.
- **Escrever com IA:** textos de campanhas e de templates a partir do objetivo da mensagem.
- **Análise mensal:** um relatório do mês com os principais motivos de contato, reclamações, dúvidas
  frequentes e sugestões para a equipe.
- **Assistente:** um botão no canto da tela que tira dúvidas sobre o sistema e consulta a configuração da
  empresa, só dentro do que o papel de cada pessoa permite. Também prepara etiquetas, respostas rápidas,
  setores, horários e rascunhos de chatbot, mas nada muda até a pessoa conferir e clicar em **Aplicar**.

**Como foi construída:** todas as chamadas de IA passam por um único módulo no servidor, que registra o
consumo de cada empresa e respeita a franquia do mês. As ações do Assistente usam as mesmas rotas e
permissões das telas e ficam registradas na auditoria. A análise mensal é processada em lote.

<table>
  <tr>
    <td width="50%"><img src="imagens/ia-chat-do-site.webp" alt="Site de exemplo com o chat aberto e o Atendente IA respondendo à noite"><br><b>Atendente IA.</b> Responde no chat do site fora do horário e passa para Vendas quando a cliente pede.</td>
    <td width="50%"><img src="imagens/ia-sugestao.webp" alt="Sugestão de resposta da IA na caixa de mensagem, com a marca de urgente no painel"><br><b>Sugestão e urgência.</b> A IA marca o caso como urgente, explica por quê e sugere uma resposta.</td>
  </tr>
  <tr>
    <td><img src="imagens/ia-resumo.webp" alt="Resumo da IA marcado como positivo no histórico de um atendimento"><br><b>Resumo.</b> O que aconteceu no atendimento e o sentimento do cliente.</td>
    <td><img src="imagens/ia-analise-mensal.webp" alt="Análise mensal feita pela IA nos relatórios"><br><b>Análise mensal.</b> Motivos de contato, reclamações, dúvidas e sugestões do mês.</td>
  </tr>
</table>

<p align="center">
  <img src="imagens/ia-assistente.webp" alt="Assistente preparando duas etiquetas, com os botões Aplicar e Descartar" width="380"><br>
  <sub><b>Assistente</b> (arte do anúncio de lançamento): ele prepara, a pessoa confere e aplica.</sub>
</p>

## Telas

<table>
  <tr>
    <td width="50%"><img src="imagens/canais.webp" alt="Janela de novo canal com os tipos disponíveis"><br><b>Canais.</b> WhatsApp por QR code ou API oficial, Instagram, Messenger e chat do site.</td>
    <td width="50%"><img src="imagens/chatbot.webp" alt="Editor visual de chatbot com blocos ligados"><br><b>Chatbot.</b> Editor visual de fluxos com condições, menus e transferências.</td>
  </tr>
  <tr>
    <td><img src="imagens/campanha.webp" alt="Campanha concluída com números de envio"><br><b>Campanhas.</b> Enviadas, entregues, lidas, respostas e falhas de cada disparo.</td>
    <td><img src="imagens/relatorios.webp" alt="Relatório de visão geral com indicadores e gráficos"><br><b>Relatórios.</b> Indicadores do período, por canal, por setor e horários de pico.</td>
  </tr>
  <tr>
    <td><img src="imagens/tempo-real.webp" alt="Painel em tempo real da fila e da equipe"><br><b>Tempo real.</b> Quem está na fila, há quanto tempo, e a carga de cada pessoa e setor.</td>
    <td><img src="imagens/chat-interno.webp" alt="Chat interno da equipe aberto ao lado do atendimento"><br><b>Chat interno.</b> A equipe conversa sem sair do atendimento.</td>
  </tr>
  <tr>
    <td><img src="imagens/fivecrm-funil.webp" alt="Quadro kanban do FiveCRM com negócios por etapa"><br><b>FiveCRM.</b> Negócios por etapa do funil, com tarefas e conversas no cartão.</td>
    <td><img src="imagens/fivecrm-painel.webp" alt="Painel de vendas do FiveCRM com metas"><br><b>Painel de vendas.</b> Ganhos, conversão, ticket médio e metas da equipe.</td>
  </tr>
  <tr>
    <td><img src="imagens/modo-escuro.webp" alt="Tela de atendimento no modo escuro"><br><b>Modo escuro.</b> Disponível em todas as telas.</td>
    <td align="center"><img src="imagens/chat-do-site.webp" alt="Chat do site aberto no celular" width="78%"><br><b>Chat do site.</b> O visitante se identifica e conversa com a empresa.</td>
  </tr>
</table>

**No celular:** lista de atendimentos, conversa, FiveCRM e modo escuro.

![Quatro telas do JOTA5 Chat no celular](imagens/celular.webp)

## Arquitetura

![Arquitetura do JOTA5 Chat: canais de mensagem, app web e painel, Caddy, back-end em Node.js com API, conectores, tempo real, workers e mídia, PostgreSQL e arquivos](imagens/arquitetura.png)

- **Monorepo em TypeScript** (npm workspaces) com a API, o app web, o painel da plataforma e um pacote de
  contratos compartilhado. Os mesmos schemas Zod validam a entrada e a saída de cada rota da API e dão os
  tipos ao front-end.
- **Multiempresa (SaaS):** toda tabela de negócio leva o identificador da empresa, e esse identificador vem
  sempre da sessão, nunca do corpo do pedido. Limites e módulos de cada empresa (usuários, canais, campanhas,
  chatbot, CRM...) são conferidos na API e refletidos no menu do app.
- **Uma peça de infraestrutura:** além dos dados, o PostgreSQL guarda as filas e os agendamentos (pg-boss):
  envio de mensagens, campanhas, chatbot, lembretes, limpeza de arquivos e tarefas de rotina.
- **Tempo real** com Socket.IO, em salas por empresa, setor e atendimento: mensagens novas, fila, presença
  da equipe e avisos chegam na hora para quem deve ver.
- **Canais como conectores:** cada tipo de canal tem o seu conector. Os da Meta recebem webhooks com
  assinatura conferida e enviam pela Graph API; o WhatsApp por QR code mantém a conexão do WhatsApp Web
  (Baileys), com fila de novas tentativas para não perder mensagem recebida.
- **Mídias:** o tipo de cada arquivo é conferido pelo conteúdo, imagens e vídeos são comprimidos (sharp e
  ffmpeg) e tudo é entregue por link assinado.
- **Painel da plataforma** separado do app em tudo: outro site, outro processo, contas próprias e
  verificação em duas etapas obrigatória.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Front-end | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query, React Router, Radix UI, React Flow (editor do chatbot), dnd-kit (quadro do CRM), Socket.IO, pdf.js |
| Back-end | Node.js 22, TypeScript, Fastify 5, Zod, Drizzle ORM, pg-boss, Socket.IO, Pino |
| Banco de dados | PostgreSQL |
| Canais | WhatsApp Cloud API, Messenger Platform e Instagram (Graph API da Meta), Baileys (WhatsApp por QR code) |
| Mídia e documentos | sharp, ffmpeg, pdfkit, file-type |
| Segurança | Argon2, jose (JWT), otplib (TOTP), Helmet, limite de requisições |
| Notificações | Web Push com service worker, e-mail com Nodemailer |
| Scripts do chatbot | QuickJS (WebAssembly), isolado do servidor |
| Inteligência artificial | Modelos de linguagem por API, com chamada de ferramentas (Assistente), bases de conhecimento e processamento em lote (análise mensal) |
| Testes | Vitest, testes de ponta a ponta com um servidor falso da Graph API e teste de carga com várias empresas ao mesmo tempo |
| Infraestrutura | Linux, Caddy (HTTPS automático), systemd, publicação com volta automática e backup diário criptografado |

## Em números

- **Mais de 130 mil linhas** de TypeScript.
- **84 tabelas** no PostgreSQL, criadas por 63 migrações versionadas.
- **Cerca de 600 verificações** automáticas de ponta a ponta, rodando num banco isolado.
- **Em produção** desde outubro de 2026, atendendo empresas de verdade.

## Sobre

O JOTA5 Chat é um produto da **JOTA5**. O projeto também foi tema de Trabalho de Graduação no curso de
Análise e Desenvolvimento de Sistemas da Fatec Baixada Santista Rubens Lara, em 2026, feito em coautoria
com **Kailane de Moura Rodrigues**.

Quer ver o sistema funcionando? Acesse **[jota5.com.br/jota5chat](https://jota5.com.br/jota5chat/)**.

---

<sub>© 2026 JOTA5. Todos os direitos reservados. Este repositório não contém código-fonte e não concede
licença de uso das imagens nem da marca.</sub>
