# <div align="center"> Análises pós qualificação</div>

<p align="justify">Ainda nos encontramos com baixos valores de Pb no grupo positivo. Resultado esse que implica em inesperadamente divergir PN/PS de PdelPneu. Temos que esclarecer se a baixa quantidade de Pb dentro do grupo positivo é consequência de artefato metodológico ou reflete alguma característica biológica. Para isso seguimos dois passos: (1) Verificar se a baixa quantidade de SNPs neutros também é visto ao usar outros algoritmos que anotam consequências fenotípico do SNP. (2) Verificar se observamos o mesmo resultado em outras populações. <p>

--------------------------
## SIFT  e Polyphen

<p align="justify"> Em 2009, Chun e Fay identificaram e analisaram mutações não-sinônimas de três genomas humanos (  J. Craig Venter, James D. Watson e um macho Han chinês ) afim de caracterizar mutações deletérias. Nesse trabalho, verificaram a sobreposição de três grandes algoritmos que analisam o efeito da mutação ao fenótipo do indivíduo mutado: Polyphen, SIFT e LTR ( algoritmo criado pelos autores).  Chun e Fay observaram baixa sobreposição entre as metodologias e os SNPs analisados. Utilizando populações da phase 3 do 1000 genomas, verificaremos se os dados atualizados ainda apresentam baixa sobreposição entre as anotações geradas pelo SIFT e Polyphen para SNPs deletérios e neutros.<p>
<p align="justify"> Diferentemente do apresentado de Chun e Fay, em nossos dados os SNPs anotados pelo Polyphen e SIFT apresentam uma sobreposição de 77% em populações europeias e 75% em populações asiáticas, tanto no grupo controle como no grupo positivo. Replicaremos as análises utilizando também a anotação feita pelo SIFT para populações europeias e asiáticas. Segue abaixo um sumário com as porcentagens de sobreposição separado pelas populações e classes de sobreposição baseadas nas anotações Polyphen e SIFT<p>

Pop         |grupo        | Poly_Neu SIFT_Neu |Poly_Neu SIFT_del|Poly_del SIFT_Neu|Poly_del SIFT_del|
------------|------------ | ------------------|-----------------|-----------------|-----------------|
Ásia        | Control     |         48.5      |      11.1       |      12.2       |      28.2       |
Ásia        | Positive    |         45.7      |       6.5       |      17.7       |      30.1       |
Europa      | Control     |         51.2      |      10.3       |      12.5       |      26         |
Europa      | Positive    |         42.9      |      10.1       |      15.2       |      31.8       |
-----------------------------------------------------------------------------------------------------
## Populações Europeias 

<p align="justify"> Todas as análises realizadas aqui (no grupo controle e no positivo) foram feitas com genes que apresentavam a maior parte de seus SNPs anotados pelo Polyphen ( (Pd1+Pd2+Pb)/PN > 0.95) e também pelo SIFT (deleterious + tolerated)/PN > 0.95 . Segue um sumário dos genes estudados:<p>

