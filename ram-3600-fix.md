# RAM 3600 – PC não ligava (ASRock B550 Steel Legend + Ryzen 7 5800X3D)

## Situação
- Ativou o perfil de RAM 3600 (XMP) e o PC parou de ligar (código de debug `0d`).
- Depois do reset da CMOS, entrou na BIOS (P3.40) com a RAM em 2666.
- 2x16GB (32GB) instalados nos slots A1 e B1.

## Problema encontrado
Com 2 pentes, a ASRock manda usar **A2 e B2** (o 2º e o 4º slot contando a partir da CPU). Em A1/B1 o controlador de memória aguenta menos frequência.

## Passo a passo
1. Desliga, tira da tomada e troca os pentes para **A2 e B2**.
2. Atualiza a BIOS (P3.40 é antiga): baixa a mais recente em asrock.com, página da B550 Steel Legend, e atualiza pelo Instant Flash.
3. Em OC Tweaker:
   - DRAM Frequency: 3600
   - DRAM Voltage: 1.35V
   - VDDG/VDDP: Auto
   - SoC voltage: Auto ou no máximo 1.10V (no 5800X3D não passar de 1.2V)
   - Ou "Load XMP Setting"; se travar de novo, usar o manual acima.
4. Testa a estabilidade com MemTest86 ou TestMem5 por 20-30 min. Se der erro, desce para 3466 ou 3200.

## Se travar de novo (clear CMOS)
- Desliga na fonte e tira da tomada.
- Aperta o botão Clear CMOS do painel traseiro por ~10s (ou tira a pilha por 1-2 min).
- Religa e espera 3-5 min no primeiro boot (treino de memória demora).
- Se necessário, testa com 1 pente só, no slot A2.

## Obs
O 5800X3D rende quase igual em 3200 e 3600, então estabilidade vale mais que frequência.
