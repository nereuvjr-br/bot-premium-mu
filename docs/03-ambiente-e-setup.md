# 03 — Ambiente e setup

## Requisitos de máquina

| Item | Mínimo | Recomendado |
|------|--------|-------------|
| Sistema | Windows 10 | Windows 11 |
| Processador | 4 núcleos com virtualização (VT-x / AMD-V) | 8 núcleos |
| Memória | 8 GB | 16 GB ou mais |
| Disco | 20 GB livres | SSD |
| GPU | Integrada | Dedicada (acelera emulador e OCR) |

A **virtualização** precisa estar ativada na BIOS/UEFI para o emulador ter desempenho aceitável.

## Emulador

Opções comuns: **LDPlayer**, **MuMu Player**, **BlueStacks**, **Nox**. Um celular físico com depuração USB também funciona.

### Configurações recomendadas do emulador
- Resolução **1280×720** (paisagem), DPI **240**.
- 2 a 4 núcleos e 4 GB de memória por instância.
- Taxa de quadros limitada a 30 FPS (reduz consumo).
- **Depuração ADB habilitada** nas configurações do emulador.
- Animações do Android reduzidas ou desligadas (opções de desenvolvedor).
- Não deixar o computador suspender enquanto o bot roda.

## ADB (Android Debug Bridge)

1. Baixar o **Android SDK Platform-Tools** do site oficial do Android Developers (ou usar o ADB que acompanha o emulador).
2. Adicionar a pasta ao PATH do Windows.
3. Verificar se o dispositivo aparece:

```powershell
adb devices
```

Para emuladores que expõem porta de rede, conectar primeiro (a porta varia conforme o emulador e a instância):

```powershell
adb connect 127.0.0.1:5555
```

> Use sempre a mesma versão do ADB que o emulador, para evitar que um derrube o servidor do outro.

## Ferramentas de software

| Ferramenta | Para quê |
|-----------|----------|
| Python 3.11 ou superior | Linguagem sugerida para a implementação |
| OpenCV | Processamento de imagem e template matching |
| PaddleOCR | Motor principal de OCR |
| Tesseract | OCR alternativo, bom para números |
| Biblioteca de ADB (ex.: adbutils) | Controle do dispositivo |

Recomenda-se isolar as dependências em um ambiente virtual próprio do projeto.

## Instalação do APK

1. Obter o APK **somente da fonte oficial** do jogo (APKs de terceiros podem conter malware e roubar a conta).
2. Instalar no emulador arrastando o arquivo para a janela, ou via ADB.
3. Anotar o **nome do pacote** do jogo — o bot usa esse nome para abrir, fechar e verificar o app. Ele pode ser descoberto listando os pacotes instalados pelo ADB.

## Preparação dentro do jogo

- Criar/usar a conta que será automatizada (de preferência secundária).
- Completar o tutorial manualmente.
- Definir idioma fixo (o OCR depende dele).
- Reduzir gráficos e efeitos ao mínimo: menos partículas = OCR e templates mais confiáveis.
- Ocultar outros jogadores e nomes, se o jogo permitir.
- Configurar o auto-combate (habilidades, poções automáticas, filtro de coleta de itens).

## Checklist de validação

- [ ] `adb devices` mostra o dispositivo como `device`
- [ ] É possível capturar uma imagem da tela
- [ ] É possível enviar um toque e o jogo reagir
- [ ] A resolução é a definida no perfil
- [ ] O nome do pacote do jogo está anotado
- [ ] O idioma e os gráficos estão fixados
