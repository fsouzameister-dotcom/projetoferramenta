# Planejamento do módulo de pesquisas (Fox)

Registro das decisões até 2026-12-29. Serve para retomar o projeto sem depender da conversa.

## Visão

Módulo de pesquisas dentro do ClientOn, ligado só para a Fox, no estilo da On The Go. Reaproveita login, WhatsApp oficial e telefonia. Tabelas e telas próprias, sem misturar com o atendimento comum.

Um questionário é montado uma vez no sistema. Cada canal só apresenta esse roteiro do seu jeito. As respostas caem na mesma base.

## Decisões

- O módulo fica dentro do ClientOn, não num sistema separado.
- Quem opera: a equipe da Fox e, se confirmado, os clientes da Fox, cada um vendo só os próprios estudos.
- Canais pedidos: link, QR Code, chat no site, WhatsApp e telefone. Campo offline ficou para fase posterior.
- WhatsApp tem duas formas, escolhidas em cada estudo: envio do link, ou conversa pergunta a pergunta.
- Chat no site: o entrevistado recebe um link exclusivo e responde pergunta a pergunta, sem custo de mensagem da Meta. As perguntas do chat são criadas no sistema.
- Vídeo, quando entrar: resposta em vídeo no questionário, entrevista individual ao vivo, grupo de discussão e questionário aplicado por vídeo. Tecnologia prevista: LiveKit, primeiro na nuvem.
- Medidas implícitas: ver `premissa-medidas-implicitas.md`. Entram depois do questionário web.
- Custos de uso são repassados à Fox: WhatsApp, PIX, vídeo, consulta de CPF e armazenamento.
- Links do formulário, do QR Code e do chat usam um subdomínio da Fox. O DNS pode ser providenciado.
- Número de WhatsApp, modelo de convite, canais do estudo, limite de ligações, operadores e textos do chat ficam configuráveis no sistema.
- A Vono pode não bastar para vários operadores. Se os canais forem insuficientes, trocar por um fornecedor de telefonia com mais capacidade. Cada ligação continua começando por um clique do operador.
- Envio de e-mail em massa não faz parte deste plano.

## Fases

| Fase | Entrega |
|---|---|
| 1 | Estudos, questionário, link, QR Code, chat no site, WhatsApp (link e conversa), telefone com operador, resultados e Excel. Detalhe em `escopo-fase-1.md`. |
| Depois | Campo offline, vídeo ao vivo, grupo de discussão, acesso mais amplo dos clientes da Fox, relatórios avançados, IA e medidas implícitas. |

A ordem do que vem depois da fase 1 ainda pode mudar conforme o primeiro estudo.

## Infraestrutura

- A VPS atual tem 1 núcleo e cerca de 4 GB, e roda o ClientOn inteiro. Antes do uso real com operadores, subir para 4 fatias na InterServer.
- Vídeo ao vivo não deve rodar nesse mesmo servidor.
- Gravações de áudio e vídeo devem ir para armazenamento à parte. O custo é da Fox.

## Comercial

- A proposta do fornecedor anterior somava cerca de R$ 32 mil e deixava de fora itens que a Fox pediu depois: PIX, antifraude, site com pesquisas, telefone e vídeo.
- A Fox falou em exclusividade de 10 anos. O alcance dessa exclusividade ainda não está claro.
- Sugestão ainda não fechada: R$ 150 por hora como piso da mão de obra, implantação mais mensalidade, multa se o contrato acabar cedo, e o código continuar sendo de quem desenvolve.
- A planilha de orçamento ainda não foi montada.

## Pontos em aberto

- Se as pesquisas ficam abertas para cadastro no site, com PIX, ou só para convidados.
- Alcance da exclusividade.
- Uso de CPF no primeiro estudo.
- Acesso do cliente da Fox já na fase 1 ou só depois.
- Se a Vono aguenta o volume ou se será preciso outro fornecedor.
- Prazo e valor da fase 1.
