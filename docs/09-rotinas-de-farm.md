# 09 — Rotinas de farm

## Fontes de MU Coins

As fontes variam entre versões e servidores. **Antes de configurar as rotinas, preencha esta tabela** com o que o seu jogo oferece, medindo o retorno de cada uma:

| Fonte | MU Coins por vez | Tempo gasto | Limite diário | Prioridade |
|-------|------------------|-------------|---------------|------------|
| Login diário | ? | ? | 1 | Alta |
| Missões diárias | ? | ? | ? | Alta |
| Eventos com horário | ? | ? | ? | Alta |
| Conquistas | ? | ? | — | Média |
| Correio / recompensas | ? | ? | — | Média |
| Auto-hunt (drops) | ? | contínuo | ? | Base |

## Prioridade geral

1. Emergências (desconexão, morte, popup)
2. Eventos com horário que estão abertos
3. Recompensas disponíveis
4. Missões diárias pendentes
5. Manutenção (inventário cheio, poções)
6. Auto-hunt (atividade padrão)

## Rotina: auto-hunt

1. Ir ao mapa e ao ponto configurados (pelo mapa do jogo ou teleporte).
2. Ligar o auto-combate.
3. A cada ciclo, verificar:
   - auto-combate ainda ligado;
   - HP acima do limite (senão usar poção);
   - personagem vivo;
   - mapa correto.
4. Se o personagem ficar muito tempo sem ganhar experiência ou sair do ponto, reposicionar.
5. A cada intervalo, ler MU Coins, inventário e poções.

## Rotina: recompensas

1. Procurar bolinhas vermelhas nos ícones do menu.
2. Abrir cada janela com notificação.
3. Tocar em "Coletar" / "Coletar tudo".
4. Fechar e confirmar o retorno ao mapa.

## Rotina: missões diárias

1. Abrir a janela de missões e ler nome e progresso de cada uma.
2. Ignorar as que estão na lista de exclusão (ex.: exigem grupo ou gasto).
3. Aceitar e usar o botão de caminho automático.
4. Acompanhar o progresso até completar.
5. Entregar e passar à próxima.
6. Registrar o dia como concluído (respeitando o horário de reinício do servidor).

## Rotina: eventos com horário

1. Manter a agenda dos eventos no arquivo de configuração.
2. Um pouco antes do horário, interromper o farm e fechar janelas.
3. Entrar no evento, ligar o auto-combate e aguardar o fim.
4. Coletar a recompensa e voltar ao ponto de farm.

## Rotina: venda de itens

**Gatilho:** ocupação do inventário acima do limite (ex.: 85%).

1. Abrir o inventário.
2. Classificar os itens ([06](06-deteccao-visual.md)).
3. Vender somente o que a regra permite (ex.: apenas itens comuns, sem opções especiais).
4. Confirmar que a ocupação diminuiu.
5. Voltar ao farm.

Se o jogo tiver venda automática por filtro, prefira-a: é muito mais segura.

## Rotina: poções

1. Quando o estoque lido ficar abaixo do mínimo, ir à loja.
2. Comprar a quantidade configurada **somente com a moeda comum do jogo**, nunca com MU Coins.
3. Conferir o estoque e voltar.

## Rotina: morte

1. Reviver (opção gratuita; nunca a paga).
2. Voltar ao ponto de farm.
3. Contar mortes: acima do limite por hora, mudar para um mapa mais fácil ou pausar.

## Ciclo diário de exemplo

| Momento | Atividade |
|---------|-----------|
| Após o reinício diário | Login, recompensas, missões diárias |
| Ao longo do dia | Auto-hunt |
| Horários de evento | Eventos |
| A cada 1 hora | Recompensas e venda de itens |
| Fim da sessão | Relatório de MU Coins obtidos |
