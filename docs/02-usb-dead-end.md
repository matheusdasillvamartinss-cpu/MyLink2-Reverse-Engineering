# 02 — USB: por que não serve para extração

## Testes feitos

1. **PC por USB-C na tomada do console** → o notebook só **recebe carga**, não há troca de dados.
2. Causa: tanto o PC quanto a central são **host USB**. Dois hosts ligados um no outro não se enxergam — só passa energia. Nenhum cabo comum resolve isso.

## A porta de trás é a mesma porta da frente

![usb cn17001](../images/07-usb-cn17001.jpg)
![conectores traseiros](../images/06-rear-connectors.jpg)

- Atrás da unidade há um **mini-USB (CN17001)**.
- Um cabo flat interno liga esse mini-USB à **tomada do console** (onde entra o pendrive).
- Está escrito **`CN17001`** nos dois lados do flat → **é o mesmo barramento**.

Ou seja: a tomada do console e o conector de trás são as duas pontas do mesmo fio. Ligar no de trás dá o mesmo resultado.

## Conclusão

- Pela USB **não se extrai firmware**. Ela é uma porta **host** para pendrive de mídia/atualização.
- O pendrive de atualização é consumido pelo **cérebro** (módulo de rádio), não por esta tela.
- ⚠️ Não ligar um cabo mini-USB → USB-A comum do PC direto na unidade energizada: ficam duas fontes de 5 V uma contra a outra. Sem ganho, só risco.
