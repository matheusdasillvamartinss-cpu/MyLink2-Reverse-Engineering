# 04 — Próximos passos (plano de extração)

O alvo **não é a placa da tela** (EAX65470411). É o **módulo de rádio separado** — onde estão SoC, memória e flash com o firmware QNX.

## Passo 0 — confirmar a arquitetura
- Verificar se, dentro da caixa do painel, havia **só a placa da tela + o LCD** (então o cérebro é 100% um módulo à parte) ou se há uma **2ª placa** sob o LCD.
- Localizar o **módulo de rádio** no carro (candidatos: atrás do console central, sob o painel). Fotografar os chips grandes dele (SoC + flash).

## Caminhos de extração (menos → mais invasivo)

1. **Pacote de atualização por pendrive**
   - Achar o pacote oficial do P/N **42578317** / SW **IP35.2.7 (1.35.2.23)**.
   - Vantagem: não abre nada. Desvantagem: updates GM costumam ser **assinados/criptografados** (imagens QNX), então pode não dar o conteúdo "cru".

2. **Console serial (UART)** no módulo de rádio
   - Achar os pontos de debug. Dá console do sistema no boot, se não estiver bloqueado.
   - Referência de comunidade: projetos de *unlock* de MyLink e de head units QNX (Subaru/GM) foram por aí quando o update assinado fechou.

3. **Leitura direta da flash** (eMMC / NAND / SPI) na bancada
   - Backup completo e real. Risco de solda.

## Riscos / regras
- Nada é gravado sem **backup antes**.
- Central automotiva pode inutilizar (brick). Testes de leitura primeiro.
- Religar **todos** os conectores antes de energizar; não ligar a chave com a unidade pela metade.

## Pedidos à comunidade
- Fotos do **módulo de rádio separado** desta plataforma (BYOM2 / LC7S, Onix/Prisma).
- Pinagem do header principal (CN15001) e identificação da linha **GMSL** e da **rede do carro**.
- Qualquer pacote de atualização oficial do P/N 42578317.
