# Hardware — componentes identificados

Placa **EAX65470411 MP — BYOM2 SF3 FRONT REV-E3 (2016.12.02, VER1.0)**.
Esta é a placa da **tela/interface** (ver [README](README.md)). Chips grandes de computação (SoC, RAM, flash) **não estão aqui**.

| Ref. na placa | Peça | Função | Como foi confirmado |
|---|---|---|---|
| IC17001 | **Maxim MAX9276A** (GTN/V) | Deserializador de vídeo **GMSL** 3.12 Gbps — recebe vídeo serializado por coax/par trançado e entrega em paralelo pro LCD | Marcação legível no chip + [datasheet](https://www.analog.com/en/products/max9276a.html) |
| IC18093 | **TI TPS651500** (BATG4) | **Bias de LCD** (gera VGH/VGL/AVDD do painel TFT) | Marcação legível no chip |
| ~IC18001 | TI (família TPS611xx, a confirmar) | Provável **driver de backlight** LED | Marcação parcial — **não confirmado** |
| IC15001 | 8 pinos (marcação "00CCOW") | LDO ou EEPROM de configuração (a confirmar) | **Não confirmado** |
| U15001 | Lata metálica | Filtro / oscilador (a confirmar) | **Não confirmado** |
| U18001/U18002/U18003 | Cristais/ressonadores | Clock | Posição no verso |
| CN12001 | FFC grande | Para o **painel LCD** | Posição/roteamento |
| CN15002 | FFC pequeno | Provável **touch** | **Não confirmado** |
| CN17001 | Mini-USB | Passthrough da porta USB do console (pendrive) | Rótulo `CN17001` nos dois lados do flat |
| CN15001 | Header automotivo preto | Chicote principal (alimentação + rede + vídeo GMSL vindo do cérebro) | Posição/roteamento |
| — | Conector GMSL (coax/STP) | Entrada do vídeo serializado do módulo de rádio | Inferido pela presença do MAX9276A |

Códigos de placa / etiquetas: `EAX65470411` (LG), serial de placa `EBR36248701 / 907AZ854625`, material PCB `H2-994V-0 1917`.

> "A confirmar" / "não confirmado" = marcação ilegível na foto ou identificação ainda não cruzada com datasheet. Correções bem-vindas.

## Ausências notáveis (o que **não** há nesta placa)

- Processador de aplicação (SoC) — nenhum BGA grande.
- Memória RAM (DDR).
- Flash de sistema (eMMC / NAND / SPI de boot).

Isso é o que sustenta a conclusão de que **o computador está em outro módulo**.
