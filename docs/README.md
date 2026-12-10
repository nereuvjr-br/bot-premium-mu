# Bot Premium MU — Documentação

Documentação de um bot que joga automaticamente um APK de MU (rodando em emulador Android ou celular conectado via ADB) para **farmar MU Coins**, usando **OCR** e visão computacional para "ler" a tela e decidir o que fazer.

> ⚠️ **Aviso:** automação de jogos normalmente viola os Termos de Serviço do publisher e pode resultar em banimento da conta. Use por sua conta e risco, de preferência em uma conta secundária ou servidor de teste.

## Índice

| # | Documento | Conteúdo |
|---|-----------|----------|
| 01 | [Visão geral](01-visao-geral.md) | Objetivo, escopo, como o bot "pensa" |
| 02 | [Arquitetura](02-arquitetura.md) | Módulos, fluxo de dados, organização do projeto |
| 03 | [Ambiente e setup](03-ambiente-e-setup.md) | Emulador, ADB, ferramentas necessárias |
| 04 | [Captura de tela](04-captura-de-tela.md) | Como obter imagens do APK de forma rápida e estável |
| 05 | [OCR](05-ocr.md) | Motores de OCR, pré-processamento, leitura de números e textos |
| 06 | [Detecção visual](06-deteccao-visual.md) | Regiões de interesse (ROIs), templates, cores |
| 07 | [Máquina de estados](07-maquina-de-estados.md) | Identificação de telas e transições |
| 08 | [Ações e input](08-acoes-e-input.md) | Toques, arrastes, temporização |
| 09 | [Rotinas de farm](09-rotinas-de-farm.md) | Auto-hunt, diárias, eventos, venda de itens |
| 10 | [Configuração](10-configuracao.md) | Parâmetros e perfis |
| 11 | [Logs e monitoramento](11-logs-e-monitoramento.md) | Registros, capturas de erro, MU Coins por hora |
| 12 | [Testes e calibração](12-testes-e-calibracao.md) | Banco de screenshots, validação offline, calibração |
| 13 | [Troubleshooting](13-troubleshooting.md) | Problemas comuns e soluções |
| 14 | [Roadmap](14-roadmap.md) | Fases de implementação |

## Ordem de leitura recomendada

1. **01** e **02** para entender o desenho geral.
2. **03** e **04** para preparar o ambiente e validar a captura.
3. **05**, **06** e **12** juntos: OCR e detecção são construídos em cima do banco de screenshots.
4. **07**, **08** e **09** para o comportamento do bot.
5. **10**, **11** e **13** para operar no dia a dia.

## Tecnologias de referência

| Função | Opção principal | Alternativas |
|--------|-----------------|--------------|
| Comunicação com o Android | ADB | scrcpy, minicap |
| Visão computacional | OpenCV | — |
| OCR | PaddleOCR | Tesseract, EasyOCR |
| Configuração | Arquivo YAML | JSON |
| Emulador | LDPlayer / MuMu Player | BlueStacks, Nox, celular físico |
