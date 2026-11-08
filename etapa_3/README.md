# Etapa 3

Na etapa 3, objetiva-se:
- Detalhar esquemático/layout da PCB;
- Fabricar a PCB;
- Montar o protótipo;
- Realizar testes;
    - Teste do papel alumínio;
    - Teste de resistência mecânica e de temperatura;
    - Teste de limpeza.


## 1. Projeto dos Blocos

A Figura 1 representa um breve diagrama de blocos do projeto. A cor vermelha representa conexões de potência, enquanto a cor preta representa conexões analógicas/digitais. O esquemático completo pode ser acessado em [hardware/pcb](./hardware/pcb/). 

A explicação detalhada dos blocos encontra-se em [hardware](./hardware/README.md).

<div align=center>
<h5>Figura 1: Breve diagrama de blocos</h5>
<img src="img/diagrama_de_blocos_placa.png" width="600">
</div> <br>


### 1.2 Layout da PCB

#### Descrição

O layout da placa foi feita em duas layers com pĺano de GND, com componentes SMD e THT e com dimensões 85x70 mm. Os arquivos KiCad podem ser acessados em [hardware/pcb](./hardware/pcb).


#### Front Layer

A maior parte dos componentes está situado na front layer.
A placa foi roteada por setores, seguindo o esquemático. As trilhas na entrada e no primário do transformador são mais "gordas" pois há mais corrente, diferente das trilhas do setor do microcontrolador que são finas pois há baixa corrente. Tentamos realizar o roteamento de forma que haja um plano de GND contínuo para garantir um bom caminho de retorno da corrente.

A Figura 2 mostra o layout da front layer enquanto a Figura 3 mostra a visão 3D da placa com marcações dos setores para melhor entendimento.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura 2: Front layer</h5>
      <img width="600" src="img/pcb_front.png" />
    </td>
    <td align="center">
    <h5>Figura 3: Back layer soldada</h5>
      <img width="600" src="img/pcb_3d_3.png" />
    </td>
  </tr>
</table>


#### Back Layer

Na back layer estão os componentes THT como conectores e transformador e alguns componentes SMD como mosfets.

A Figura 4 mostra o layout da back layer enquanto a Figura 5 mostra a visão 3D da placa com marcações dos setores para melhor entendimento.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura 4: Back layer</h5>
      <img width="600" src="img/pcb_back.png" />
    </td>
    <td align="center">
    <h5>Figura 5: Back layer 3D</h5>
      <img width="600" src="img/pcb_3d_4.png" />
    </td>
  </tr>
</table>

#### Layers Sobrepostas

A Figura 6 mostra ambas as layers sobrepostas para visualização completa.

<div align=center>
<h5>Figura 6: Layers sobrepostas</h5>
<img src="img/pcb_all.png" width="600">
</div> <br>


### 1.3 Fabricação da PCB

#### Método de Fabricação

A placa foi primeiro cortada e perfurada com uma CNC e a tranferência do padrão foi feita usando a técnica de litografia UV com uma impressora de resina. Depois, foi corroída com percloreto de ferro e finalizada com banho de prata. Os arquivos gerber podem ser acessados em [hardware/pcb](./hardware/pcb).

