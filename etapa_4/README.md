# Etapa 4

Na etapa 4, objetiva-se:
- Modelar e imprimir case 3D;
- Aperfeiçoar interface para usuário;
- Calibrar ponto de operação;
- Refinar hardware/firmware.

## 1. Protótipo final: Refinamento, consolidação do design e interface humano máquina

Como decidido na [etapa 2](../etapa_2/README.md), o case da limpadora foi projetado para impressão 3D. Objetivou-se, em conjunto com os ajustes necessários em hardware e software, modelar um case que fosse, ao mesmo tempo, seguro, bonito e prático. O primeiro rascunho conceitual pode ser visto na Figura 1.

<div align=center>
<h5>Figura 1: Rascunho conceitual</h5>
<img src="img/case_conceito.jpeg" width="500">
</div> <br>

## 1.1 Ajustes

Na etapa anterior a transferência de potência do cristal para o recipiente de limpeza não se mostrou muito eficiente, além de indicar a formação de ondas estacionárias. Para contornar esses problemas, foram feitos ajustes em firmware e hardware.

### Hardware

#### Recipiente

A mudança mais impactante do projeto foi a troca do recipiente de limpeza para um tamanho menor, mostrado na Figura []. Com a diminuição da carga, o cristal consegue transferir níveis de potência similares à configuração anterior com menos esforço e mais uniformemente. 

<div align=center>
<h5>Figura : Recipientes antigo e novo</h5>
<img src="img/recipientes.jpeg" width="600">
</div> <br>

#### Fixação

Outra mudança foi a fixação do cristal na bacia nova. Na bacia antiga foi usada muita resina na mistura, o que deixou uma camada grossa com aspecto de silicone que amortecia grande parte da vibração do piezo. 

Na bacia nova a mistura de resina e endurecedor ficou mais equilibrada, endurecendo rapidamente.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Fixação na bacia antiga</h5>
      <img width="400" src="img/epoxi_old.jpeg" />
    </td>
    <td align="center">
    <h5>Figura : Fixação na bacia nova</h5>
      <img width="400" src="img/epoxi_new.jpeg" />
    </td>
  </tr>
</table>

### Firmware
<div align=center>
<h5>Figura : Recipientes antigo e novo</h5>
<img src="img/diagrama_de_estados.bmp" width="600">
</div> <br>
Nesta etapa o código do display foi integrado com o código do PWM, implementando uma interface de usuário para realizar o controle de frequência e do tempo de limpeza.

O vídeo abaixo mostra a medição no osciloscópio do preset de frequência selecionado, validando o funcionamento:

https://github.com/user-attachments/assets/8c91662c-a500-49dc-9b42-20babfea52e5

O acionamento do circuito ultrassônico é iniciado utilizando o preset de frequência ativo, havendo a possibilidade do usuário selecionar entre duas faixas de frequência já pré-determinadas ou cadastrar uma nova faixa de frequência, podendo ainda deletá-la depois que não houver mais utilidade. O vídeo mostra a saída do microcontrolador que é a entrada do driver. É possível observar a mudança de frequência conforme o usuário configura através da IHM. O vídeo também mostra o sweep da frequência, que serve para mitigar o efeito das ondas estacionárias.

O usuário pode também selecionar o tempo de limpeza por presets.

O vídeo abaixo mostra o usuário adicionando uma faixa de frequência personalizada:

https://github.com/user-attachments/assets/165837b2-61a0-429d-ab3e-1640fb343101

O usuário pode configurar a frequência de ativação do driver e também o range do sweep de frequência, determinando de qual a qual frequência o sweep varia.


Há também a opção "party mode", que toca uma música mostrada no vídeo abaixo. Não há benefícios específicos para a limpeza.

https://github.com/user-attachments/assets/c2726a3e-f8e0-4379-9184-cb52efe86045

## 1.2 Modelo 3D

**Segurança:** A disposição mostrada no rascunho da Figura 1 possibilitou uma modelagem 3D compartimentada, separando majoritariamente as partes críticas de alimentação e controle, da parte que comporta líquidos e da parte de interface humano/máquina.

**Ergonomia e Usabilidade:** Pensando-se na ergonomia e usabilidade, optou-se por empilhar as partes, mantendo a interface a frente, levemente inclinada, possibilitando, assim, que o usuário possa manusear o equipamento ao mesmo tempo que tenha uma vista superior do que está no recipiente.

