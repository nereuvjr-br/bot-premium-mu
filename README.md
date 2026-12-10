# 🤖 Bot Premium MU

> Documentação de um bot baseado em **OCR e visão computacional** para farmar **MU Coins** automaticamente em um APK de MU.

![Status](https://img.shields.io/badge/status-documenta%C3%A7%C3%A3o-blue)
![Código](https://img.shields.io/badge/c%C3%B3digo-ainda%20n%C3%A3o-lightgrey)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-green)

> [!WARNING]
> Automação de jogos normalmente viola os Termos de Serviço do publisher e pode resultar em **banimento da conta**. Use por sua conta e risco.

> [!NOTE]
> Este repositório contém **somente a documentação**. Ainda não há código para executar.

## 💡 Como funciona

O bot não lê memória nem modifica o APK: ele olha a tela e toca nela, como um jogador.

```mermaid
flowchart LR
    A[APK no emulador] -->|screenshot| B[Percepção<br/>OCR + visão]
    B -->|estado| C[Decisão<br/>máquina de estados]
    C -->|comando| D[Ação<br/>ADB]
    D -->|toque / arraste| A
```

## ✨ Funcionalidades planejadas

- ⚔️ Auto-hunt com retorno ao ponto de farm
- 🎁 Coleta de recompensas e missões diárias
- ⏰ Participação em eventos com horário
- 🎒 Venda segura de itens e compra de poções
- 💀 Revive, reconexão e recuperação de travamentos
- 📊 Métrica de MU Coins por hora

## 📚 Documentação

| Etapa | Documentos |
|-------|------------|
| **Entender** | [Visão geral](docs/01-visao-geral.md) · [Arquitetura](docs/02-arquitetura.md) |
| **Preparar** | [Ambiente e setup](docs/03-ambiente-e-setup.md) · [Captura de tela](docs/04-captura-de-tela.md) |
| **Perceber** | [OCR](docs/05-ocr.md) · [Detecção visual](docs/06-deteccao-visual.md) |
| **Agir** | [Máquina de estados](docs/07-maquina-de-estados.md) · [Ações e input](docs/08-acoes-e-input.md) · [Rotinas de farm](docs/09-rotinas-de-farm.md) |
| **Operar** | [Configuração](docs/10-configuracao.md) · [Logs e monitoramento](docs/11-logs-e-monitoramento.md) · [Testes e calibração](docs/12-testes-e-calibracao.md) · [Troubleshooting](docs/13-troubleshooting.md) |
| **Planejar** | [Roadmap](docs/14-roadmap.md) |

## 🛠️ Tecnologias previstas

`Python 3.11+` · `ADB` · `OpenCV` · `PaddleOCR` · `Tesseract` · `YAML`

## 🗺️ Roadmap resumido

- [x] Documentação inicial
- [ ] Levantar as fontes de MU Coins do jogo
- [ ] Captura de tela e toques via ADB
- [ ] Banco de screenshots e calibração
- [ ] OCR e identificação de telas
- [ ] Rotinas de farm
- [ ] Testes de longa duração

## 🔒 Limites do projeto

O bot **não** faz compras com dinheiro real, não resolve CAPTCHA, não negocia com outros jogadores e não altera o APK.
