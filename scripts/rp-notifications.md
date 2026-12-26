# RP Notifications

O **RP Notifications** é um sistema standalone de notificações NUI para FiveM. Não depende de ESX, QBCore, Qbox ou outro framework.

## Funcionalidades

O recurso inclui os tipos `success`, `error`, `warning` e `info`, duração configurável, fecho automático, botão de fechar, barra de progresso, ícones, som discreto e suporte para Lua e JavaScript.

## Requisitos

É necessário um FXServer atualizado. Não é necessário `onesync`, framework ou dependência externa obrigatória.

## Instalação

Copia a pasta `rp_notifications` para `resources` e adiciona ao `server.cfg`:

```cfg
ensure rp_notifications
```

Para recarregar sem reiniciar o servidor:

```text
refresh
restart rp_notifications
```

## Teste rápido

Dentro do jogo, usa:

```text
/testnotify success Mensagem de sucesso
/testnotify error Ocorreu um erro
/testnotify warning Atenção
/testnotify info Informação geral
```

## Lua client

O export segue a ordem `Notify(mensagem, tipo, duração_em_milisegundos, título)`:

```lua
exports['rp_notifications']:Notify(
    'Compraste uma água.',
    'success',
    5000,
    'Loja'
)
```

Também podes usar o evento client-side:

```lua
TriggerEvent(
    'rp_notifications:notify',
    'Não tens dinheiro suficiente.',
    'error',
    5000,
    'Pagamento'
)
```

O evento compatível `notify` também está disponível:

```lua
TriggerEvent('notify', 'Informação geral.', 'info', 5000, 'Aviso')
```

## JavaScript client

```js
exports['rp_notifications'].Notify(
  'Veículo guardado na garagem.',
  'success',
  5000,
  'Garagem'
);
```

## Lua server

Para um jogador específico:

```lua
TriggerEvent(
    'rp_notifications:notifyPlayer',
    playerId,
    'Recebeste $500.',
    'success',
    5000,
    'Salário'
)
```

Para todos os jogadores:

```lua
TriggerEvent(
    'rp_notifications:notifyAll',
    'O servidor vai reiniciar em 5 minutos.',
    'warning',
    8000,
    'Aviso do servidor'
)
```

## JavaScript server

```js
emitNet(
  'rp_notifications:notify',
  playerId,
  'Recebeste uma recompensa.',
  'success',
  5000,
  'Recompensa'
);
```

Para enviar para todos, usa `-1` como jogador alvo.

## Personalização

Edita `html/style.css` para alterar cores, posição, tamanho, fonte, sombras e animações. Edita `html/app.js` para alterar sons e ícones. O recurso não precisa de um ficheiro de configuração separado.