**Materiais e Acabamentos:** O material PLA foi usado por fácil acesso através do laboratório LPAE e por simplicidade na prototipagem, podendo ser substituido futuramente por ABS, que é um material mais resistente ao calor e a água.

**Ferramenta de modelagem 3D:** O [Onshape](https://www.onshape.com/en/) foi escolhido como ferramenta de modelagem devido à sua facilidade de aprendizado, com cursos na própria plataforma, e facilidade de uso por ser uma ferramenta que roda na nuvem, sem necessidade de instalação e processamento local. O modelo 3D poder ser aberto em modo de visualização interativa clicando [aqui](https://cad.onshape.com/documents/ac79d6f3873018d1fca5b8f2/w/4d895a6011140ff1b14e94cd/e/c3d47eaa963475994c432ad5?renderMode=0&uiState=6b197fd0acb8cc518678c913). 

Veja, nas Figuras [] a [], as vistas de cada parte do modelo.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Vistas - Base da bacia</h5>
      <img width="500" src="img/case_vistas_base_bacia.png" />
    </td>
    <td align="center">
    <h5>Figura : Vistas - Base da fonte/controle</h5>
      <img width="500" src="img/case_vistas_base_fonte.png" />
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Vistas - Base do display</h5>
      <img width="500" src="img/case_vistas_base_display.png" />
    </td>
    <td align="center">
    <h5>Figura : Vistas - Tampa do display</h5>
      <img width="500" src="img/case_vistas_tampa_display.png" />
    </td>
  </tr>
</table>

Na base da bacia, foi previsto um furo para passar a fiação necessária do piezoelétrico para a placa de controle; Na base da fonte e da placa de controle, foi previsto encaixes para a fonte, com plataformas elevadas para parafusar a placa de controle acima da fonte. Além disso, foi previsto um encaixe em T entre a base da fonte com a base do display, e um furo retangular para passar a fiação necessária entre a fonte, placa de controle e o display. Já na tampa do display, foi previsto, também, um encaixe em T com a base do display, além de espaçadores para parafusar o display e o knob.  A seguir, na Figura [],  uma prévia do modelo completo.

<div align=center>
<h5>Figura []: Prévia do modelo 3D</h5>
<img src="img/case_modelo3D.png" width="500">
</div> <br>

**Impressão do case completa**: Veja, da Figura[] a Figura[], imagens da impressão do case e o case completo.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Base da bacia</h5>
      <img width="500" src="img/case_b_recipiente.png" />
    </td>
    <td align="center">
    <h5>Figura : Base e tampa do display - frente</h5>
      <img width="500" src="img/case_bt_display_frente.jpg" />
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Base da fonte/controle</h5>
      <img width="500" src="img/case_b_fonte.jpg" />
    </td>
    <td align="center">
    <h5>Figura : Base e tampa do display - costas</h5>
      <img width="500" src="img/case_bt_display_costas.jpg" />
    </td>
  </tr>
</table>

<div align=center>
<h5>Figura []: Modelo impresso, completo</h5>
<img src="img/case_completo.jpg" width="500">
</div> <br>

## 2. Testes e resultados Finais

### Limpeza

O vídeo abaixo mostra objetos sendo colocados no recipiente de limpeza junto com detergente.

https://github.com/user-attachments/assets/e6bdd680-9543-43b9-8422-0a8935c69666

Para comparação, deixamos objetos similares aos objetos de teste submersos em uma bacia sem excitação mecânica pelo mesmo período de tempo.
A Figura [] mostra um colar de teste após a limpeza, enquanto as Figuras [] e [] mostram os objetos similares que foram apenas deixados de molho em comparação aos objetos que foram submetidos à vibração.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Objeto de teste após limpeza</h5>
      <img width="500" src="img/teste1.jpeg" />
    </td>
    <td align="center">
    <h5>Figura : Comparação entre objetos</h5>
      <img width="500" src="img/teste2.jpeg" />
    </td>
    <td align="center">
    <h5>Figura : Comparação entre objetos</h5>
      <img width="500" src="img/teste3.jpeg" />
    </td>
  </tr>
</table>




