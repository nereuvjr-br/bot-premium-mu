# 13 — Troubleshooting

## Conexão

| Sintoma | Causa provável | Solução |
|---------|----------------|---------|
| Dispositivo não aparece | Depuração desligada ou porta errada | Habilitar ADB no emulador e conectar na porta correta |
| Status `unauthorized` | Autorização não aceita | Aceitar o aviso na tela do dispositivo |
| Status `offline` | Servidor ADB travado | Reiniciar o servidor ADB |
| Conexão cai sozinha | Versões diferentes de ADB | Usar um único executável |

## Captura

| Sintoma | Causa provável | Solução |
|---------|----------------|---------|
| Imagem preta | Modo gráfico do emulador ou proteção de captura do app | Trocar o renderizador (DirectX/OpenGL); se o app bloquear capturas, não tentar contornar |
| Ciclo lento | `screencap` | Migrar para scrcpy |
| Imagem girada | Orientação | Fixar paisagem |

## OCR

| Sintoma | Causa provável | Solução |
|---------|----------------|---------|
| Números trocados | Texto pequeno | Ampliar mais a ROI |
| Lê lixo junto | ROI grande demais | Apertar o recorte |
| Falha em certos mapas | Fundo claro ou com efeitos | Filtro por cor do texto |
| Perde a vírgula/ponto | Limiarização agressiva | Ajustar o limite |
| Lento demais | OCR em excesso | Ler menos vezes, usar templates, ativar GPU |

## Comportamento

| Sintoma | Causa provável | Solução |
|---------|----------------|---------|
| Toca no lugar errado | Resolução diferente do perfil | Corrigir resolução ou recalibrar |
| Fica preso em uma tela | Âncora faltando | Adicionar template a partir da captura de erro |
| Toques duplicados | Espera curta | Aguardar condição visual |
| Auto-combate desligado | Estado não detectado | Revisar templates ligado/desligado |
| Reinícios em sequência | Atualização ou manutenção do servidor | Pausar e verificar manualmente |

## Ao investigar um erro

1. Ler o último trecho do log antes da falha.
2. Abrir a captura de erro.
3. Reproduzir a leitura offline com essa imagem.
4. Adicionar a imagem ao dataset para o erro não voltar.
