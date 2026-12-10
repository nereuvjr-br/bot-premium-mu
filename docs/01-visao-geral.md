# 01 — Visão geral

## Objetivo

Automatizar o ciclo de jogo de um APK de MU para acumular **MU Coins** continuamente, sem intervenção humana, recuperando-se sozinho de situações comuns: desconexão, morte do personagem, popups, inventário cheio e travamentos.

## Princípio de funcionamento

O bot **não lê memória nem modifica o APK**. Ele se comporta como um jogador humano olhando a tela:

```
 ┌─────────┐   imagem    ┌───────────┐   estado   ┌──────────┐  comando  ┌─────────┐
 │  APK    │ ──────────▶ │ Percepção │ ─────────▶ │ Decisão  │ ────────▶ │  Ação   │
 │(Android)│             │ OCR+Visão │            │  (FSM)   │           │  (ADB)  │
 └─────────┘ ◀────────────────────────────────────────────────────────── └─────────┘
                                  toque / arraste
```

1. **Captura** uma imagem da tela.
2. **Percepção:** recorta regiões de interesse e aplica OCR e reconhecimento de imagens para extrair informações (HP, MP, saldo de MU Coins, nome do mapa, botões e popups visíveis).
3. **Decisão:** a máquina de estados identifica em qual tela o jogo está e qual é o próximo passo da rotina ativa.
4. **Ação:** envia toques e arrastes via ADB.
5. Repete o ciclo, tipicamente de 2 a 5 vezes por segundo.

## Escopo

### Dentro do escopo
- Auto-hunt em mapas configurados e reativação do auto-combate quando ele desligar.
- Coleta de recompensas (login diário, correio, conquistas, baú de tempo online).
- Missões diárias e eventos com horário fixo (masmorras, eventos de grupo).
- Venda ou descarte de itens quando o inventário enche.
- Uso de poções, compra de poções e reviver após morte.
- Reconexão e reabertura do app após crash ou queda.
- Medição de **MU Coins por hora** lendo o saldo via OCR.

### Fora do escopo
- Modificação do APK, leitura de memória, interceptação de pacotes de rede.
- Compras com dinheiro real.
- Negociações com outros jogadores (marketplace/trocas) — apenas como fase futura opcional, pelo alto risco de perdas no jogo por erro de leitura.

## Requisitos não funcionais

| Requisito | Meta |
|-----------|------|
| Tempo de um ciclo (captura + leitura + decisão) | Menos de 500 ms |
| Precisão do OCR de números nas ROIs calibradas | Acima de 98% |
| Autonomia | 8 horas ou mais sem intervenção |
| Recuperação | Voltar a um estado conhecido em menos de 60 s após qualquer erro |
| Múltiplas instâncias | Suportar vários emuladores em paralelo, um processo do bot por instância |

## Glossário

| Termo | Significado |
|-------|-------------|
| **ROI** | *Region of Interest*: retângulo da tela onde algo é lido |
| **Âncora** | Elemento visual fixo usado para reconhecer uma tela (ex.: ícone do minimapa) |
| **Estado / tela** | Situação identificada do jogo: `MAPA`, `INVENTARIO`, `MORTO`, `CARREGANDO`... |
| **Rotina** | Conjunto de objetivos executados em ordem (ex.: "fazer diárias", "farmar no mapa X") |
| **Watchdog** | Componente que detecta travamentos e força a recuperação |
| **Template** | Pequena imagem de referência (botão, ícone) procurada na tela |
| **Confiança** | Pontuação de 0 a 1 que indica o quanto uma leitura é confiável |