|GeneName | n_snp| ps| pn| pb| sift_neu| pd2| pd1| sift_del|
|:--------|-----:|--:|--:|--:|--------:|---:|---:|--------:|
|NAV2     |    55| 26| 29| 12|       15|   1|  15|       14|
|CELSR1   |   100| 51| 49| 26|       27|   9|  13|       22|
|ERMN     |     3|  1|  2|  0|        0|   1|   1|        2|
|CXCL2    |     3|  1|  2|  2|        2|   0|   0|        0|
|TPRG1    |     4|  1|  3|  1|        1|   2|   0|        2|
|EHD1     |     4|  3|  1|  1|        1|   0|   0|        0|
|MIF4GD   |     4|  0|  4|  2|        2|   2|   0|        2|
|LPAR6    |     5|  1|  4|  1|        1|   0|   3|        3|
|CHRM5    |     5|  4|  1|  0|        0|   0|   1|        1|
|PDE7B    |     6|  3|  3|  2|        2|   0|   1|        1|
|ATP6V1H  |     6|  1|  5|  4|        4|   0|   1|        1|
|SLC25A19 |     6|  3|  3|  2|        2|   0|   1|        1|
|CD226    |     6|  2|  4|  3|        3|   0|   1|        1|
|FAM71E1  |     6|  3|  3|  1|        1|   2|   0|        2|
|C19orf81 |     6|  0|  6|  4|        4|   0|   2|        2|
|ATP1A1   |     7|  5|  2|  2|        2|   0|   0|        0|
|MTHFD2L  |     7|  4|  3|  1|        1|   1|   1|        2|
|RCBTB2   |     7|  4|  3|  2|        3|   1|   0|        0|
|AVEN     |     7|  4|  3|  1|        2|   0|   2|        1|
|MRPS7    |     7|  1|  6|  2|        4|   2|   2|        2|
|FOXP1    |     8|  4|  4|  1|        4|   1|   2|        0|
|SYT3     |     8|  6|  2|  1|        1|   1|   0|        1|
|TRMU     |     9|  4|  5|  1|        2|   1|   3|        3|
|SMYD3    |    10|  4|  6|  4|        5|   0|   2|        1|
|CYP26B1  |    10|  8|  2|  2|        2|   0|   0|        0|
|AGAP1    |    10|  7|  3|  2|        2|   0|   1|        1|
|MEN1     |    10|  6|  4|  3|        3|   1|   0|        1|
|MLYCD    |    10|  5|  5|  4|        5|   1|   0|        0|
|ASPDH    |    10|  3|  7|  5|        6|   2|   0|        1|
|EXOC6B   |    11|  6|  5|  2|        2|   1|   2|        3|
|HIP1     |    11|  7|  4|  1|        1|   0|   3|        3|
|ZEB1     |    12|  3|  9|  5|        6|   1|   3|        3|
|RASGRP2  |    13|  3| 10|  4|        7|   6|   0|        3|
|MAP4K2   |    13|  5|  8|  3|        2|   1|   4|        6|
|LRRC4B   |    14|  7|  7|  5|        7|   2|   0|        0|
|EPHA6    |    17| 10|  7|  3|        4|   2|   2|        3|
|OSGIN1   |    17|  7| 10|  4|        5|   2|   4|        5|
|TTC38    |    17|  9|  8|  4|        4|   4|   0|        4|
|GALNT5   |    18|  4| 14|  8|        7|   1|   5|        7|
|GGA3     |    18|  6| 12|  5|        6|   1|   6|        6|
|ARHGAP10 |    19| 10|  9|  4|        5|   0|   5|        4|
|SLC38A8  |    19|  9| 10|  4|        7|   2|   4|        3|
|TLR1     |    20|  5| 15|  5|        5|   4|   6|       10|
|PYGM     |    21|  7| 14|  6|        6|   2|   6|        8|
|NECAB2   |    21|  9| 12|  5|       10|   1|   6|        2|
|TLR6     |    22|  6| 16| 14|       12|   1|   1|        4|
|TLR10    |    26|  8| 18| 14|       10|   1|   3|        8|
|GTSE1    |    26|  8| 18| 13|       12|   2|   3|        6|
|CNTNAP4  |    28| 14| 14|  7|        9|   3|   4|        5|
|CNTNAP2  |    29| 15| 14|  7|        8|   2|   5|        6|
|CDC42BPG |    34| 14| 20|  6|        8|   6|   8|       12|
|ALK      |    36| 18| 18|  9|        5|   3|   6|       13|
|ABCA12   |    45| 17| 28| 20|       20|   4|   4|        8|


### Site Frequency Spectrum (SFS)
<p align="justify"> Montamos o SFS entre controle e positivo para as variáveis Deleterious (sift del), anotadas pelo SIFT e paras Probably Damaging (Pd1), anotadas pelo Polyphen.<p>
<br/>



![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/european_pop/total/sfs_del_sift_polyphen.png)
<div align="center"><sub>Fig.1 SFS de SNPs deletérios para anotações (a) SIFT e (b) Polyphen <sub></div>


### Estatísticas variadas no Violin Plot
**SNPs Neutros classificados pelo Polyphen e SIFT**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/european_pop/total/neutros.png)
<div align="center"><sub>Fig.2 Violin Plot de SNPs neutros para anotações do Polyphen  e SIFT  <sub></div>

<br/>
<p align="justify"> Os Violin Plot mostram que em populações europeias, tanto as anotações Polyphen, como as anotações SIFT, apresentam uma redução de SNPs neutros no grupo positivo. Esse resultado reforça a ideia de que a baixa quantidade de SNPs neutros nessa região não é resultado de artefato metodológico<p>

**SNPs Deletérios classificados pelo Polyphen e SIFT**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/european_pop/total/pd_sift_del.png)
<div align="center"><sub>Fig.3 Violin Plot de SNPs deletérios para anotações do Polyphen ( Pd1 + Pd2) e SIFT (Sift_del)  <sub></div>

