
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









## 




|GeneName     | n_snp| ps| pn| pb| pd2| pd1|
|:------------|-----:|--:|--:|--:|---:|---:|
|FLJ27365     |     9|  2|  7|  1|   1|   0|
|C22orf26     |     8|  3|  5|  2|   0|   0|
|RILPL2       |     4|  2|  2|  1|   0|   0|
|CUX1         |    31| 17| 14|  2|   4|   1|
|C16orf95     |     5|  2|  3|  2|   0|   0|
|ZCCHC14      |    31| 16| 15|  4|   4|   2|
|ACSS1        |    14|  6|  8|  4|   0|   3|
|TSEN54       |    20|  8| 12|  7|   2|   2|
|PRTG         |    20|  6| 14|  7|   2|   4|
|PKDREJ       |    43| 16| 27| 21|   3|   2|
|AF131215.5   |     1|  0|  1|  1|   0|   0|
|COMMD6       |     1|  0|  1|  1|   0|   0|
|AL391152.1   |     1|  0|  1|  1|   0|   0|
|NUDT14       |     1|  0|  1|  0|   0|   1|
|ITGB1BP1     |     2|  1|  1|  1|   0|   0|
|TMEM33       |     2|  0|  2|  1|   0|   1|
|RP11-178L8.4 |     2|  0|  2|  0|   1|   1|
|ACADM        |     3|  2|  1|  0|   0|   1|
|MAP1LC3B     |     3|  0|  3|  2|   0|   1|
|CST7         |     3|  1|  2|  1|   0|   1|
|NCK1         |     4|  2|  2|  0|   2|   0|
|HINT3        |     4|  2|  2|  2|   0|   0|
|SETD8        |     4|  2|  2|  1|   1|   0|
|TMED2        |     4|  3|  1|  1|   0|   0|
|EIF2B1       |     4|  2|  2|  2|   0|   0|
|UCHL3        |     4|  1|  3|  2|   0|   1|
|NAA30        |     4|  2|  2|  2|   0|   0|
|C14orf105    |     4|  1|  3|  1|   0|   2|
|C14orf79     |     4|  2|  2|  1|   1|   0|
|DOK5         |     4|  2|  2|  0|   2|   0|
|FAM3B        |     4|  0|  4|  2|   0|   2|
|CDPF1        |     4|  2|  2|  2|   0|   0|
|EXOC5        |     5|  0|  5|  5|   0|   0|
|WNT7B        |     5|  4|  1|  1|   0|   0|
|RABGGTB      |     6|  4|  2|  1|   0|   1|
|C5orf49      |     6|  1|  5|  2|   0|   3|
|SNRNP35      |     6|  3|  3|  1|   0|   2|
|AP5M1        |     6|  2|  4|  3|   1|   0|
|CDCA4        |     6|  3|  3|  0|   0|   3|
|PYGO1        |     6|  2|  4|  2|   1|   1|
|C17orf82     |     6|  1|  5|  1|   3|   1|
|SLC35G2      |     7|  3|  4|  2|   0|   2|
|DCAF4L1      |     7|  6|  1|  0|   1|   0|
|BEND4        |     7|  3|  4|  1|   2|   1|
|TRMT11       |     7|  1|  6|  4|   0|   2|
|FBXO31       |     7|  4|  3|  2|   0|   1|
|MIF4GD       |     7|  2|  5|  1|   2|   2|
|SLC35F3      |     8|  5|  3|  2|   0|   1|
|FAM163B      |     8|  3|  5|  3|   0|   2|
|MRPS7        |     8|  2|  6|  4|   1|   1|
|SLC25A19     |     8|  4|  4|  3|   0|   1|
|TMEM200C     |     8|  4|  4|  3|   1|   0|
|TTC38        |     8|  5|  3|  1|   1|   1|
|IKZF2        |     9|  4|  5|  3|   1|   1|
|STAG1        |     9|  8|  1|  1|   0|   0|
|HEY2         |     9|  3|  6|  3|   2|   1|
|TRIM73       |     9|  4|  5|  3|   1|   1|
|GTF2H3       |     9|  5|  4|  1|   1|   2|
|BACE2        |     9|  6|  3|  2|   0|   1|
|PPARA        |     9|  3|  6|  5|   1|   0|
|ASB17        |    10|  4|  6|  0|   4|   2|
|SLC30A9      |    10|  5|  5|  2|   2|   1|
|MFAP3        |    10|  5|  5|  2|   1|   2|
|RILPL1       |    10|  5|  5|  4|   0|   1|
|DYX1C1       |    10|  1|  9|  4|   1|   4|
|APMAP        |    10|  5|  5|  1|   1|   3|
|MSH4         |    11|  4|  7|  4|   1|   2|
|ADAM17       |    11|  5|  6|  4|   0|   2|
|EXOC6B       |    11|  5|  6|  1|   2|   3|
|NCOA7        |    11|  3|  8|  3|   2|   3|
|DDX55        |    11|  3|  8|  6|   1|   1|
|TCTN2        |    11|  5|  6|  5|   0|   1|
|BCAS3        |    11|  3|  8|  4|   1|   3|
|TBX2         |    11|  9|  2|  0|   0|   2|
|NUP85        |    11|  5|  6|  6|   0|   0|
|BTBD6        |    12|  6|  6|  2|   1|   3|
|CDH7         |    12|  6|  6|  5|   0|   1|
|VSX1         |    12|  6|  6|  5|   0|   1|
|FASTKD3      |    13|  5|  8|  5|   1|   2|
|XKR6         |    13|  7|  6|  2|   1|   3|
|SNTG1        |    14|  7|  7|  4|   1|   2|
|GPR132       |    14|  7|  7|  5|   2|   0|
|MYO15B       |    14|  5|  9|  6|   3|   0|
|FAM114A2     |    15|  7|  8|  6|   1|   1|
|ADAMTSL2     |    15| 12|  3|  2|   0|   1|
|TBC1D4       |    15|  4| 11|  9|   1|   1|
|GGA3         |    16|  5| 11|  4|   2|   5|
|L3MBTL4      |    16|  3| 13|  9|   0|   4|
|BRF1         |    17|  7| 10|  6|   3|   1|
|ASAP2        |    18|  6| 12|  9|   1|   2|
|ADCY2        |    18| 11|  7|  5|   1|   1|
|KIAA0195     |    18| 11|  7|  3|   1|   3|
|ENTPD6       |    18|  8| 10|  8|   0|   2|
|PACS2        |    19| 11|  8|  5|   1|   2|
|MX2          |    19|  6| 13|  9|   0|   4|
|SBNO1        |    20| 11|  9|  6|   3|   0|
|MTRR         |    21|  9| 12|  9|   0|   3|
|HIP1         |    22| 11| 11|  5|   2|   4|
|VAV2         |    24| 12| 12|  3|   6|   3|
|SARDH        |    25| 13| 12|  8|   1|   3|
|DBH          |    26|  8| 18|  5|   7|   6|
|POM121C      |    29| 14| 15| 11|   1|   3|
|JAG2         |    30| 15| 15|  9|   3|   3|
|LLGL2        |    30| 16| 14| 10|   2|   2|
|GTSE1        |    32| 12| 20| 11|   2|   7|
|MAGI1        |    33| 20| 13|  4|   3|   6|
|CASKIN2      |    47| 20| 27| 14|   1|  12|
|TENM4        |    57| 24| 33| 16|   7|  10|
|VWF          |    70| 33| 37| 18|   8|  11|
|HMCN1        |   116| 42| 74| 27|  10|  37|
|TEX22        |     1|  1|  0|  0|   0|   0|
|IAH1         |     3|  3|  0|  0|   0|   0|
|CPSF3        |     7|  7|  0|  0|   0|   0|