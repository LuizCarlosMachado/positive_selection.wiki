# <div align="center"> Análises pós qualificação</div>

<p align="justify">Ainda nos encontramos com baixos valores de Pb no grupo positivo. Resultado esse que implica em inesperadamente divergir PN/PS de PdelPneu. Temos que esclarecer se a baixa quantidade de Pb dentro do grupo positivo é consequência de artefato metodológico ou reflete alguma característica biológica. Para isso seguimos dois passos: (1) Verificar se a baixa quantidade de SNPs neutros também é visto ao usar outros algoritmos que anotam consequências fenotípico do SNP. (2) Verificar se observamos o mesmo resultado em outras populações. <p>

--------------------------
## SIFT  e Polyphen

<p align="justify"> Em 2009, Chun e Fay identificaram e analisaram mutações não-sinônimas de três genomas humanos (  J. Craig Venter, James D. Watson e um macho Han chinês ) afim de caracterizar mutações deletérias. Nesse trabalho, verificaram a sobreposição de três grandes algoritmos que analisam o efeito da mutação ao fenótipo do indivíduo mutado: Polyphen, SIFT e LTR ( algoritmo criado pelos autores).  Chun e Fay observaram baixa sobreposição entre as metodologias e os SNPs analisados. Utilizando populações da phase 3 do 1000 genomas, verificaremos se os dados atualizados ainda apresentam baixa sobreposição entre as anotações geradas pelo SIFT e Polyphen para SNPs deletérios e neutros.<p>
<p align="justify"> Diferentemente do apresentado de Chun e Fay, em nossos dados os SNPs anotados pelo Polyphen e SIFT apresentam uma sobreposição de 77% em populações europeias e 75% em populações asiáticas, tanto no grupo controle como no grupo positivo. Replicaremos as análises utilizando também a anotação feita pelo SIFT para populações europeias e asiáticas.<p>

--------------------------
## Populações Europeias 

<p align="justify"> Todas as análises realizadas aqui (no grupo controle e no positivo) foram feitas com genes que apresentavam a maior parte de seus SNPs anotados pelo Polyphen ( (Pd1+Pd2+Pb)/PN > 0.95) e também pelo SIFT (deleterious + tolerated)/PN > 0.95 . Segue um sumário dos genes estudados:<p>