<br/>
<p align="justify"> Pd1 é a classe de SNP que de acordo com as anotações do Polyphen apresenta a maior probabilidade de causar efeito nocivos ao fenótipo do indivíduo que o porta. Por esse motivo, quando calculamos a carga genética em todas as análises desse projeto, classificamos como deletérios os SNPs pertencentes a essa classe. As anotações apresentadas pelo SIFT classificam os SNPs como deletérios (Sift_del) e neutros (Sift_neu), e, para comparar SIFT e Polyphen, para as anotações do Polyphen, classificaremos como deletérios a soma de Pd1 e Pd2 (Pd), assim, como no SIFT, teremos no Polyphen apenas duas classes, sendo Pd os SNPs deletérios e Pb os SNPs neutros. A sobreposição entre Polyphen e SIFT para Pd1 e sift_del; Pb e Sift_neu é maior que Pd2 e Sift_del. Pd2 apresenta menor probabilidade do que Pd1 e maior do que Pb de ser deletério, assim, é provável que a classificação Pd2 do Polyphen esteja distribuída entre Sift_neu e Sift_del para anotações SIFT, pelo menos, mais frequentemente que Pb e Pd1. Os Violin Plot seguindo anotações Polyphen e SIFT para SNPs deletérios apontam para a mesma direção, embora com intensidades diferentes.  <p>

**PdelPneu seguindo anotações Polyphen e SIFT**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/european_pop/total/pdelpneu_sift_poly.png)
<div align="center"><sub>Fig.4 Violin Plot de PdelPneu para anotações do Polyphen e SIFT. As fórmulas mostram como classificamos PdelPneu seguindo as anotações dos dois algoritmos<sub></div>
<br/>

**Variáveis utilizadas nas análises**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/european_pop/total/variaveis.png)
<div align="center"><sub>Fig.5 Violin Plot das classificações de SNPs utilizadas nas análises para populações europeias<sub></div>

--------------------------
## Populações Asiáticas

<p align="justify"> Todas as análises realizadas aqui (no grupo controle e no positivo) foram feitas com genes que apresentavam a maior parte de seus SNPs anotados pelo Polyphen ( (Pd1+Pd2+Pb)/PN > 0.95) e também pelo SIFT (deleterious + tolerated)/PN > 0.95. Segue um sumário dos genes estudados:<p>

|GeneName     | n_snp| ps| pn| pb| sift_neu| pd2| pd1| sift_del|
|:------------|-----:|--:|--:|--:|--------:|---:|---:|--------:|
|SPIN1        |     1|  0|  1|  0|        1|   0|   1|        0|
|NUDT14       |     1|  0|  1|  0|        0|   0|   1|        1|
|ZMYM6NB      |     2|  1|  1|  1|        1|   0|   0|        0|
|ITGB1BP1     |     2|  1|  1|  1|        1|   0|   0|        0|
|RP11-178L8.4 |     2|  0|  2|  0|        2|   1|   1|        0|
|ACADM        |     3|  2|  1|  0|        0|   0|   1|        1|
|MAP1LC3B     |     3|  0|  3|  2|        1|   0|   1|        2|
|CST7         |     3|  1|  2|  1|        1|   0|   1|        1|
|HINT3        |     4|  2|  2|  2|        2|   0|   0|        0|
|SETD8        |     4|  2|  2|  1|        2|   1|   0|        0|
|TMED2        |     4|  3|  1|  1|        1|   0|   0|        0|
|DOK5         |     4|  2|  2|  0|        0|   2|   0|        2|
|EXOC5        |     5|  0|  5|  5|        5|   0|   0|        0|
|RABGGTB      |     6|  4|  2|  1|        1|   0|   1|        1|
|C5orf49      |     6|  1|  5|  2|        1|   0|   3|        4|
|SNRNP35      |     6|  3|  3|  1|        1|   0|   2|        2|
|AP5M1        |     6|  2|  4|  3|        2|   1|   0|        2|
|PYGO1        |     6|  2|  4|  2|        2|   1|   1|        2|
|DCAF4L1      |     7|  6|  1|  0|        0|   1|   0|        1|
|BEND4        |     7|  3|  4|  1|        1|   2|   1|        3|
|TRMT11       |     7|  1|  6|  4|        3|   0|   2|        3|
|FBXO31       |     7|  4|  3|  2|        2|   0|   1|        1|
|SLC35F3      |     8|  5|  3|  2|        3|   0|   1|        0|
|INTS12       |     8|  3|  5|  4|        4|   0|   1|        1|
|IKZF2        |     9|  4|  5|  3|        4|   1|   1|        1|
|STAG1        |     9|  8|  1|  1|        1|   0|   0|        0|
|GSTCD        |     9|  4|  5|  3|        3|   0|   2|        2|
|DCAF5        |     9|  4|  5|  4|        4|   1|   0|        1|
|EXD2         |     9|  3|  6|  4|        4|   1|   1|        2|
|LONP2        |     9|  5|  4|  1|        3|   1|   2|        1|
|BACE2        |     9|  6|  3|  2|        2|   0|   1|        1|
|SLC30A9      |    10|  5|  5|  2|        4|   2|   1|        1|
|MFAP3        |    10|  5|  5|  2|        3|   1|   2|        2|
|RILPL1       |    10|  5|  5|  4|        4|   0|   1|        1|
|APMAP        |    10|  5|  5|  1|        1|   1|   3|        4|
|NCOA7        |    11|  3|  8|  3|        7|   2|   3|        1|
|BCAS3        |    11|  3|  8|  4|        4|   1|   3|        4|
|BTBD6        |    12|  6|  6|  2|        4|   1|   3|        2|
|CDH7         |    12|  6|  6|  5|        4|   0|   1|        2|
|VSX1         |    12|  6|  6|  5|        6|   0|   1|        0|
|XKR6         |    13|  7|  6|  2|        4|   1|   3|        2|
|GOLIM4       |    14|  4| 10|  7|        7|   1|   2|        3|
|SNTG1        |    14|  7|  7|  4|        5|   1|   2|        2|
|TBC1D4       |    15|  4| 11|  9|        8|   1|   1|        3|
|L3MBTL4      |    16|  3| 13|  9|        6|   0|   4|        7|
|AFAP1L2      |    17|  9|  8|  6|        4|   2|   0|        4|
|BRF1         |    17|  7| 10|  6|        7|   3|   1|        3|
|DLGAP3       |    18| 11|  7|  6|        7|   0|   1|        0|
|ASAP2        |    18|  6| 12|  9|        9|   1|   2|        3|
|ADCY2        |    18| 11|  7|  5|        4|   1|   1|        3|
|KIAA0195     |    18| 11|  7|  3|        5|   1|   3|        2|
|VWA2         |    21|  3| 18|  9|       11|   7|   2|        7|
|HIP1         |    22| 11| 11|  5|        7|   2|   4|        4|
|VAV2         |    24| 12| 12|  3|        7|   6|   3|        5|
|SARDH        |    25| 13| 12|  8|        9|   1|   3|        3|
|JAG2         |    30| 15| 15|  9|       12|   3|   3|        3|
|MAGI1        |    33| 20| 13|  4|        5|   3|   6|        8|
|OCA2         |    36| 13| 23| 11|       13|   2|  10|       10|
|TENM4        |    57| 24| 33| 16|       17|   7|  10|       16|
|VWF          |    70| 33| 37| 18|       26|   8|  11|       11|
|SDK1         |    85| 32| 53| 34|       35|  10|   9|       18|
|HMCN1        |   116| 42| 74| 27|       51|  10|  37|       23|

