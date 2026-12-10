# 02 — Arquitetura

## Visão em camadas

```
┌──────────────────────────────────────────────────────────────┐
│                       Orquestrador                           │
│     (loop principal, agenda de rotinas, watchdog, pausa)      │
├───────────────┬──────────────────────┬───────────────────────┤
│   Rotinas     │  Máquina de estados  │   Agendador de eventos │
│ (objetivos)   │  (telas/transições)  │  (horários do jogo)    │
├───────────────┴──────────────────────┴───────────────────────┤
│                         Percepção                            │
│   OCR  •  Template matching  •  Detecção de cor  •  ROIs      │
├──────────────────────────────────────────────────────────────┤
│                    Dispositivo (ADB)                         │
│        Captura de tela  •  Toques/arrastes  •  Apps          │
└──────────────────────────────────────────────────────────────┘
```

Cada camada só conversa com a camada imediatamente abaixo. Assim é possível trocar o motor de OCR ou o método de captura sem mexer nas rotinas.

## Módulos

| Módulo | Responsabilidade |
|--------|------------------|
| **Dispositivo** | Conectar ao emulador, capturar tela, enviar toques, abrir/fechar o APK, verificar se o app está em primeiro plano. |
| **Percepção** | Receber uma imagem e devolver uma "fotografia" estruturada do jogo: tela atual, valores lidos, elementos visíveis e a confiança de cada leitura. |
| **OCR** | Ler textos e números das ROIs, com pré-processamento e validação (ver [05](05-ocr.md)). |
| **Detecção visual** | Template matching, cores de barras de HP/MP, presença de ícones (ver [06](06-deteccao-visual.md)). |
| **Máquina de estados** | Decidir em qual tela o jogo está e como navegar de uma tela para outra (ver [07](07-maquina-de-estados.md)). |
| **Rotinas** | Objetivos de alto nível: farmar, fazer diárias, vender itens (ver [09](09-rotinas-de-farm.md)). |
| **Agendador** | Saber quando um evento do jogo começa e interromper o farm para participar. |
| **Watchdog** | Detectar tela congelada, estado desconhecido por muito tempo ou app fechado, e acionar recuperação. |
| **Config** | Carregar parâmetros, perfis por resolução e por conta (ver [10](10-configuracao.md)). |
| **Telemetria** | Logs, screenshots de erro, métricas de MU Coins por hora (ver [11](11-logs-e-monitoramento.md)). |

## Fluxo de um ciclo

1. O orquestrador pede uma captura ao módulo Dispositivo.
2. A Percepção identifica a tela usando âncoras visuais (rápido) e, só se necessário, OCR do título (mais lento).
3. Conforme a tela, a Percepção lê apenas as ROIs relevantes (ex.: na tela de mapa lê HP, MP e status do auto-combate; na tela de inventário lê ocupação).
4. A rotina ativa recebe o estado e devolve a próxima ação desejada.
5. A máquina de estados traduz a ação em navegação (ex.: "abrir inventário" vira "tocar no ícone da mochila").
6. O Dispositivo executa o toque e o orquestrador aguarda o tempo de reação configurado.
7. O watchdog é alimentado com o resultado do ciclo.

## Organização sugerida do projeto

| Pasta | Conteúdo |
|-------|----------|
| `docs/` | Esta documentação |
| `config/` | Arquivos de configuração e perfis |
| `assets/templates/` | Imagens de referência (botões, ícones), separadas por resolução |
| `assets/rois/` | Definições das regiões de interesse por resolução |
| `dataset/` | Screenshots rotulados para testes e calibração |
| `logs/` | Logs de execução e screenshots de erro |
| `src/` | Código-fonte, dividido pelos módulos acima |
| `tests/` | Testes offline usando o dataset |

## Decisões de projeto

- **Resolução fixa por perfil:** o emulador sempre roda na mesma resolução (recomendado 1280×720). ROIs e templates são definidos para ela; outras resoluções exigem novo perfil.
- **OCR só onde precisa:** OCR é a etapa mais cara. Identificação de telas deve usar âncoras visuais; OCR fica para números e textos que mudam.
- **Toda leitura tem confiança:** decisões críticas (vender item, confirmar compra) só acontecem com confiança acima de um limite.
- **Falhar para um estado seguro:** em caso de dúvida, o bot fecha popups e volta à tela principal do mapa, nunca "chuta" toques.
- **Um processo por instância:** facilita escalar para vários emuladores e isola falhas.