|GeneName | n_snp| pdbpn| sift_pn| pn| ps| pb| pd1| pd2| pnps| pd1pneu| sift_del|
|:--------|-----:|-----:|-------:|--:|--:|--:|---:|---:|----:|-------:|--------:|
|NAV2     |    55|  0.97|       1| 29| 26| 12|  15|   1| 1.12|    0.42|       14|
|CELSR1   |   100|  0.98|       1| 49| 51| 26|  13|   9| 0.96|    0.29|       22|
|ERMN     |     3|  1.00|       1|  2|  1|  0|   1|   1| 2.00|    2.00|        2|
|CXCL2    |     3|  1.00|       1|  2|  1|  2|   0|   0| 2.00|    0.00|        0|
|TPRG1    |     4|  1.00|       1|  3|  1|  1|   0|   2| 3.00|    1.00|        2|
|EHD1     |     4|  1.00|       1|  1|  3|  1|   0|   0| 0.33|    0.00|        0|
|MIF4GD   |     4|  1.00|       1|  4|  0|  2|   0|   2|  Inf|    1.00|        2|
|LPAR6    |     5|  1.00|       1|  4|  1|  1|   3|   0| 4.00|    1.50|        3|
|CHRM5    |     5|  1.00|       1|  1|  4|  0|   1|   0| 0.25|    0.25|        1|
|PDE7B    |     6|  1.00|       1|  3|  3|  2|   1|   0| 1.00|    0.20|        1|
|ATP6V1H  |     6|  1.00|       1|  5|  1|  4|   1|   0| 5.00|    0.20|        1|
|SLC25A19 |     6|  1.00|       1|  3|  3|  2|   1|   0| 1.00|    0.20|        1|
|CD226    |     6|  1.00|       1|  4|  2|  3|   1|   0| 2.00|    0.20|        1|
|FAM71E1  |     6|  1.00|       1|  3|  3|  1|   0|   2| 1.00|    0.50|        2|
|C19orf81 |     6|  1.00|       1|  6|  0|  4|   2|   0|  Inf|    0.50|        2|
|ATP1A1   |     7|  1.00|       1|  2|  5|  2|   0|   0| 0.40|    0.00|        0|
|MTHFD2L  |     7|  1.00|       1|  3|  4|  1|   1|   1| 0.75|    0.40|        2|
|RCBTB2   |     7|  1.00|       1|  3|  4|  2|   0|   1| 0.75|    0.17|        0|
|AVEN     |     7|  1.00|       1|  3|  4|  1|   2|   0| 0.75|    0.40|        1|
|MRPS7    |     7|  1.00|       1|  6|  1|  2|   2|   2| 6.00|    1.33|        2|
|FOXP1    |     8|  1.00|       1|  4|  4|  1|   2|   1| 1.00|    0.60|        0|
|SYT3     |     8|  1.00|       1|  2|  6|  1|   0|   1| 0.33|    0.14|        1|
|TRMU     |     9|  1.00|       1|  5|  4|  1|   3|   1| 1.25|    0.80|        3|
|SMYD3    |    10|  1.00|       1|  6|  4|  4|   2|   0| 1.50|    0.25|        1|
|CYP26B1  |    10|  1.00|       1|  2|  8|  2|   0|   0| 0.25|    0.00|        0|
|AGAP1    |    10|  1.00|       1|  3|  7|  2|   1|   0| 0.43|    0.11|        1|
|MEN1     |    10|  1.00|       1|  4|  6|  3|   0|   1| 0.67|    0.11|        1|
|MLYCD    |    10|  1.00|       1|  5|  5|  4|   0|   1| 1.00|    0.11|        0|
|ASPDH    |    10|  1.00|       1|  7|  3|  5|   0|   2| 2.33|    0.25|        1|
|EXOC6B   |    11|  1.00|       1|  5|  6|  2|   2|   1| 0.83|    0.38|        3|
|HIP1     |    11|  1.00|       1|  4|  7|  1|   3|   0| 0.57|    0.38|        3|
|ZEB1     |    12|  1.00|       1|  9|  3|  5|   3|   1| 3.00|    0.50|        3|
|RASGRP2  |    13|  1.00|       1| 10|  3|  4|   0|   6| 3.33|    0.86|        3|
|MAP4K2   |    13|  1.00|       1|  8|  5|  3|   4|   1| 1.60|    0.62|        6|
|LRRC4B   |    14|  1.00|       1|  7|  7|  5|   0|   2| 1.00|    0.17|        0|
|EPHA6    |    17|  1.00|       1|  7| 10|  3|   2|   2| 0.70|    0.31|        3|
|OSGIN1   |    17|  1.00|       1| 10|  7|  4|   4|   2| 1.43|    0.55|        5|
|TTC38    |    17|  1.00|       1|  8|  9|  4|   0|   4| 0.89|    0.31|        4|
|GALNT5   |    18|  1.00|       1| 14|  4|  8|   5|   1| 3.50|    0.50|        7|
|GGA3     |    18|  1.00|       1| 12|  6|  5|   6|   1| 2.00|    0.64|        6|
|ARHGAP10 |    19|  1.00|       1|  9| 10|  4|   5|   0| 0.90|    0.36|        4|
|SLC38A8  |    19|  1.00|       1| 10|  9|  4|   4|   2| 1.11|    0.46|        3|
|TLR1     |    20|  1.00|       1| 15|  5|  5|   6|   4| 3.00|    1.00|       10|
|PYGM     |    21|  1.00|       1| 14|  7|  6|   6|   2| 2.00|    0.62|        8|
|NECAB2   |    21|  1.00|       1| 12|  9|  5|   6|   1| 1.33|    0.50|        2|
|TLR6     |    22|  1.00|       1| 16|  6| 14|   1|   1| 2.67|    0.10|        4|
|TLR10    |    26|  1.00|       1| 18|  8| 14|   3|   1| 2.25|    0.18|        8|
|GTSE1    |    26|  1.00|       1| 18|  8| 13|   3|   2| 2.25|    0.24|        6|
|CNTNAP4  |    28|  1.00|       1| 14| 14|  7|   4|   3| 1.00|    0.33|        5|
|CNTNAP2  |    29|  1.00|       1| 14| 15|  7|   5|   2| 0.93|    0.32|        6|
|CDC42BPG |    34|  1.00|       1| 20| 14|  6|   8|   6| 1.43|    0.70|       12|
|ALK      |    36|  1.00|       1| 18| 18|  9|   6|   3| 1.00|    0.33|       13|
|ABCA12   |    45|  1.00|       1| 28| 17| 20|   4|   4| 1.65|    0.22|        8|