### Site Frequency Spectrum (SFS)
<p align="justify"> Montamos o SFS entre controle e positivo para as variáveis Deleterious (sift del), anotadas pelo SIFT e paras Probably Damaging (Pd1), anotadas pelo Polyphen.<p>
<br/>


![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/asian_pop/sfs_del_sift_polyphen.png)
<div align="center"><sub>Fig.6 SFS de SNPs deletérios para anotações (a) SIFT e (b) Polyphen <sub></div>

### Estatísticas variadas no Violin Plot
**SNPs Neutros classificados pelo Polyphen e SIFT**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/asian_pop/neutros.png)
<div align="center"><sub>Fig.7 Violin Plot de SNPs neutros para anotações do Polyphen e SIFT  <sub></div>

<br/>
<p align="justify"> Os Violin Plot mostram que em populações asiáticas, assim como visto em populações europeias,, tanto as anotações Polyphen, como as anotações SIFT, apresentam uma redução de SNPs neutros no grupo positivo. Esse resultado reforça a ideia de que a baixa quantidade de SNPs neutros nessa região não é resultado de artefato metodológico<p>

**SNPs Deletérios classificados pelo Polyphen e SIFT**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/asian_pop/pd_sift_del.png)
<div align="center"><sub>Fig.8 Violin Plot de SNPs deletérios para anotações do Polyphen ( Pd1 + Pd2) e SIFT (Sift_del)  <sub></div>

<br/>
<p align="justify">  <p>

**PdelPneu seguindo anotações Polyphen e SIFT**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/asian_pop/pdelpneu_sift_poly.png)
<div align="center"><sub>Fig.9 Violin Plot de PdelPneu para anotações do Polyphen e SIFT. As fórmulas mostram como classificamos PdelPneu seguindo as anotações dos dois algoritmos<sub></div>
<br/>

**Variáveis utilizadas nas análises**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/asian_pop/variaveis.png)
<div align="center"><sub>Fig.10 Violin Plot das classificações de SNPs utilizadas nas análises para populações asiáticas<sub></div>

**Carga Genética**
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/asian_pop/load.png)
<div align="center"><sub>Fig.11 Violin Plot de carga genética para populações asiáticas utilizando apenas anotações Polyphen <sub></div>