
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
|NAV2       |    55| 26| 29| 12|   1|  15|
|AC006372.1 |     1|  0|  1|  0|   1|   0|
|SLC24A5    |     2|  1|  1|  1|   0|   0|
|ERMN       |     3|  1|  2|  0|   1|   1|
|KLF3       |     3|  2|  1|  1|   0|   0|
|CXCL2      |     3|  1|  2|  2|   0|   0|
|TPRG1      |     4|  1|  3|  1|   2|   0|
|EHD1       |     4|  3|  1|  1|   0|   0|
|MIF4GD     |     4|  0|  4|  2|   2|   0|
|LPAR6      |     5|  1|  4|  1|   0|   3|
|CHRM5      |     5|  4|  1|  0|   0|   1|
|PDE7B      |     6|  3|  3|  2|   0|   1|
|ATP6V1H    |     6|  1|  5|  4|   0|   1|
|SLC25A19   |     6|  3|  3|  2|   0|   1|
|CD226      |     6|  2|  4|  3|   0|   1|
|FAM71E1    |     6|  3|  3|  1|   2|   0|
|C19orf81   |     6|  0|  6|  4|   0|   2|
|ATP1A1     |     7|  5|  2|  2|   0|   0|
|MTHFD2L    |     7|  4|  3|  1|   1|   1|
|RCBTB2     |     7|  4|  3|  2|   1|   0|
|AVEN       |     7|  4|  3|  1|   0|   2|
|MRPS7      |     7|  1|  6|  2|   2|   2|
|FOXP1      |     8|  4|  4|  1|   1|   2|
|SYT3       |     8|  6|  2|  1|   1|   0|
|TRMU       |     9|  4|  5|  1|   1|   3|
|SMYD3      |    10|  4|  6|  4|   0|   2|
|CYP26B1    |    10|  8|  2|  2|   0|   0|
|AGAP1      |    10|  7|  3|  2|   0|   1|
|SLC45A2    |    10|  2|  8|  4|   0|   4|
|MTFR2      |    10|  6|  4|  2|   0|   2|
|MEN1       |    10|  6|  4|  3|   1|   0|
|MLYCD      |    10|  5|  5|  4|   1|   0|
|ASPDH      |    10|  3|  7|  5|   2|   0|
|HIP1       |    11|  7|  4|  1|   0|   3|
|ZEB1       |    12|  3|  9|  5|   1|   3|
|RASGRP2    |    13|  3| 10|  4|   6|   0|
|MAP4K2     |    13|  5|  8|  3|   1|   4|
|LRRC4B     |    14|  7|  7|  5|   2|   0|
|OSGIN1     |    17|  7| 10|  4|   2|   4|
|TTC38      |    17|  9|  8|  4|   4|   0|
|GALNT5     |    18|  4| 14|  8|   1|   5|
|MBTPS1     |    18|  7| 11|  8|   2|   1|
|GGA3       |    18|  6| 12|  5|   1|   6|
|ARHGAP10   |    19| 10|  9|  4|   0|   5|
|SLC38A8    |    19|  9| 10|  4|   2|   4|
|TLR1       |    20|  5| 15|  5|   4|   6|
|PYGM       |    21|  7| 14|  6|   2|   6|
|NECAB2     |    21|  9| 12|  5|   1|   6|
|TLR6       |    22|  6| 16| 14|   1|   1|
|TLR10      |    26|  8| 18| 14|   1|   3|
|GTSE1      |    26|  8| 18| 13|   2|   3|
|CNTNAP4    |    28| 14| 14|  7|   3|   4|
|CNTNAP2    |    29| 15| 14|  7|   2|   5|
|CDC42BPG   |    34| 14| 20|  6|   6|   8|
|ALK        |    36| 18| 18|  9|   3|   6|
|ABCA12     |    45| 17| 28| 20|   4|   4|
|JOSD2      |     4|  4|  0|  0|   0|   0|