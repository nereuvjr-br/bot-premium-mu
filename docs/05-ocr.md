# 05 — OCR

## Onde o OCR é usado

| Informação | Tipo | Frequência | Criticidade |
|-----------|------|------------|-------------|
| Saldo de MU Coins | Número | Periódica (ex.: a cada 5 min) | Alta |
| Nível e experiência | Número | Periódica | Baixa |
| HP / MP (valor numérico) | Número | Alta | Média |
| Nome do mapa e coordenadas | Texto/número | Média | Média |
| Ocupação do inventário (ex.: `58/64`) | Fração | Periódica | Alta |
| Título de janelas e popups | Texto | Quando a tela é desconhecida | Alta |
| Texto de botões (Confirmar, Cancelar, Reviver) | Texto | Sob demanda | Alta |
| Progresso de missão (ex.: `3/10`) | Fração | Média | Média |
| Contagem regressiva de eventos | Tempo `mm:ss` | Média | Média |

## Escolha do motor

| Motor | Pontos fortes | Pontos fracos | Uso sugerido |
|-------|--------------|---------------|--------------|
| **PaddleOCR** | Bom com fontes estilizadas e vários idiomas | Instalação mais pesada | Textos em geral |
| **Tesseract** | Leve, aceita lista de caracteres permitidos | Sofre com fundo complexo | Números em ROIs limpas |
| **EasyOCR** | Fácil de usar | Mais lento sem GPU | Alternativa para textos |
| **Templates de dígitos** | Extremamente rápido e preciso com a fonte do jogo | Precisa montar os modelos de 0–9 | HP/MP e contadores lidos o tempo todo |

> Para números mostrados sempre com a mesma fonte, reconhecer os dígitos por template costuma ser **melhor que OCR genérico**.

## Pipeline de leitura

```
Imagem → Recorte da ROI → Ampliação → Pré-processamento → OCR → Limpeza → Validação → Valor + confiança
```

### 1. Recorte
Recortar só o necessário, com poucos pixels de margem. Nunca rodar OCR na tela inteira no loop principal.

### 2. Ampliação
Ampliar a ROI de 2 a 4 vezes. Textos com menos de ~20 px de altura são lidos muito mal.

### 3. Pré-processamento
Testar combinações no dataset e fixar a melhor **por ROI**:

| Técnica | Quando ajuda |
|---------|-------------|
| Escala de cinza | Quase sempre |
| Filtro por cor (HSV) | Texto de cor fixa (dourado, branco) sobre fundo variado |
| Limiarização (binarização) | Texto com bom contraste |
| Inversão | Texto claro em fundo escuro, no Tesseract |
| Dilatação/erosão leve | Fontes muito finas ou com contorno |
| Remoção de ruído | Efeitos de partículas atrás do texto |

### 4. Configuração do motor
- Informar que a ROI é **uma única linha** (ou palavra).
- Para números, restringir os caracteres permitidos a `0–9 . , / : K M B`.

### 5. Limpeza e conversão

| Leitura bruta | Interpretação |
|---------------|---------------|
| `1.234.567` / `1,234,567` | 1234567 |
| `12.5K` | 12500 |
| `3.2M` | 3200000 |
| `58/64` | atual 58, total 64 |
| `02:35` | 155 segundos |

Correções de confusões comuns **apenas em campos numéricos**: `O`→`0`, `l`/`I`→`1`, `S`→`5`, `B`→`8` (cuidado: `B` pode significar bilhão quando aparece como sufixo).

### 6. Validação
Uma leitura só é aceita se:

- a confiança for maior que o limite da ROI (ex.: 0,85);
- o formato for o esperado;
- o valor for plausível (ex.: inventário atual não passa do total; saldo não multiplica por 10 em 5 minutos);
- em campos críticos, **duas leituras consecutivas concordarem**.

Leituras rejeitadas **não substituem** o último valor válido; após várias rejeições seguidas, salvar a ROI para análise.

## Textos de botões e popups

- Comparar com uma lista de palavras esperadas usando **correspondência aproximada** (tolerar 1–2 caracteres errados).
- Normalizar: ignorar acentos, maiúsculas e espaços extras.
- Manter um **dicionário por idioma** do jogo, no arquivo de configuração.

## Desempenho

- Carregar o motor de OCR **uma única vez**, na inicialização.
- Não reprocessar uma ROI que não mudou desde o ciclo anterior (comparação rápida de pixels).
- Ler cada campo na frequência necessária, não em todo ciclo.

## Metas de qualidade

| Campo | Acerto mínimo no dataset |
|-------|--------------------------|
| MU Coins, inventário | 99% |
| HP/MP, progresso, tempo | 98% |
| Títulos e botões (com correspondência aproximada) | 97% |
