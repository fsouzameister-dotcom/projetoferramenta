# Escopo da fase 1 — módulo de pesquisas (Fox)

Versão de 2026-12-29. Documento de trabalho para fechar o que entra na primeira entrega. Ainda não é contrato.

Atualizações do mesmo dia:

- WhatsApp e telefone com operador passaram a fazer parte da fase 1.
- O WhatsApp tem as duas formas: envio do link e conversa pergunta a pergunta.
- Entrou o chat no site, por link exclusivo, para responder sem custo de mensagem da Meta. As perguntas do chat são criadas no próprio sistema.

## Objetivo

Colocar no ar a base do módulo de pesquisas: a Fox monta um estudo e aplica o mesmo questionário por link, QR Code, chat no site, WhatsApp e telefone. As respostas caem na mesma base, com acompanhamento e exportação.

## O que entra

### Estudos e acesso

- Cadastro de estudo, vinculado a um cliente da Fox.
- Perfis: equipe Fox (monta e opera) e, se a Fox confirmar, usuário do cliente (vê só os estudos dele).
- Login com os usuários que já existem no ClientOn. O módulo aparece só para quem tiver a pesquisa habilitada.

### Questionário

- Tipos de pergunta: escolha única, escolha múltipla, texto aberto, escala numérica, NPS e resposta em foto, áudio ou vídeo curto.
- Pergunta obrigatória, blocos e pulo simples ("se respondeu X, vá para a pergunta Y").
- Triagem: encerrar a pesquisa quando a resposta não se encaixa no perfil.
- Pré-visualização antes de publicar.
- O questionário é montado uma vez, no sistema. Cada canal só apresenta esse roteiro do seu jeito: formulário, conversa no WhatsApp ou chat no site.
- No chat, a equipe define no sistema o texto de cada pergunta, as opções e a mensagem de abertura e de encerramento. Não há um cadastro separado de perguntas fora do questionário.

### Coleta por link e QR Code

- Publicação por link e por QR Code.
- Página de resposta pensada para celular.
- Consentimento antes de começar, com texto configurável.
- Bloqueio de resposta duplicada no mesmo link, quando o estudo pedir identificação.
- Identificação do respondente por código. CPF só se a Fox confirmar que o primeiro estudo precisa disso.

### Coleta por chat no site

- Cada entrevistado recebe um link exclusivo. O link abre um chat só daquela pessoa, sem login.
- O chat faz uma pergunta por vez, no celular ou no computador, e grava a resposta no mesmo estudo.
- Serve para quem recebeu o convite e pode responder no navegador, sem gastar mensagem da Meta a cada pergunta.
- O link exclusivo identifica o respondente e impede que outra pessoa use o mesmo convite.
- Se a conversa for interrompida, o link retoma de onde parou.

### Coleta por WhatsApp

As duas formas entram na fase 1. A Fox escolhe, em cada estudo, qual usar.

- **Link:** o WhatsApp envia o convite com o link do formulário ou do chat no site. A conversa da pesquisa acontece fora do WhatsApp, e o custo da Meta fica só no convite.
- **Conversa:** a pesquisa acontece dentro do WhatsApp, pergunta a pergunta. Perguntas de escolha usam botões ou lista, dentro do limite do WhatsApp.
- Respostas gravadas no mesmo estudo, nos dois casos.
- Status do envio: enviado, entregue, lido, respondido, falhou.
- Reaproveita o WhatsApp oficial e as campanhas que já existem no ClientOn. O custo das mensagens é repassado à Fox.

### Coleta por telefone

- O operador lê o roteiro na tela e marca as respostas durante a ligação.
- Usa o discador, as campanhas de voz e a gravação que já existem. Cada ligação continua começando por um clique do operador.
- Resultado da ligação registrado junto com a entrevista: completa, recusa, não atendeu, caixa postal, número inválido.
- A gravação fica ligada ao estudo, com o aviso de gravação feito pelo operador.

### Acompanhamento e resultado

- Lista de respostas com status: em andamento, completa, encerrada na triagem, inválida.
- Filtro por canal: link, QR Code, chat no site, WhatsApp ou telefone.
- Contagem e percentual por pergunta.
- Exportação em Excel.
- Marcação de resposta inválida pela equipe Fox.

### Privacidade

- Registro do consentimento em todos os canais.
- Estrutura para anonimizar ou excluir os dados de um respondente, a pedido da Fox.

## O que fica de fora desta fase

- Aplicativo de campo offline.
- Entrevista ao vivo, grupo de discussão e sala espelho.
- Teste de associação implícita, olhar pela câmera e movimento do rosto.
- Site público com pesquisas abertas, cadastro livre de respondentes e pagamento por PIX.
- Consulta externa de CPF.
- Relatório com cruzamentos avançados, SPSS e IA.
- Área do respondente com histórico de participação.
- Importação dos sistemas que a Fox usa hoje, até analisarmos esses sistemas.

## Premissas

- O módulo fica dentro do ClientOn, em tabelas e telas próprias. WhatsApp e telefonia são reaproveitados, sem misturar a pesquisa com o atendimento comum.
- A fase 1 pode ser montada e testada na VPS atual. Antes de respondentes e operadores em volume, a VPS deve subir para 4 fatias.
- Foto, áudio e vídeo de resposta, gravação de ligação e mensagens de WhatsApp geram custo de uso. Esse custo é repassado à Fox.
- PIX, vídeo ao vivo, consulta de CPF e armazenamento também são cobrados pelo uso e repassados à Fox. Não entram no preço do desenvolvimento.
- No telefone, cada ligação começa por um clique do operador. Não há discador automático.
- A Vono pode não bastar para vários operadores entrevistando ao mesmo tempo. Se os canais dela forem insuficientes, a fase 1 prevê trocar por um fornecedor de telefonia com mais capacidade. O limite de ligações simultâneas fica configurável no sistema, conforme o contrato do fornecedor.
- Os links do formulário, do QR Code e do chat usam um subdomínio da Fox. O DNS desse subdomínio pode ser providenciado.

## Configuração no sistema

Número de WhatsApp, modelo de convite, canais de cada estudo, limite de ligações, operadores e textos do chat são configurados no próprio sistema. Não dependem de uma entrega prévia da Fox para o desenvolvimento começar.

Para o primeiro teste real, ainda ajuda ter um questionário de exemplo e alguém da Fox para aprovar as telas. Isso não trava o início.

## Critério de pronto

A fase 1 está pronta quando a equipe Fox consegue, sozinha:

1. Criar um estudo e montar o questionário com os tipos de pergunta acima.
2. Publicar o link e o QR Code.
3. Um respondente no celular abre o link, aceita o consentimento e responde até o fim.
4. Enviar um convite por WhatsApp com o link e receber a resposta no mesmo estudo.
5. Aplicar a mesma pesquisa em conversa dentro do WhatsApp e receber a resposta no mesmo estudo.
6. Abrir o link exclusivo do chat no site, responder pergunta a pergunta e retomar se a conversa for interrompida.
7. Um operador aplica o questionário durante uma ligação, e a entrevista fica ligada à gravação.
8. A equipe filtra as respostas por canal, marca uma como inválida e exporta o Excel.

## Pontos em aberto

- Uso de CPF no primeiro estudo.
- Acesso do cliente da Fox já na fase 1 ou só depois.
- Prazo e valor, que dependem do orçamento ainda não fechado. Com WhatsApp, chat no site e telefone, a fase 1 fica maior do que a versão só com link.
- Se a Vono aguenta o volume de entrevistas ou se será preciso contratar outro fornecedor de telefonia.
