# 04 — Captura de tela

Toda a percepção depende de imagens corretas. A captura precisa ser **rápida**, **sem perdas** e **sempre na mesma resolução**.

## Métodos disponíveis

| Método | Latência típica | Vantagens | Desvantagens |
|--------|-----------------|-----------|--------------|
| ADB `screencap` | 200–600 ms | Simples, sem instalar nada, imagem sem perdas | Lento |
| scrcpy (fluxo de vídeo) | 30–100 ms | Muito rápido, funciona em celular e emulador | Compressão de vídeo pode borrar textos pequenos |
| minicap | 20–80 ms | Rápido | Compatibilidade limitada com versões novas do Android |
| Captura da janela do emulador no Windows | 10–50 ms | Muito rápido | Depende da janela visível e do tamanho dela |

**Recomendação:** começar com ADB `screencap` (confiável para desenvolver) e migrar para scrcpy se o tempo de ciclo ficar alto. Para leitura de números pequenos, pode-se usar scrcpy no loop e tirar um `screencap` sem perdas apenas nas leituras críticas.

## Regras de captura

1. **Conferir a resolução** na inicialização; se for diferente do perfil, interromper com mensagem clara.
2. **Conferir a orientação**: o jogo roda em paisagem.
3. **Descartar quadros inválidos** (todo preto, truncado, tamanho errado) e tentar de novo.
4. **Detectar tela congelada**: se várias capturas seguidas forem idênticas por muito tempo, avisar o watchdog.
5. **Uma captura por ciclo**: todas as leituras do ciclo usam a mesma imagem, para não misturar momentos diferentes.

## Estabilidade antes de ler

Logo após um toque, a tela pode estar em animação. Antes de decisões importantes:

- aguardar o tempo mínimo de transição;
- capturar duas imagens com pequeno intervalo;
- só prosseguir quando a região de interesse estiver praticamente igual nas duas.

## Salvamento para o dataset

Durante o desenvolvimento, ter um modo "gravação" que salva uma imagem a cada poucos segundos enquanto você joga manualmente. Essas imagens formam o banco de testes descrito em [12](12-testes-e-calibracao.md).

Nomeie com data, hora e tela, por exemplo: `inventario_2026-12-10_14-32-05.png`.

> ⚠️ As capturas podem conter nome do personagem, ID da conta e mensagens de chat. Não compartilhe o dataset sem ocultar esses dados.
