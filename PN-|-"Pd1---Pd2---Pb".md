
<p align="justify">Essa página tem como objetivo de compreender por que a estatística Pn/Ps difere, em todas as análises anteriores, fortemente da estátistica Pd1/Pneu <p>

**Uso de PN ou " Pd1 + Pd2 + Pb"**
<p align="justify">A Polyphen classifica os SNPs PN em Pd1, Pd2 e Pb. Assim a estatística PN/PS deveria apresentar os mesmos resultados de (Pd1+ Pd2 + Pb)/PS. Comparamos essas duas estatísticas para 2000 re-amostragem por genes controladas por MAF.<p>



<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/total/teste_pnps/sem_filtro.png)
<div align="center"><sub>Fig.1 Estatísticas PN/PS e PN_Poly/PS, sendo PN_Poly definida como a soma de Pd1, Pd2 e Pb divididas po PS. As estatísticas são comparadas com 2000 re-amostragens por genes controlados pelo MAF<sub></div>


<br/>
<p align="justify">É importante entender que nem todos os SNPs anotados são classificados pelo Polyphen. Na comparação anterior os SNPs do grupo "positivo" passaram por um filtro que retirava genes com poucos SNPs anotados pelo Polyphen. O controle não passou por essa filtragem. Então podemos concluir que esse artefato metodológico estária influenciando na diferença entre as estatísticas. Para ter uma medida mensurável desse artefato podemos somar as variáveis anotadas pelo Polyphen e compara-las com o PN, se a diferença for pequena, as estatísticas PN/PS  e PN_Poly deveriam apresentar os mesmos resultados.<p>


<br/>
**Comparação entre PN e " Pd1 + Pd2 + Pb" sem filtro de anotação**

|               | **PN** | **Pd1 + Pd2 + Pb** | **Diferença** |**Proporção** |
|:-------------:|:-------:|:--------:| :--------:| :--------:|
|**Positive**   | 405     | 405      | 0      |0      |
|**Control**    | 132552   | 125187   | 7365   |0.0555631   |


<p align="justify">A estratégia para comparar essas duas estatísticas sem esse viés foi trabalhar apenas com os genes com alta sobreposição entre PN e anotações do Polyphen. Para isso, retiramos do controle (assim como já se havia feito no grupo "positivo") os genes que apresentavam poucos SNPs classificados pelo Polyphen e repetimos as análises.<p>


<br/>
**Comparação entre PN e " Pd1 + Pd2 + Pb" com filtro de anotação**

|               | **PN** | **Pd1 + Pd2 + Pb** | **Diferença** |**Proporção** |
|:-------------:|:-------:|:--------:| :--------:| :--------:|
|**Positive**   | 405     | 405      | 0      |0      |
|**Control**    | 115042   | 115036   | 6   |5.215487e-05 ~ 0   |

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/total/teste_pnps/comfiltro.png)
<div align="center"><sub>Fig.2 Estatísticas PN/PS e PN_Poly/PS, sendo PN_Poly definida como a soma de Pd1, Pd2 e Pb divididas po PS. As estatísticas são comparadas com 2000 re-amostragens por genes controlados pelo MAF. Os genes escolhidos para essa análise apresentam alta correlação entre PN e (Pd1+Pd2+Pb) <sub></div>

<br/>
**Conclusão Parcial**
<br/>
Assim, podemos concluir:
- Independente da interpretação da comparação entre PN/PS e PN_Poly/PS, se deve utilizar o filtro para anotação do Polyphen e assim PN como a soma de Pd1, Pd2 e Pb. Mesmo com a perda de SNPs do controle (17510), não faz sentido utilizar um método para o grupo positivo e outro para o grupo controle. 
- O projeto "Peri" não tem passado seu controle sob esse filtro.
- Como esperado, após a retirada dos genes com SNPs pouco anotados pelo Polyphen, os violin plot de PN/PS e PN_Poly/PS são muito semelhantes. 
- Ainda temos grande diferença entre Pdel/Pneu e PN/PS. Porém agora PN/PS não é significantemente diferente da distribuição do genoma, porém, o fato de apontarem para sentidos opostos requer explciação. 
 



