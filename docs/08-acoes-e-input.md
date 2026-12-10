# 08 — Ações e input

## Tipos de ação

| Ação | Uso |
|------|-----|
| Toque | Botões e ícones |
| Toque longo | Detalhes de itens |
| Arraste | Rolar listas, mover o direcional virtual |
| Tecla do Android | Voltar, Home |
| Texto | Quantidades ou busca (raro) |
| Abrir / fechar app | Inicialização e recuperação |

Senhas **não** devem ser digitadas nem armazenadas pelo bot: faça o login manualmente uma vez e deixe o jogo manter a sessão.

## Ações nomeadas

As rotinas pedem ações pelo nome (`abrir_inventario`, `ligar_auto`, `reviver`), nunca por coordenadas. A posição vem, nesta ordem:

1. posição encontrada pelo template ou OCR no momento;
2. posição fixa do perfil de resolução (apenas para elementos que nunca se movem).

## Contrato de uma ação

| Campo | Exemplo para `abrir_inventario` |
|-------|----------------------------------|
| Pré-condição | Estado `MAPA` |
| Alvo | Template do ícone da mochila |
| Resultado esperado | Estado `INVENTARIO` |
| Tempo limite | 5 s |
| Repetições | até 3 |
| Em falha | Recuperação |

## Temporização

| Momento | Espera sugerida |
|---------|-----------------|
| Entre toques simples | 0,3 – 0,8 s |
| Após abrir uma janela | até a âncora aparecer |
| Troca de mapa | até sair de `CARREGANDO` (limite 60 s) |
| Após reviver | 2 – 5 s |

Prefira **esperar por uma condição visual** em vez de esperas fixas. Variar levemente o ponto do toque (dentro do botão) e os intervalos evita toques duplicados por atraso do jogo e torna o comportamento menos rígido — isso **não** garante que o bot passe despercebido.

## Ações protegidas

Exigem confirmação dupla (leitura confiável antes e verificação depois):

- vender ou descartar itens;
- confirmar qualquer janela que gaste moeda do jogo;
- usar itens raros.

Ações **proibidas** ao bot:

- qualquer compra com dinheiro real (bloquear toques quando a tela de pagamento da loja de aplicativos estiver aberta);
- trocas com outros jogadores;
- excluir personagem ou alterar dados da conta;
- resolver CAPTCHA ou verificação humana.

Como proteção extra, não deixe método de pagamento cadastrado na conta Google usada no emulador.

## Modo simulação

Um modo em que o bot decide e registra a ação, mas **não toca na tela**. Obrigatório para validar rotinas novas.
