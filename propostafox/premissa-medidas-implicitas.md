# Premissa: medidas implícitas no módulo de pesquisas (Fox)

Registrado em 2026-12-03. Complementa o escopo do módulo de pesquisas da parceria com a Fox. Ainda não é desenvolvimento: entra numa fase própria, depois que o questionário web existir.

## O que entra

Três técnicas no questionário aberto pelo navegador. O valor está em juntar as três com as respostas declaradas, e em comparar versões entre si. Nenhum sinal isolado vale como prova.

| Técnica | O que se entrega | Limite | Esforço |
|---|---|---|---|
| Teste de associação implícita | Tempo de resposta e erros ao classificar palavras ou imagens. Compara, por exemplo, se a marca se associa mais rápido a "confiável" ou a "moderna". | Mede a associação na tarefa, não uma opinião definitiva. Funciona no computador e no celular. | Menor. É a técnica mais sólida das três e entra primeiro. |
| Eye tracking pela câmera | Atenção em regiões grandes: qual opção foi olhada primeiro, por quanto tempo e em que ordem. | No notebook, o erro típico fica em torno de 2 a 3,5 cm na tela. Serve para estímulos grandes lado a lado. Não serve para texto pequeno, celular ou mapa de calor fino. Parte das pessoas não passa na calibração (luz, óculos, movimento). | Médio. |
| Facial coding | Movimentos do rosto ao longo do tempo: sorriso, testa franzida, boca aberta, piscar. Serve para comparar versões. | Descreve o movimento do rosto. Não mede o que a pessoa sente. Luz, óculos e rosto de lado pioram o resultado. | Médio. |

Base técnica prevista, tudo no navegador da pessoa, sem equipamento de laboratório:

- associação implícita: tarefa web com cronometragem e registro de erros;
- olhar: estimativa por câmera (linha do WebGazer / pontos do rosto), com calibração curta;
- rosto: coeficientes de movimento facial (linha do MediaPipe), sem rótulo de emoção.

## Exemplo de estudo

Duas versões de embalagem.

1. A pessoa aceita o uso da câmera, com texto claro do que é medido e do que é descartado.
2. Faz uma calibração curta. Se falhar, o estudo segue só com o questionário e o teste de associação.
3. Vê a embalagem A e depois a B, ou as duas juntas. A câmera estima a região olhada e os movimentos do rosto.
4. Faz o teste de associação (marca × "confiável" / "moderna").
5. Responde o questionário tradicional.
6. O relatório mostra padrões do grupo: tempo em cada embalagem, ordem do olhar, movimentos de rosto mais frequentes e diferença de tempo no teste de associação. Cada pessoa entra como um ponto do conjunto, não como um diagnóstico.

## Privacidade

Imagem do rosto é dado sensível.

- Processar o vídeo no próprio navegador.
- Guardar só os números: região, duração, movimento e tempo de resposta.
- Apagar o quadro de vídeo na hora. Sem reconhecimento de identidade.
- Consentimento separado, antes da câmera ligar, com opção de recusar e ainda responder o questionário.

## Onde entra no cronograma

Depois do questionário por link, WhatsApp e telefone.

1. Teste de associação implícita.
2. Olhar e rosto, só em estudos no computador, com regiões grandes na tela.

## O que não prometer ao cliente do estudo

Complemento da pesquisa declarada, com amostra e comparação entre versões. Não é equipamento de laboratório e não lê emoção.
