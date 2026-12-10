# 11 — Logs e monitoramento

## O que registrar

| Evento | Nível | Informações |
|--------|-------|-------------|
| Início e fim de sessão | INFO | Perfil, versão, configuração usada |
| Mudança de estado | INFO | Estado anterior, novo, duração |
| Ação executada | DEBUG | Ação, alvo, resultado |
| Leitura de OCR | DEBUG | ROI, texto bruto, valor, confiança |
| Leitura rejeitada | AVISO | Motivo e recorte |
| Venda de itens | INFO | Quantidade e raridade |
| Recuperação | AVISO | Passo aplicado |
| Falha grave / pausa | ERRO | Motivo e captura |

## Screenshots de erro

Salvar a captura completa e o recorte problemático quando houver estado desconhecido, tempo limite de transição, popup não reconhecido ou rejeições seguidas de OCR. Apagar automaticamente após o período de retenção.

## Métricas

| Métrica | Cálculo |
|---------|---------|
| **MU Coins por hora** | (saldo atual − saldo anterior) ÷ horas decorridas, separando gastos |
| Tempo farmando | Tempo em `MAPA` com auto ligado ÷ tempo total |
| Mortes por hora | Contagem de `MORTO` |
| Recuperações por hora | Contagem de passos de recuperação |
| Precisão do OCR | Leituras aceitas ÷ leituras feitas |
| Missões/eventos do dia | Concluídos ÷ disponíveis |

Salvar o histórico em uma tabela simples (CSV ou SQLite) com data, perfil, saldo e rotina, para comparar mapas e estratégias.

## Relatório de sessão

Ao encerrar: duração, MU Coins obtidos, média por hora, missões e eventos concluídos, mortes, erros e capturas salvas.

## Notificações

Avisar o usuário apenas quando for preciso agir ou quando algo importante terminar:

- CAPTCHA, verificação ou login em outro dispositivo;
- atualização obrigatória;
- limite de reinícios atingido;
- inventário cheio sem venda permitida;
- relatório diário.

## Controle manual

- Atalho ou comando para **pausar**, **retomar** e **parar** imediatamente.
- Ao pausar, o bot não envia nenhum toque.
- Ao retomar, reidentifica a tela antes de agir.
