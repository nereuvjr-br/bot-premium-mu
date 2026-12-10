# 07 — Máquina de estados

A máquina de estados responde a duas perguntas: **"onde estou?"** e **"como chego onde quero?"**.

## Estados

| Estado | Descrição | Ação padrão |
|--------|-----------|-------------|
| `APP_FECHADO` | O jogo não está em primeiro plano | Abrir o APK |
| `CARREGANDO` | Tela de carregamento | Aguardar (com tempo limite) |
| `LOGIN` | Tela inicial | Tocar em entrar |
| `SELECAO_PERSONAGEM` | Escolha de personagem | Selecionar o configurado |
| `MAPA` | Personagem no mundo | Executar a rotina ativa |
| `INVENTARIO` | Mochila aberta | Vender/organizar ou fechar |
| `LOJA` | Loja/NPC aberto | Comprar poções, vender ou fechar |
| `MISSOES` | Janela de missões | Aceitar/entregar ou fechar |
| `EVENTOS` | Janela de eventos | Entrar no evento ou fechar |
| `RECOMPENSAS` | Correio, login diário, conquistas | Coletar |
| `MORTO` | Personagem derrotado | Reviver |
| `POPUP` | Aviso sobreposto | Tratar conforme o texto |
| `DESCONECTADO` | Perda de conexão | Reconectar |
| `DESCONHECIDO` | Nada reconhecido | Recuperação |

## Transições principais

```
APP_FECHADO → CARREGANDO → LOGIN → SELECAO_PERSONAGEM → CARREGANDO → MAPA
                                                                      │
              ┌───────────────┬──────────────┬─────────────┬──────────┤
              ▼               ▼              ▼             ▼          ▼
          INVENTARIO        LOJA          MISSOES       EVENTOS     MORTO
              │               │              │             │          │
              └───────────────┴──────► MAPA ◄┴─────────────┴──────────┘

Qualquer estado → POPUP | DESCONECTADO | DESCONHECIDO | APP_FECHADO
```

## Ordem de verificação

A identificação segue prioridade, porque telas podem se sobrepor:

1. App em primeiro plano?
2. Desconectado?
3. Popup?
4. Morto?
5. Carregando?
6. Janelas (inventário, loja, missões, eventos, recompensas)
7. Mapa
8. Login e seleção de personagem
9. Desconhecido

## Regras de transição

- Cada transição tem **ação**, **estado esperado** e **tempo limite**.
- Depois de agir, o bot **confirma** que chegou ao estado esperado; se não, tenta novamente (máximo de 3 vezes) e depois entra em recuperação.
- Um estado só é aceito depois de reconhecido em **duas capturas seguidas**, para ignorar quadros de transição.

## Tratamento de popups

| Texto reconhecido (exemplos) | Resposta |
|------------------------------|----------|
| "Desconectado", "Conexão perdida" | Confirmar e reconectar |
| "Inventário cheio" | Iniciar rotina de venda |
| "Poções insuficientes" | Iniciar rotina de compra |
| Convite de grupo, amizade, troca ou duelo | Recusar |
| Oferta de compra / pacote promocional | **Fechar** |
| Atualização obrigatória | Pausar o bot e avisar o usuário |
| Verificação humana / CAPTCHA | **Pausar o bot e avisar o usuário** |
| Outro login detectado | Pausar o bot e avisar o usuário |
| Texto desconhecido | Salvar captura, tentar fechar pelo "X", nunca confirmar |

## Recuperação (estado `DESCONHECIDO`)

Escalonamento, avançando só se o passo anterior falhar:

1. Aguardar alguns segundos e capturar de novo.
2. Procurar botão de fechar ("X", "Voltar", "Cancelar").
3. Enviar o botão **Voltar** do Android (se surgir "deseja sair?", cancelar).
4. Fechar e reabrir o APK.
5. Reiniciar o emulador.
6. Pausar e notificar o usuário.

Limite de reinícios por hora (ex.: 3) para evitar ciclos infinitos.
