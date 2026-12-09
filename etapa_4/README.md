# Etapa 4

Na etapa 4, objetiva-se:
- Modelar e imprimir case 3D;
- Aperfeiçoar interface para usuário;
- Calibrar ponto de operação;
- Refinar hardware/firmware.

## 1. Protótipo final: Refinamento, consolidação do design e interface humano máquina

## 1.2 Modelo 3D

Como decidido na [etapa 2](../etapa_2/README.md), o case da limpadora foi projetado para impressão 3D. Objetivou-se modelar um case que fosse, ao mesmo tempo, seguro, bonito e prático. O primeiro rascunho conceitual pode ser visto na Figura [].

<div align=center>
<h5>Figura : Rascunho conceitual</h5>
<img src="img/case_conceito.jpeg" width="500">
</div> <br>

**Segurança:** A disposição mostrada no rascunho possibilitou uma modelagem 3D compartimentada, separando majoritariamente as partes críticas de alimentação e controle, da parte que comporta líquidos e da parte de interface humano/máquina.

**Ergonomia e Usabilidade:** Pensando-se na ergonomia e usabilidade, optou-se por empilhar as partes, mantendo a interface a frente, levemente inclinada, possibilitando, assim, que o usuário possa manusear o equipamento ao mesmo tempo que tenha uma vista superior do que está no recipiente.

**Materiais e Acabamentos:** O material x foi usado por fácil acesso através do laboratório LPAE e por simplicidade na prototipagem, podendo ser substituido futuramente por ABS, que é um material resistente ao calor e a água.

**Ferramenta de modelagem 3D:** O [Onshape](https://www.onshape.com/en/) foi escolhido como ferramenta de modelagem devido à sua facilidade de aprendizado, com cursos na própria plataforma, e facilidade de uso por ser uma ferramenta que roda na nuvem, sem necessidade de instalação e processamento local.

## 1.3 Ajustes

Na etapa anterior a transferência de potência do cristal para o recipiente de limpeza não se mostrou muito eficiente, além de indicar a formação de ondas estacionárias. Para contornar esses problemas, foram feitos ajustes em firmware e hardware.

### Hardware

### Recipiente

A mudança mais impactante do projeto foi a troca do recipiente de limpeza para um tamanho menor, mostrado na Figura []. Com a diminuição da carga, o cristal consegue transferir níveis de potência similares à configuração anterior com menos esforço e mais uniformemente. 

<div align=center>
<h5>Figura : Recipientes antigo e novo</h5>
<img src="img/" width="600">
</div> <br>

### Firmware



## 2. Testes e resultados Finais

### Limpeza

<div align=center>
<h5>Figura : Timelapse da limpeza</h5>
<img src="img/" width="300">
</div> <br>

Para comparação, deixamos um objeto similar ao objeto de teste submerso em uma bacia sem excitação mecânica pelo mesmo período de tempo.
As Figuras [] e [] mostram o objeto de teste antes e depois da limpeza, enquanto as Figuras [] e [] mostram o objeto similar que fo apenas deixado de molho.

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Objeto de teste antes</h5>
      <img width="500" src="img/" />
    </td>
    <td align="center">
    <h5>Figura : Objeto de teste depois</h5>
      <img width="500" src="img/" />
    </td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center">
    <h5>Figura : Objeto similar antes</h5>
      <img width="500" src="img/" />
    </td>
    <td align="center">
    <h5>Figura : Objeto similar depois</h5>
      <img width="500" src="img/" />
    </td>
  </tr>
</table>

### Demonstração de alternância de cristais

O design do projeto permite a portabilidade para diferentes cristais, desde que operem dentro dos limites de energia do sistema.
Para demonstração, colocamos o recipiente novo em paralelo com o recipiente antigo, cada um com seu crital, em paralelo. Para selecionar qual recipiente desejamos excitar uma chave seletora é suficiente, demonstrado na Figura [].

<div align=center>
<h5>Figura : Alternância do cristal</h5>
<img src="img/" width="300">
</div> <br>

## Referências (links/datasheets/livros)

