# 10 — Configuração

Todo comportamento ajustável fica em arquivos de configuração, sem necessidade de mudar o programa. Formato sugerido: YAML, um arquivo geral e um por perfil/conta.

## Dispositivo

| Parâmetro | Descrição | Exemplo |
|-----------|-----------|---------|
| `serial_adb` | Identificador do dispositivo | `127.0.0.1:5555` |
| `pacote_jogo` | Nome do pacote do APK | preencher |
| `resolucao` | Resolução do perfil | `1280x720` |
| `metodo_captura` | `screencap`, `scrcpy` | `screencap` |
| `intervalo_ciclo_ms` | Intervalo entre ciclos | `400` |

## OCR e detecção

| Parâmetro | Descrição | Exemplo |
|-----------|-----------|---------|
| `idioma` | Idioma do jogo | `pt` |
| `motor_ocr` | `paddle`, `tesseract` | `paddle` |
| `confianca_minima` | Limite geral do OCR | `0.85` |
| `limite_template` | Pontuação mínima de template | `0.85` |

## Farm

| Parâmetro | Descrição | Exemplo |
|-----------|-----------|---------|
| `mapa` | Mapa de auto-hunt | `Lorencia` |
| `ponto` | Coordenadas no mapa | `135, 120` |
| `hp_usar_pocao` | Percentual de HP | `50` |
| `pocoes_minimas` | Estoque mínimo | `100` |
| `inventario_limite` | Percentual que dispara a venda | `85` |
| `max_mortes_hora` | Limite antes de mudar de mapa | `3` |

## Rotinas

| Parâmetro | Descrição | Exemplo |
|-----------|-----------|---------|
| `ativas` | Rotinas habilitadas | `recompensas, diarias, eventos, farm` |
| `missoes_ignoradas` | Missões a não fazer | lista de nomes |
| `agenda_eventos` | Nome, dias, horário, antecedência | preencher |
| `horario_reinicio_diario` | Virada do dia no servidor | `00:00` |

## Segurança

| Parâmetro | Descrição | Padrão |
|-----------|-----------|--------|
| `modo_simulacao` | Não tocar na tela | `ligado` na primeira execução |
| `permitir_venda` | Habilita a venda de itens | `desligado` até validar |
| `raridades_vendaveis` | Quais podem ser vendidas | apenas comuns |
| `max_reinicios_hora` | Limite de recuperação | `3` |
| `duracao_max_sessao_h` | Parada automática | `8` |

## Monitoramento

| Parâmetro | Descrição | Exemplo |
|-----------|-----------|---------|
| `nivel_log` | Detalhe dos registros | `INFO` |
| `salvar_screenshot_em_erro` | Guardar captura em falhas | `sim` |
| `dias_retencao` | Limpeza automática | `7` |
| `canal_notificacao` | Nenhum, Telegram, Discord | `nenhum` |

## Validação

Na inicialização, a configuração deve ser validada por completo: campo ausente, valor fora da faixa ou template inexistente interrompe o bot com mensagem clara, antes de qualquer toque.

Tokens de notificação ficam em variáveis de ambiente ou em arquivo local separado, nunca junto da configuração compartilhável.
