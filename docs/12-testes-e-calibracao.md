# 12 — Testes e calibração

## Banco de screenshots (dataset)

Base de todo o projeto: permite testar a percepção **sem o jogo aberto**.

- Pelo menos **20 imagens por tela**, em mapas, horários e situações diferentes.
- Incluir casos difíceis: efeitos de habilidade, muitos jogadores, popups sobrepostos, telas de transição.
- Cada imagem tem um rótulo: tela correta e valores esperados nas ROIs.

## Calibração de um novo perfil

1. Fixar a resolução no emulador.
2. Capturar todas as telas principais.
3. Marcar as ROIs em um editor de imagem e anotar as coordenadas.
4. Recortar os templates.
5. Testar combinações de pré-processamento para cada ROI.
6. Ajustar os limites de confiança.
7. Rodar a validação completa no dataset.

## Níveis de teste

| Nível | O que valida | Precisa do jogo? |
|-------|--------------|------------------|
| OCR por ROI | Valores lidos x esperados | Não |
| Identificação de tela | Estado correto por imagem | Não |
| Máquina de estados | Sequências de telas simuladas | Não |
| Modo simulação | Decisões no jogo real, sem toques | Sim |
| Ação supervisionada | Cada rotina com você assistindo | Sim |
| Resistência | Sessões de 1 h, 4 h e 8 h | Sim |

## Critérios de aceite

- Identificação de telas: **99%** no dataset.
- OCR: metas de [05](05-ocr.md).
- Nenhum toque indevido em 1 hora de sessão supervisionada.
- Zero itens vendidos fora da regra.
- Recuperação bem-sucedida ao fechar o app, cortar a internet e abrir janelas aleatórias manualmente.

## Após atualização do jogo

1. Pausar o bot.
2. Capturar novamente as telas alteradas.
3. Rodar a validação no dataset.
4. Atualizar templates e ROIs.
5. Voltar primeiro em modo simulação.
