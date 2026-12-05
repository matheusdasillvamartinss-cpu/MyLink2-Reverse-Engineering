# MyLink2 Reverse Engineering

Engenharia reversa (documentação aberta) da central multimídia **Chevrolet MyLink 2** usada no **Onix / Prisma** brasileiros — a unidade fabricada pela **LG, modelo LC7S**.

O objetivo é **mapear o hardware e o software** dessa multimídia: descobrir onde ficam os arquivos originais / firmware, como ela se comunica com o carro, e o que dá para fazer com ela (backup, restauração, desbloqueio de funções). Tudo feito sobre **a minha própria unidade**, com propósito de pesquisa e documentação.

> ⚠️ **Status:** pesquisa em andamento. Nada aqui foi gravado/modificado na unidade — por enquanto é só **identificação e mapeamento**. Pode haver erro; correções são bem-vindas.

---

## A unidade

| Campo | Valor |
|---|---|
| Fabricante | **LG Electronics** (Manaus, Brasil) |
| Modelo LG | **LC7S** |
| GM Part Number | **42578317** |
| SW P/N | 42554630.AJ |
| End Model P/N | 42673760.AA |
| Chassi / projeto | **BYOM2 SF3 MONITOR** |
| Placa | **EAX65470411 (BYOM2 SF3 FRONT REV-E3, 2016.12.02)** |
| HW version | E4 |
| **SW version** | **IP35.2.7 (1.35.2.23)** |
| **IPL version** | **1.0.0.0** |
| S/N | 907061276 |
| Veículo (build code) | MNON.ABRKK05 |
| Data congelamento SW | 15/09/2017 |
| Data fabricação HW | 01/08/2019 |

Como ler essas telas de rastreabilidade/versão no carro está em [`docs/01-identificacao.md`](docs/01-identificacao.md).

---

## Descoberta principal: a caixa do painel é **só a tela**

A conclusão mais importante até agora:

> **A unidade que fica no painel (LC7S / "MONITOR") NÃO é o computador. É a tela + interface.
> O cérebro do MyLink (processador, memória e firmware QNX) está em um MÓDULO DE RÁDIO SEPARADO, em outro ponto do carro.**

### Por que

Abrindo a caixa, a placa **EAX65470411 (BYOM2 SF3 FRONT)** tem:

- **IC17001 = Maxim MAX9276A** → **deserializador de vídeo GMSL**. Ele *recebe* a imagem já serializada, vinda por cabo de outro módulo. ([datasheet](https://www.analog.com/en/products/max9276a.html))
- **IC18093 = TI TPS651500** → chip de **bias de LCD** (tensões do painel). Só existe para acender tela.
- Driver de **backlight** (LED da tela).
- Conector **FFC grande (CN12001)** → vai para o vidro do LCD. **FFC pequeno (CN15002)** → touch.
- **CN17001** → o mini-USB (a porta do pendrive do console — ver abaixo).

E **não tem**:

- ❌ processador de aplicação (nenhum BGA grande);
- ❌ memória RAM (DDR);
- ❌ flash de sistema (eMMC/NAND).

O verso da placa confirma: só **pontos de teste** (TPxxxx) e pads, sem o *ball-out* denso que uma flash ou um SoC deixariam.

A presença de um **deserializador GMSL** é a prova: alguém, em outro lugar, está **serializando e enviando o vídeo** para esta tela. Esse "alguém" é o módulo que tem o cérebro.

Detalhes componente por componente em [`docs/03-placa-eax65470411.md`](docs/03-placa-eax65470411.md).

---

## Arquitetura (modelo atual)

```
        [ MÓDULO DE RÁDIO / CÉREBRO ]                  [ TELA no painel — LC7S / EAX65470411 ]
        (em outro ponto do carro)                      (esta caixa)
     ┌─────────────────────────────┐                ┌────────────────────────────────────┐
     │  SoC (QNX) + RAM + FLASH     │  vídeo GMSL    │  MAX9276A (deserializa) ─► LCD      │
     │  tuner / amplificador        │ ─────cabo────► │  TPS651500 (bias LCD) + backlight  │
     │  USB host  ◄─── pendrive ────┼── (CN17001) ───┤  touch ─► (volta pro cérebro)      │
     │  rede do carro (CAN/GMLAN)   │                │                                     │
     └──────────────┬──────────────┘                └────────────────────────────────────┘
                    │ CAN
        ┌───────────┴───────────────┐
        │  BCM (gateway) ◄─► ECM, ABS, painel ...   (dados de motor: giro, temp, velocidade)
        └───────────────────────────┘
```

- **Dados do veículo** (giro, temperatura, velocidade) **não** nascem no MyLink. Eles vêm da central do motor / BCM pela rede do carro (CAN). A multimídia só **mostra**.
- O **BCM** é o gateway entre a rede rápida (ECM/ABS/BCM) e a rede lenta de conforto (multimídia/painel). *(baseado na arquitetura GM da época; ainda não medido nesta unidade.)*

---

## USB: beco sem saída para extração

A central tem uma tomada USB no console (entra pendrive). Testes feitos:

- Ligar um PC por USB → só carrega, **não troca dados**. Normal: as duas pontas são **host** (PC e central), host-com-host não se enxerga.
- A tomada do console e o **mini-USB CN17001** atrás da unidade são **a mesma porta** (o flat de dentro liga uma na outra; está escrito `CN17001` nos dois lados).
- Portanto, **pela USB não se extrai nada**. Ela serve para pendrive de mídia/atualização, que é consumido pelo cérebro — não vira "disco".

Mais em [`docs/02-usb-dead-end.md`](docs/02-usb-dead-end.md).

---

## Caminhos para extrair o firmware (a fazer)

O alvo **não é esta placa** — é o **módulo de rádio separado**. Ainda não localizado/aberto. Opções, do menos ao mais invasivo:

1. **Pacote de atualização por pendrive** — achar o pacote oficial do P/N **42578317** / SW **IP35.2.7**. Sem abrir nada.
2. **Confirmar a arquitetura** — localizar o módulo de rádio no carro; fotografar os chips grandes dele (SoC + flash).
3. **Console serial (UART)** no módulo de rádio — achar os pontos de debug.
4. **Leitura direta da flash** (eMMC/NAND/SPI) na bancada.

Plano detalhado em [`docs/04-proximos-passos.md`](docs/04-proximos-passos.md).

---

## Índice

- [`docs/01-identificacao.md`](docs/01-identificacao.md) — telas de engenharia, números e etiquetas
- [`docs/02-usb-dead-end.md`](docs/02-usb-dead-end.md) — por que a USB não serve
- [`docs/03-placa-eax65470411.md`](docs/03-placa-eax65470411.md) — a placa da tela, chip por chip
- [`docs/04-proximos-passos.md`](docs/04-proximos-passos.md) — plano de extração
- [`HARDWARE.md`](HARDWARE.md) — tabela de componentes identificados
- [`images/`](images/) — fotos da unidade e da placa

---

## Aviso / escopo

Pesquisa feita na **própria unidade do autor**, para fins de **documentação, backup e aprendizado**. Mexer em central automotiva tem risco de inutilizar o módulo; nada aqui é recomendação para fazer no seu carro. Use por sua conta e risco.

Contribuições, correções e fotos de outras unidades (principalmente do **módulo de rádio separado**) são bem-vindas via *issues* / *pull requests*.