|GeneName   | n_snp| ps| pn| pb| pd2| pd1|
|:----------|-----:|--:|--:|--:|---:|---:|
|CDC42BPG   |    50| 24| 26| 15|   6|   4|
|NAV2       |    55| 26| 29| 12|   1|  15|
|NAV2       |    86| 48| 38| 17|   1|  19|
|CXCL2      |     1|  0|  1|  1|   0|   0|
|AC006372.1 |     1|  0|  1|  0|   1|   0|
|AC006372.1 |     1|  0|  1|  0|   1|   0|
|PDE7B      |     2|  0|  2|  2|   0|   0|
|SLC24A5    |     2|  1|  1|  1|   0|   0|
|FAM71E1    |     2|  1|  1|  0|   0|   1|
|MIF4GD     |     3|  0|  3|  1|   2|   0|
|ERMN       |     3|  0|  3|  2|   1|   0|
|FAM71E1    |     3|  0|  3|  2|   1|   0|
|JOSD2      |     3|  0|  3|  3|   0|   0|
|ERMN       |     3|  1|  2|  0|   1|   1|
|KLF3       |     3|  2|  1|  1|   0|   0|
|CXCL2      |     3|  1|  2|  2|   0|   0|
|CXCL2      |     4|  1|  3|  2|   1|   0|
|C19orf81   |     4|  0|  4|  3|   0|   1|
|C19orf81   |     4|  3|  1|  1|   0|   0|
|TPRG1      |     4|  1|  3|  1|   2|   0|
|EHD1       |     4|  3|  1|  1|   0|   0|
|MIF4GD     |     4|  0|  4|  2|   2|   0|
|CXCL2      |     4|  2|  2|  2|   0|   0|
|AC006372.1 |     4|  0|  4|  0|   4|   0|
|JOSD2      |     4|  1|  3|  1|   1|   1|
|KLF3       |     5|  3|  2|  2|   0|   0|
|LPAR6      |     5|  1|  4|  3|   1|   0|
|AVEN       |     5|  2|  3|  0|   0|   3|
|LPAR6      |     5|  1|  4|  1|   0|   3|
|CHRM5      |     5|  4|  1|  0|   0|   1|
|ERMN       |     5|  1|  4|  3|   0|   1|
|TPRG1      |     5|  1|  4|  4|   0|   0|
|LPAR6      |     5|  1|  4|  3|   0|   1|
|MRPS7      |     5|  0|  5|  3|   1|   1|
|TPRG1      |     6|  2|  4|  2|   1|   1|
|AC006372.1 |     6|  2|  4|  1|   2|   1|
|JOSD2      |     6|  4|  2|  1|   1|   0|
|PDE7B      |     6|  3|  3|  2|   0|   1|
|ATP6V1H    |     6|  1|  5|  4|   0|   1|
|SLC25A19   |     6|  3|  3|  2|   0|   1|
|CD226      |     6|  2|  4|  3|   0|   1|
|FAM71E1    |     6|  3|  3|  1|   2|   0|
|C19orf81   |     6|  0|  6|  4|   0|   2|
|AVEN       |     6|  1|  5|  2|   0|   3|
|MIF4GD     |     6|  2|  4|  2|   2|   0|
|RASGRP2    |     7|  4|  3|  2|   1|   0|
|MIF4GD     |     7|  2|  5|  1|   2|   2|
|ATP1A1     |     7|  5|  2|  2|   0|   0|
|MTHFD2L    |     7|  4|  3|  1|   1|   1|
|RCBTB2     |     7|  4|  3|  2|   1|   0|
|AVEN       |     7|  4|  3|  1|   0|   2|
|MRPS7      |     7|  1|  6|  2|   2|   2|
|MEN1       |     7|  5|  2|  2|   0|   0|
|CHRM5      |     7|  5|  2|  2|   0|   0|
|C19orf81   |     7|  0|  7|  4|   0|   3|
|TPRG1      |     8|  2|  6|  3|   1|   2|
|KLF3       |     8|  4|  4|  3|   0|   1|
|MRPS7      |     8|  2|  6|  4|   1|   1|
|SLC25A19   |     8|  4|  4|  3|   0|   1|
|TTC38      |     8|  5|  3|  1|   1|   1|
|FOXP1      |     8|  4|  4|  1|   1|   2|
|SYT3       |     8|  6|  2|  1|   1|   0|
|KLF3       |     8|  6|  2|  2|   0|   0|
|MTHFD2L    |     8|  3|  5|  1|   3|   1|
|ATP6V1H    |     8|  3|  5|  4|   1|   0|
|SLC24A5    |     8|  2|  6|  6|   0|   0|
|TRMU       |     8|  4|  4|  2|   1|   1|
|ERMN       |     9|  2|  7|  5|   2|   0|
|ATP6V1H    |     9|  7|  2|  1|   0|   1|
|MEN1       |     9|  4|  5|  3|   2|   0|
|MRPS7      |     9|  2|  7|  1|   2|   4|
|ATP6V1H    |     9|  3|  6|  4|   1|   1|
|CD226      |     9|  2|  7|  6|   1|   0|
|TRMU       |     9|  4|  5|  1|   1|   3|
|RCBTB2     |     9|  3|  6|  2|   1|   3|
|SYT3       |     9|  7|  2|  2|   0|   0|
|PDE7B      |    10|  7|  3|  2|   0|   1|
|LPAR6      |    10|  3|  7|  2|   1|   4|
|SLC25A19   |    10|  5|  5|  5|   0|   0|
|FAM71E1    |    10|  1|  9|  6|   1|   2|
|SMYD3      |    10|  2|  8|  4|   1|   3|
|MTFR2      |    10|  3|  7|  3|   3|   1|
|MEN1       |    10|  7|  3|  3|   0|   0|
|RCBTB2     |    10|  5|  5|  3|   1|   1|
|ASPDH      |    10|  2|  8|  4|   2|   2|
|SYT3       |    10|  8|  2|  2|   0|   0|
|SMYD3      |    10|  4|  6|  4|   0|   2|
|CYP26B1    |    10|  8|  2|  2|   0|   0|
|AGAP1      |    10|  7|  3|  2|   0|   1|
|SLC45A2    |    10|  2|  8|  4|   0|   4|
|MTFR2      |    10|  6|  4|  2|   0|   2|
|MEN1       |    10|  6|  4|  3|   1|   0|
|MLYCD      |    10|  5|  5|  4|   1|   0|
|ASPDH      |    10|  3|  7|  5|   2|   0|
|ATP1A1     |    10|  8|  2|  2|   0|   0|
|CD226      |    10|  3|  7|  5|   1|   1|
|LRRC4B     |    11|  7|  4|  3|   0|   1|
|HIP1       |    11|  7|  4|  1|   0|   3|
|PDE7B      |    11|  3|  8|  7|   1|   0|
|MTFR2      |    11|  5|  6|  3|   1|   2|
|SLC25A19   |    11|  7|  4|  4|   0|   0|
|SMYD3      |    12|  6|  6|  5|   1|   0|
|MTFR2      |    12|  3|  9|  5|   2|   2|
|ASPDH      |    12|  4|  8|  3|   3|   2|
|SLC24A5    |    12|  1| 11|  8|   1|   2|
|ZEB1       |    12|  3|  9|  5|   1|   3|
|SLC45A2    |    12|  2| 10|  7|   0|   3|
|AVEN       |    13|  3| 10|  3|   2|   5|
|CD226      |    13|  2| 11| 10|   1|   0|
|FOXP1      |    13|  9|  4|  3|   0|   1|
|SLC45A2    |    13|  4|  9|  5|   0|   4|
|EHD1       |    13|  7|  6|  4|   2|   0|
|RASGRP2    |    13|  3| 10|  4|   6|   0|
|MAP4K2     |    13|  5|  8|  3|   1|   4|
|MAP4K2     |    13|  8|  5|  4|   0|   1|
|EHD1       |    13| 10|  3|  2|   1|   0|
|ASPDH      |    13|  5|  8|  4|   2|   2|
|SLC45A2    |    14|  6|  8|  3|   1|   4|
|ATP1A1     |    14| 13|  1|  1|   0|   0|
|MAP4K2     |    14|  6|  8|  8|   0|   0|
|LRRC4B     |    14|  7|  7|  5|   2|   0|
|SMYD3      |    14|  6|  8|  7|   0|   1|
|FOXP1      |    14|  7|  7|  4|   2|   1|
|FOXP1      |    15|  4| 11|  8|   3|   0|
|MTHFD2L    |    15|  7|  8|  2|   2|   4|
|RCBTB2     |    15| 10|  5|  3|   0|   2|
|PYGM       |    15|  3| 12|  5|   3|   4|
|RASGRP2    |    15|  5| 10|  5|   4|   1|
|GGA3       |    15|  7|  8|  3|   0|   5|
|TTC38      |    15|  6|  9|  5|   3|   1|
|MLYCD      |    16|  7|  9|  5|   1|   3|
|GGA3       |    16|  5| 11|  4|   2|   5|
|CYP26B1    |    16|  8|  8|  6|   0|   2|
|MLYCD      |    16| 10|  6|  5|   0|   1|
|RASGRP2    |    17| 10|  7|  5|   1|   1|
|CHRM5      |    17|  7| 10|  6|   2|   2|
|SLC24A5    |    17|  4| 13|  9|   3|   1|
|OSGIN1     |    17|  7| 10|  4|   2|   4|
|TTC38      |    17|  9|  8|  4|   4|   0|
|HIP1       |    17| 10|  7|  3|   1|   3|
|SYT3       |    18| 13|  5|  2|   2|   1|
|ZEB1       |    18|  9|  9|  5|   2|   2|
|TRMU       |    18|  6| 12|  8|   2|   2|
|GALNT5     |    18|  4| 14|  8|   1|   5|
|MBTPS1     |    18|  7| 11|  8|   2|   1|
|GGA3       |    18|  6| 12|  5|   1|   6|
|GALNT5     |    19| 11|  8|  4|   1|   3|
|LRRC4B     |    19| 11|  8|  7|   0|   1|
|GALNT5     |    19|  5| 14|  8|   1|   5|
|MLYCD      |    19| 10|  9|  9|   0|   0|
|NECAB2     |    19|  9| 10|  6|   1|   3|
|ARHGAP10   |    19| 10|  9|  4|   0|   5|
|SLC38A8    |    19|  9| 10|  4|   2|   4|
|GALNT5     |    19|  3| 16|  8|   2|   6|
|OSGIN1     |    19|  8| 11|  9|   2|   0|
|ATP1A1     |    20| 17|  3|  2|   1|   0|
|CYP26B1    |    20|  6| 14|  7|   1|   6|
|ARHGAP10   |    20|  5| 15|  8|   3|   4|
|OSGIN1     |    20| 12|  8|  3|   1|   4|
|TLR1       |    20|  5| 15|  5|   4|   6|
|TRMU       |    21|  9| 12|  6|   2|   4|
|TLR6       |    21|  6| 15| 12|   0|   3|
|PYGM       |    21|  7| 14|  6|   2|   6|
|NECAB2     |    21|  9| 12|  5|   1|   6|
|PYGM       |    21|  9| 12|  3|   0|   9|
|SLC38A8    |    21|  9| 12|  6|   1|   5|
|GGA3       |    22| 12| 10|  7|   2|   1|
|HIP1       |    22| 11| 11|  5|   2|   4|
|MBTPS1     |    22| 10| 12|  6|   2|   4|
|TLR6       |    22|  6| 16| 14|   1|   1|
|ZEB1       |    22|  5| 17| 10|   3|   4|
|NECAB2     |    22|  8| 14|  5|   3|   6|
|LRRC4B     |    22| 17|  5|  2|   3|   0|
|MAP4K2     |    23| 10| 13|  9|   2|   2|
|TLR6       |    23|  9| 14|  9|   2|   3|
|CYP26B1    |    24| 10| 14|  8|   4|   2|
|AGAP1      |    24| 13| 11|  7|   1|   3|
|TLR10      |    24| 10| 14|  9|   2|   3|
|HIP1       |    25| 10| 15| 10|   1|   4|
|EHD1       |    25| 16|  9|  3|   1|   5|
|TLR1       |    25|  9| 16|  9|   2|   5|
|TLR10      |    25|  9| 16| 11|   2|   3|
|ARHGAP10   |    25| 13| 12|  8|   1|   3|
|MBTPS1     |    25| 10| 15| 11|   2|   2|
|OSGIN1     |    26| 17|  9|  5|   1|   3|
|SLC38A8    |    26| 13| 13|  5|   1|   7|
|TLR10      |    26|  8| 18| 14|   1|   3|
|GTSE1      |    26|  8| 18| 13|   2|   3|
|CNTNAP2    |    27| 12| 15|  8|   6|   1|
|NECAB2     |    28| 14| 14| 11|   0|   3|
|CNTNAP4    |    28| 14| 14|  7|   3|   4|
|TLR6       |    29|  9| 20| 18|   1|   1|
|ARHGAP10   |    29| 10| 19| 13|   1|   5|
|CNTNAP2    |    29| 15| 14|  7|   2|   5|
|ZEB1       |    30|  8| 22| 14|   3|   5|
|PYGM       |    30| 12| 18|  6|   8|   4|
|TLR1       |    30| 15| 15| 11|   1|   3|
|AGAP1      |    31| 17| 14|  7|   2|   5|
|TLR1       |    32|  8| 24| 18|   2|   4|
|GTSE1      |    32| 12| 20| 11|   2|   7|
|GTSE1      |    32| 12| 20| 14|   3|   3|
|TTC38      |    33| 14| 19| 14|   2|   3|
|CNTNAP4    |    34| 10| 24| 19|   2|   3|
|CDC42BPG   |    34| 14| 20|  6|   6|   8|
|AGAP1      |    35| 22| 13|  7|   1|   5|
|ALK        |    36| 18| 18|  9|   3|   6|
|CNTNAP2    |    36| 17| 19| 17|   1|   1|
|MBTPS1     |    37| 18| 19| 16|   1|   2|
|SLC38A8    |    38| 16| 22| 10|   4|   8|
|CDC42BPG   |    38| 19| 19|  7|   7|   5|
|CNTNAP4    |    38| 12| 26| 19|   2|   5|
|TLR10      |    39| 13| 26| 12|   5|   9|
|GTSE1      |    40| 16| 24| 18|   4|   2|
|ABCA12     |    44| 19| 25| 16|   3|   6|
|ALK        |    45| 20| 25| 17|   2|   6|
|ABCA12     |    45| 17| 28| 20|   4|   4|
|CDC42BPG   |    46| 19| 27| 15|   6|   6|
|CNTNAP2    |    47| 23| 24| 14|   6|   4|
|ALK        |    48| 19| 29| 18|   3|   8|
|CNTNAP4    |    49| 22| 27| 17|   4|   6|
|ALK        |    53| 26| 27| 18|   3|   6|
|ABCA12     |    60| 27| 33| 25|   6|   2|
|NAV2       |    63| 32| 31| 14|   1|  16|
|ABCA12     |    68| 30| 38| 23|   4|  11|
|NAV2       |    71| 35| 36| 20|   2|  14|
|MTHFD2L    |     1|  1|  0|  0|   0|   0|
|CHRM5      |     3|  3|  0|  0|   0|   0|
|JOSD2      |     4|  4|  0|  0|   0|   0|