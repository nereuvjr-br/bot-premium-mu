# 06 — Detecção visual

O OCR lê textos; a detecção visual reconhece **botões, ícones, barras e telas**. Ela é mais rápida e deve ser a primeira opção.

## Regiões de interesse (ROIs)

Cada ROI tem nome, posição, tamanho e tipo de leitura. As coordenadas abaixo são **ilustrativas** para 1280×720 e precisam ser calibradas no jogo real.

| Nome | x | y | largura | altura | Leitura |
|------|---|---|---------|--------|---------|
| `barra_hp` | 20 | 15 | 220 | 18 | Cor |
| `barra_mp` | 20 | 38 | 220 | 18 | Cor |
| `saldo_mu_coins` | 900 | 12 | 140 | 28 | Número |
| `nome_mapa` | 1100 | 10 | 160 | 24 | Texto |
| `botao_auto` | 1000 | 520 | 80 | 80 | Template |
| `titulo_janela` | 480 | 60 | 320 | 40 | Texto |
| `popup_central` | 340 | 180 | 600 | 360 | Texto e template |
| `ocupacao_inventario` | 820 | 640 | 120 | 28 | Fração |

## Template matching

Procura uma imagem de referência dentro de uma ROI e devolve a posição e a pontuação.

Boas práticas:

- Recortar templates **na resolução do perfil**, de capturas sem perdas.
- Pegar apenas a parte **estável** do elemento (sem brilho animado, contadores ou bolinhas de notificação).
- Buscar sempre dentro de uma ROI, nunca na tela inteira.
- Limite inicial de pontuação: **0,85**; ajustar por template.
- Usar máscara quando o fundo do ícone for transparente.
- Manter variações quando houver estados diferentes (ex.: `auto_ligado` e `auto_desligado`).

## Detecção por cor

Ideal para barras de HP/MP e indicadores:

1. Recortar a ROI da barra e converter para HSV.
2. Selecionar os pixels da cor da barra (vermelho para HP, azul para MP).
3. Percentual = largura preenchida ÷ largura total.

Isso é mais rápido e confiável que ler o número, e serve como conferência cruzada do OCR.

Outros usos: detectar **bolinha vermelha de notificação** (há recompensa para coletar), botão cinza (desabilitado) e raridade de itens pela cor da borda.

## Âncoras de tela

Cada tela é reconhecida por uma ou mais âncoras:

| Tela | Âncora principal | Confirmação |
|------|------------------|-------------|
| Login | Botão "Entrar/Iniciar" | Logo do jogo |
| Seleção de personagem | Botão de entrar no mundo | Lista de personagens |
| Mapa (jogo) | Botão de auto-combate | Barras de HP/MP |
| Inventário | Título da janela | Grade de itens |
| Morte | Botão "Reviver" | Tela escurecida |
| Carregando | Barra de progresso | — |
| Popup genérico | Botão "X" ou "OK" | Fundo escurecido |

## Itens do inventário

Para decidir o que vender:

1. Percorrer os espaços da grade (posições calculadas a partir do primeiro).
2. Classificar cada um: vazio, ou ocupado com cor de raridade.
3. Em itens duvidosos, tocar para abrir os detalhes e ler nome e atributos por OCR.
4. **Na dúvida, não vender.**