Fo utilizado o [UVTools](https://github.com/sn4k3/UVTools) para converter os arquivos para impressoras 3D de resina

#### Resultado

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura 7: Front layer</h5>
      <img width="500" src="img/pcb1.png" />
    </td>
    <td align="center">
    <h5>Figura 8: Front layer soldada</h5>
      <img width="500" src="img/pcb_front_solder.jpeg" />
    </td>
  </tr>
</table>


<table align="center">
  <tr>
    <td align="center">
    <h5>Figura 9: Back layer</h5>
      <img width="500" src="img/pcb2.png" />
    </td>
    <td align="center">
    <h5>Figura 10: Back layer soldada</h5>
      <img width="500" src="img/pcb_back_solder.jpeg" />
    </td>
  </tr>
</table>

Posteriormente o transformador foi fabricado e soldado na placa, como mostrado na Figura 11. Os cálculos do transformador serão desenvolvidos no tópico 1.4.

<div align=center>
<h5>Figura 11: Placa com transformador</h5>
<img src="img/pcb_trafo.jpeg" width="500">
</div> <br>


---

### 1.4 Fabricação do Transformador

#### 1.4.1 Especificações de Projeto 

**Potência de trabalho:**

A razão potência-tanque usual é de $8$ a $15W/L$, sendo a potência do piezo $35W$ e o volume do recipiente $1,3L$. Assim, a **faixa de potência de trabalho** é de $10,4$ a $19,5W$.  

Com o intuito de trabalharmos com folga e ter a oportunidade de testar os limites da limpadora, optou-se por superdimensionar a especificaçãp de potência($30W$), deixando para controlar o limite desejado via software. 

O cálculo da relação de espiras é dado na **Figura 12**.
> Obs: A resistência de ressônancia do pizoelétrico mudou para $324 \Omega$ com a bacia acoplada. 

<div align=center>
<h5>Figura 12: Cálculo da relação de espiras</h5>
<img src="img/relacao_espiras.png" width="600">
</div> <br>
 

**Parâmetros de segurança:**

A profundidade pelicular $\delta$ é dada por

$$
\delta = \sqrt{\frac{\rho}{\pi f \mu}}
$$

Onde:
- $\delta$ = Profundidade pelicular ($m$)
- $\rho$ = Resistividade do material ($\Omega \cdot m$)
- $f$ = Frequência ($Hz$)
- $\mu = \mu_0 \mu_r =$ Permeabilidade magnética absoluta ($H/m$)

A aproximação prática é:

$$
\delta_{Cu} \approx \frac{75}{\sqrt{f}} \quad [\text{mm}]
$$ 

<br>

Assim, os **parâmetros de segurança** são:

- Profundidade pelicular para o pior caso($100kHz$): $\delta \approx 0,2372mm$;
- Densidade de corrente segura: $J \geq 3 \, \text{A/mm}^2$ 

<br>

**Parâmetros e caracterização do núcleo:**

O núcleo ETD (formato "E" duplo, com cilindro central) foi obtido de um transformador da série ERL35, com as seguintes características disponíveis via datasheet.  

Área da Seção Transversal Efetiva ($A_e$) e Área da Janela do Carretel ($A_w$), conforme a **Figura 13**:  

<div align=center>
<h5>Figura 13 - Diâmetro do núcleo</h5>
<img src="img/nucleo_dim.png" width="600">
</div> 

$$A_e = 107mm^2 $$
$$
A_w = l \cdot h = 27,2 \cdot 5,69 = 154,8 mm^2
$$

Onde $A_e$ define o fluxo magnético máximo antes da saturação, enquanto que $A_w$, a área útil para o enrolamento do cobre.

Algumas especificações referentes ao núcleo são obtidas de forma empírica: 

Fator de indutância $A_L$:

<br>

Através da equação genérica da indutância:

$$
L = \frac{\mu_0 \mu_r N^2 A_e}{l_e} = \left(\frac{\mu_0 \mu_r A_e}{l_e}\right)N^2
$$

$$
A_L = \frac{L}{N^2} = \frac{\mu_0 \mu_r A_e}{l_e}
$$

Onde:
- $A_L$ = fator de indutância $[\mu H/espiras^2]$(*dependente apenas das características do núcleo*);
- $\mu_0$ = permeabilidade do vácuo;
- $\mu_r$ = permeabilidade relativa;
- $N$ = espiras;
- $A_e$ = área efetiva da seção transversal;
- $l_e$ = comprimento efetivo do caminho magnético;
- $L$ = indutância característica da bobina.

$A_L$ pode ser inferida empíricamente através de uma ponte LCR. A equação obtida anteriormente ainda é importante para cálculos futuros.

<br>

Conhecendo o número de espiras é possível encontrar $A_L$ medindo o valor da indutância pela ponte LCR, conforme figura abaixo:

<div align=center>
<h5>Figura 14 - Medição de L através da ponte LCR</h5>
<img src="img/ponte_lcr.jpeg" width="300">
</div> <br><br>

Portanto:
$$
A_L = \frac{2,115m \,H}{34^2} = 0,46\mu \,H/espiras^2
$$

> Obs: Todos os parâmetros obtidos são especificações de projeto necessárias para o dimensionamento do trafo.

#### 1.4.2 Dimensionamento da Bitola dos Cabos

Levando em consideração as especificações anteriores, obteve-se os parâmetros de bitola para o primário e secundário, conforme a **Figura 15** abaixo.

<div align=center>
<h5>Figura 15: Dimensionamento de bitola e número de cabos</h5>
<img src="img/trafo_dim_bitola.png" width="500">
</div> <br>

Onde:
- $D_{máx}$: regra prática de dimensionamento para o diâmetro de bitola;
- AWG: pdrão de medida da indústria;
- $fios$: número de fios bifilares, obtidos através da relação entre a área do condutor que respeita o parâmetro de segurança $J$ e a área do condutor que respeita o parâmetro de segurança $D_{máx}$; 

Por margem de segurança, escolheu-se usar $fios_{pri}=4$ e $fios_{sec}=1$.

#### 1.4.4 Dimensionamento do número de Espiras

**Primário**:  
O número de espiras do primário é obtido pela lei de Faraday para uma onda quadrada:

$$
N_{pri} = \frac{V_{pri}t_{on}}{4B_{max}A_e}
$$

Onde:
- $V_{pri}$: Tensão RMS de um dos enrolamentos do primário;
- $t_{on}$: tempo de conduçãodo enrolamento;
- $B_{máx}$: Fluxo magnético máximo no núcleo.

**Secundário:**  
Pela relação de transformação do conversor push-pull:

$$
\frac{V_{sec}}{V_{pri}} = 2 \, \frac{N_{sec}}{N_{pri}}D
$$

$$
N_{sec} = \frac{1}{2} \left( \frac{V_{sec}}{V_{pri}} \right) \left( \frac{N_{pri}}{D} \right)
$$

Onde:
- $D$: Duty cycle do PWM.

A partir das equações acima, chuta-se um vetor de números de espiras do primário, calcula-se os outros valores a partir deste e constrói-se uma tabela, conforme a **Figura 16** e **Figura 17** abaixo. Observe que $D=0,5$ é escohido por se tratar do pior caso. 

<div align=center>
<h5>Figura 16: Dimensionamento de espiras no primário e secundário</h5>
<img src="img/trafo_dim_laco.png" width="500">
</div> <br>

<div align=center>
<h5>Figura 17: Dimensionamento de espiras no primário e secundário - tabela</h5>
<img src="img/trafo_dim_tabela.png" width="700">
</div> <br>

Analisa-se os valores e se escolhe um número de espiras para o primário e secundário. Observando a tabela da **Figura 17**, optou-se por fabricar o trafo para $N_{pri}=7$ e $N_{sec}=29$.

> Obs: Os cálculos foram feitos através do software Smath, e o arquivo de cálculo pode ser acessado na pasta [etapa_3/hardware/trafo](/etapa_3/hardware/trafo/simulacao/).


#### 1.4.5 Verificação da Área de Cobre

Como o núcleo é muito grande(superdimensionado), não teve necessidade da verificação da área ocupada pelo cobre

#### 1.4.6 Simulação

Para verificação dos cálculos, simulou-se um trafo em uma configuração parecida com a de aplicação, levando em conta o modelo spice dos MOSFETS e do driver de corrente. Os arquivos de simulação podem ser acessados na pasta [etapa_3/hardware/trafo](/etapa_3/hardware/trafo/simulacao/). 
> Obs: O único modelo spice encontrado para o driver, na verdade, é um modelo Pspice, sendo incompatível com o LTspice. Assim sendo, o arquivo foi convertido de Pspice para LTspice, utilizando-se de IA.

A simulação é descrita na **Figura 17** e **Figura 18**.

<div align=center>
<h5>Figura 18: Esquema elétrico</h5>
<img src="img/trafo_sim_sch.png" width="700">
</div> <br>

<div align=center>
<h5>Figura 19: Simulação no tempo</h5>
<img src="img/trafo_sim_grafico.png" width="700">
</div> <br>

Os gráficos mostram o que se esperava: $V(o)_{RMS}/V(a,b) \approx 3,67$ é apróximo da relação de espiras(4,1) calculada, desconsidarando-se os surtos em $V(a,b)$. Além disso, os surtos em $V(a,b)$ surgem devido ao corte de $V(ga)$, o PWM no gate do MOSFET A. Como o MOSFET deixa de conduzir e o indutor tende a manter a corrente, surge as tensões de pico vistas.

#### 1.4.7 Construção

A construção se deu, basicamente, com 4 fios trançados para o primário, e 1 no secundário, sendo o secundário enrolado sobre o primário, da forma mais homogênea possível.

---

## 2 Testes e Ajustes

### Bucks e LDO

Primeiro verificamos se a conversão de energia estava estável. Podemos ver que as tensões estão corretas e estáveis o suficiente pela medida "Avg" na parte inferior das Figuras 20, 21, e 22.

A Figura 23 mostra o setup de teste com uma fonte de bancada gerando a tensão de entrada de 24V.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura 20: Buck 12V</h5>
      <img width="400" src="img/buck5v.png" />
    </td>
    <td align="center">
    <h5>Figura 21: Buck 5V</h5>
      <img width="400" src="img/buck12v.png" />
    </td>
    <td align="center">
    <h5>Figura 22: LDO</h5>
      <img width="400" src="img/ldo.png" />
    </td>
  </tr>
</table>

<div align=center>
<h5>Figura 23: Tensão de entrada</h5>
<img src="img/test_setup.jpeg" width="600">
</div> <br>

### PWM

O PWM foi configurado conforme na CubeMX da seguinte forma:
- Center Aligned mode 1
- Asymmetric PWM mode 1
- CH1 polarity: HIGH
- CH2 polarity: LOW

A representação gráfica da configuração e o resultado estão apresentados respectivamente nas Figuras 24 e 25.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura 24: PWM</h5>
      <img width="500" src="img/pwm.png" />
    </td>
    <td align="center">
    <h5>Figura 25: Entrada do driver</h5>
      <img width="600" src="img/driver_in.png" />
    </td>
  </tr>
</table>

### Transformador

Uma tensão de 12V foi colocada no primário para verificar a tensão de saída. Com 24V, o esperado é que a saída estivesse em torno de 316V pico-a-pico.

Este valor estava sendo alcançado já com 12V conforme mostra a Figura 26, indicando uma amplificação maior do que a esperada, portanto será necessário reduzir o número de voltas no secundário.

<div align=center>
<h5>Figura 26: Tensão de saida</h5>
<img src="img/tensao_saida.gif" width="300">
</div> <br>

### Teste de Resistência Mecânica e Temperatura

O primeiro teste foi feito com uma média de 16W (16V/1A). O duty cycle estava configurado em 45%, mas os mosfets ultrapassaram 50ºC em aproximadamente 2 minutos, indicando que havia mais corrente reativa do que o esperado no primário.


Um mosfet apresenta um aumento de temperatura maior e mais rápido que outro, o que indica um possível desbalanço no núcleo do transformador. A Figura 27 mostra a tensão em ambas as bobinas do primário sobrepostas para verificar a simetria.

<div align=center>
<h5>Figura 27: Simetria do núcleo</h5>
<img src="img/simetria.png" width="600">
</div> <br>

Pra mitigar isso, diminuímos o duty cycle progressivamente até chegar em 25%, onde a temperatura estabilizou bem em 50ºC com operação contínua, entregando 20W (20V/1A).


### Teste do Papel Alumínio

Alguns testes foram conduzidos com o papel alumínio para verificar a homogeneidade das ondas ultrassônicas. Se o papel alumínio apresentar uma textura rugosa uniforme, marcada por pequenos pontos, rugas e pequenos furos ou rasgos distribuídos por toda a área submersa então a energia está sendo transferida de forma homogênea. Nos testes conduzidos, o papel não apresentou mudanças muito perceptíveis.

### Teste de Limpeza

<<<<<<< Updated upstream
Definição de material para teste de limpeza
Usamos alguns itens simples para testes: Papel alumínio, caneta em plástico e um brinco sujo. Para a eficiência total do projeto precisamos usar produtos de limpeza adequados. Existem linhas de produtos de limpeza especificamente para limpadores ultrassônicos. Pesquisamos alguns produtos e concluímos que os produtos de limpeza são fundamentais para o melhor aproveitamento do limpador ultrassônico, pois só com água não é possível ter muitos resultados.

Os testes preliminares foram realizados com uma frequência fixa. Neste modo, era perceptível que ondas estacionárias estavam se formando pelo padrão no fundo da bacia e pela presença de minibolhas que permaneciam presas na mesma área, como mostrado respectivamente nas Figuras 20 e 21 (centro da imagem).
=======
Os testes preliminares foram realizados com uma frequência fixa. Neste modo, era perceptível que ondas estacionárias estavam se formando pelo padrão no fundo da bacia e pela presença de minibolhas que permaneciam presas na mesma área, como mostrado respectivamente nas Figuras 28 e 29 (centro da imagem).
>>>>>>> Stashed changes

<div align=center>
<h5>Figura 28: Ondas estacionárias</h5>
<img src="img/onda_estacionaria.png" width="500">
</div> <br>

<div align=center>
<h5>Figura 29: Minibolha presa</h5>
<img src="img/bolha_parada.gif" width="300">
</div> <br>

Para dispersar essas bolhas estacionárias, foi realizado um sweep de frequência, o que se mostrou eficaz conforme mostrado na Figura 30, onde há uma bolha no centro da imagem que se junta com outra e segue para a superfície.

O código para o teste pode ser acessado em [software](./software/main.c)

<div align=center>
<h5>Figura 30: Minibolha sendo dispersada</h5>
<img src="img/bolha_indo_embora.gif" width="300">
</div> <br>

A Figura 31 mostra bolhas se formando ao redor do objeto solto no recipiente.

<div align=center>
<h5>Figura 31: Bolhas na superfície do objeto</h5>
<img src="img/bolhas.gif" width="300">
</div> <br>


No entanto, após aproximadamente 20 minutos com o projeto energizado, os objetos dentro do recipiente não apresentaram diferenças significativas. Como os testes foram realizados apenas com água, é preciso testar novamente com produtos de limpeza diferentes e com um volume menor de líquido.

---


## Referências (links/datasheets/livros)


- [Push Pull Switching Transformer Design](https://cettechnology.com/push-pull-switching-transformer-design/)
- Projeto de Transformadores para Alta Frequênciapara Alta Frequência (Prof. Joabel Moia)
- Sinais Senoidais - Tensão e Corrente Alternadas (Prof. Mussoi)
- [YUNYISONIC: High-Frequency Ultrasonic Cleaning in the Lab](https://www.yunyisonic.com/high-frequency-ultrasonic-cleaning-in-the-lab-when-and-why-it-matters/?srsltid=AfmBOopkQFBerbvCK0ieflRaHmwUs67991eDK0i3NRQh7iqhvNpcaU_K)
- [UVTools](https://github.com/sn4k3/UVTools)


