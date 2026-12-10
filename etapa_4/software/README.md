# Software

Para a versão final, o código do display foi integrado com o resto do projeto.

## Temporização 

Podemos selecionar três durações de limpeza: 2, 15 e 30 minutos. Quando o usuário confirma uma duração, `run_ms` armazena a duração selecionada em milissegundos e `run_start` armazena o valor atual de `HAL_GetTick()`. A cada chamada de `menu_run()`, o tempo decorrido é calculado.

Quando o tempo decorrido atinge a duração selecionada, a função `drive_stop()` é chamada automaticamente.

## Menu

O menu é implementado como uma máquina de estados. Cada tela é representada por um elemento da enumeração screen_t:
- SCREEN_MAIN: Menu principal.
- SCREEN_FREQ: Seleção do preset de frequência ativo.
- SCREEN_TIME: Seleção da duração da limpeza.
- SCREEN_CONFIRM: Confirmação ou cancelamento da operação de limpeza.
- SCREEN_ADD: Criação de um preset de frequência personalizado.
- SCREEN_DELETE: Dweletar preset personalizado.
- SCREEN_RUN: Exibição do progresso e do tempo restante da limpeza.
- SCREEN_PARTY: Reprodução de uma música.

## Interface de usuário
O menu utiliza duas entradas:
- Encoder rotativo: Navega entre as opções do menu ou altera os valores de frequência durante a edição de um preset (`on_rotate()`).
- Botão do encoder: Confirma a opção selecionada ou executa uma operação (`on_button()`)

A função `screen_count()` determina quantas opções selecionáveis existem em cada tela. O cursor retorna ao início quando chega ao final das opções disponíveis, e vice-versa.

##  Atualização do display
A função `draw()` é responsável por desenhar a tela atual no display. Uma variável de controle chamada `dirty` indica se o display precisa ser atualizado. Sempre que o estado do menu ou as informações exibidas são modificados, `dirty` recebe o valor 1. Em seguida, o display é atualizado por `menu_run()`.