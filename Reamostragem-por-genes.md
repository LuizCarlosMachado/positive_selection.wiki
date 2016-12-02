#<div align="center"> Resultados </div>#

<p align="justify">A fim de verificar se a metodologia de re-amostragem poderia introduzir viés de significância sobre os testes estatísticos, realizamos simulações sobre as Hipóteses Nulas e traçamos o histograma dos valores de p.<p>
<p align="justify">Nas simulações, foram amostrados 50 genes aleatórios 1000 vezes e se mediu o p-valor de várias estáticas usando 3 estratégias de bootstrap.<p>

- Std: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma.
- Sfs: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma controlando pelo espectro de freqüência alélica (SFS).
- Gene: compara a estatística com snps em um conjunto de genes aleatórios controlando o SFS.

O resultado dessas simulações é apresentado na figura abaixo:

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/sanity_test.png)
<div align="center"><sub><sub></div>
<br/>


<p align="justify">Após verificar que a re-amostragem por SNPs impõe um viés as estatísticas, se decidiu utilizar da re-amostragem por genes, que, como visto na figura acima, apresentam resultados confiáveis para nossas perguntas.<p>

<p align="justify">Todas as análises realizadas aqui (no grupo controle e no positivo) foram feitas com genes que apresentavam a maior parte de seus SNPs anotados pelo Polyphen ( Pd1+Pd2+Pb/PN > 0.95). Segue um sumário dos genes estudados:<p>

<br/>

|GeneName     | n_snp| pdbpn| pn| ps| pb| pd1| pd2| pnps| pdpb| pd1pneu|
|:------------|-----:|-----:|--:|--:|--:|---:|---:|----:|----:|-------:|
|NAV2         |    55|  0.97| 29| 26| 12|  15|   1| 1.12| 1.33|   15.03|
|CELSR1       |   100|  0.98| 49| 51| 26|  13|   9| 0.96| 0.85|   13.12|
|ERMN         |     3|  1.00|  2|  1|  0|   1|   1| 2.00|  Inf|    2.00|
|CXCL2        |     3|  1.00|  2|  1|  2|   0|   0| 2.00| 0.00|    0.00|
|TPRG1        |     4|  1.00|  3|  1|  1|   0|   2| 3.00| 2.00|    1.00|
|EHD1         |     4|  1.00|  1|  3|  1|   0|   0| 0.33| 0.00|    0.00|
|DACH1        |     4|  1.00|  3|  1|  3|   0|   0| 3.00| 0.00|    0.00|
|RP11-47I22.4 |     4|  1.00|  2|  2|  1|   0|   1| 1.00| 1.00|    0.33|
|MIF4GD       |     4|  1.00|  4|  0|  2|   0|   2|  Inf| 1.00|    1.00|
|LPAR6        |     5|  1.00|  4|  1|  1|   3|   0| 4.00| 3.00|    3.00|
|CHRM5        |     5|  1.00|  1|  4|  0|   1|   0| 0.25|  Inf|    1.00|
|PDE7B        |     6|  1.00|  3|  3|  2|   1|   0| 1.00| 0.50|    1.00|
|ATP6V1H      |     6|  1.00|  5|  1|  4|   1|   0| 5.00| 0.25|    1.00|
|SLC25A19     |     6|  1.00|  3|  3|  2|   1|   0| 1.00| 0.50|    1.00|
|CD226        |     6|  1.00|  4|  2|  3|   1|   0| 2.00| 0.33|    1.00|
|FAM71E1      |     6|  1.00|  3|  3|  1|   0|   2| 1.00| 2.00|    0.50|
|C19orf81     |     6|  1.00|  6|  0|  4|   2|   0|  Inf| 0.50|    2.00|
|ATP1A1       |     7|  1.00|  2|  5|  2|   0|   0| 0.40| 0.00|    0.00|
|MTHFD2L      |     7|  1.00|  3|  4|  1|   1|   1| 0.75| 2.00|    1.20|
|RCBTB2       |     7|  1.00|  3|  4|  2|   0|   1| 0.75| 0.50|    0.17|
|AVEN         |     7|  1.00|  3|  4|  1|   2|   0| 0.75| 2.00|    2.00|
|MRPS7        |     7|  1.00|  6|  1|  2|   2|   2| 6.00| 2.00|    2.67|
|FOXP1        |     8|  1.00|  4|  4|  1|   2|   1| 1.00| 3.00|    2.20|
|SYT3         |     8|  1.00|  2|  6|  1|   0|   1| 0.33| 1.00|    0.14|
|TRMU         |     9|  1.00|  5|  4|  1|   3|   1| 1.25| 4.00|    3.20|
|SMYD3        |    10|  1.00|  6|  4|  4|   2|   0| 1.50| 0.50|    2.00|
|CYP26B1      |    10|  1.00|  2|  8|  2|   0|   0| 0.25| 0.00|    0.00|
|AGAP1        |    10|  1.00|  3|  7|  2|   1|   0| 0.43| 0.50|    1.00|
|MTFR2        |    10|  1.00|  4|  6|  2|   2|   0| 0.67| 1.00|    2.00|
|MEN1         |    10|  1.00|  4|  6|  3|   0|   1| 0.67| 0.33|    0.11|
|MLYCD        |    10|  1.00|  5|  5|  4|   0|   1| 1.00| 0.25|    0.11|
|ASPDH        |    10|  1.00|  7|  3|  5|   0|   2| 2.33| 0.40|    0.25|
|EXOC6B       |    11|  1.00|  5|  6|  2|   2|   1| 0.83| 1.50|    2.12|
|HIP1         |    11|  1.00|  4|  7|  1|   3|   0| 0.57| 3.00|    3.00|
|ZEB1         |    12|  1.00|  9|  3|  5|   3|   1| 3.00| 0.80|    3.12|
|RASGRP2      |    13|  1.00| 10|  3|  4|   0|   6| 3.33| 1.50|    0.86|
|MAP4K2       |    13|  1.00|  8|  5|  3|   4|   1| 1.60| 1.67|    4.12|
|LRRC4B       |    14|  1.00|  7|  7|  5|   0|   2| 1.00| 0.40|    0.17|
|EPHA6        |    17|  1.00|  7| 10|  3|   2|   2| 0.70| 1.33|    2.15|
|OSGIN1       |    17|  1.00| 10|  7|  4|   4|   2| 1.43| 1.50|    4.18|
|TTC38        |    17|  1.00|  8|  9|  4|   0|   4| 0.89| 1.00|    0.31|
|GALNT5       |    18|  1.00| 14|  4|  8|   5|   1| 3.50| 0.75|    5.08|
|GGA3         |    18|  1.00| 12|  6|  5|   6|   1| 2.00| 1.40|    6.09|
|ARHGAP10     |    19|  1.00|  9| 10|  4|   5|   0| 0.90| 1.25|    5.00|
|SLC38A8      |    19|  1.00| 10|  9|  4|   4|   2| 1.11| 1.50|    4.15|
|TLR1         |    20|  1.00| 15|  5|  5|   6|   4| 3.00| 2.00|    6.40|
|PYGM         |    21|  1.00| 14|  7|  6|   6|   2| 2.00| 1.33|    6.15|
|NECAB2       |    21|  1.00| 12|  9|  5|   6|   1| 1.33| 1.40|    6.07|
|TLR6         |    22|  1.00| 16|  6| 14|   1|   1| 2.67| 0.14|    1.05|
|TLR10        |    26|  1.00| 18|  8| 14|   3|   1| 2.25| 0.29|    3.05|
|GTSE1        |    26|  1.00| 18|  8| 13|   3|   2| 2.25| 0.38|    3.10|
|CNTNAP4      |    28|  1.00| 14| 14|  7|   4|   3| 1.00| 1.00|    4.14|
|CNTNAP2      |    29|  1.00| 14| 15|  7|   5|   2| 0.93| 1.00|    5.09|
|CDC42BPG     |    34|  1.00| 20| 14|  6|   8|   6| 1.43| 2.33|    8.30|
|ALK          |    36|  1.00| 18| 18|  9|   6|   3| 1.00| 1.00|    6.11|
|ABCA12       |    45|  1.00| 28| 17| 20|   4|   4| 1.65| 0.40|    4.11|
<br/>

##<div align="center">Site Frequency Spectrum (SFS)</div>##

<p align="justify">O Espectro de Frequências Alélicas ( Site Frequency Spectrum, SFS) é uma contagem do número de polimorfismos existente em diferentes classes de frequência numa amostra. Aqui, comparamos o SFS das janelas do grupo positivo e do grupo controle, pois podem dar indícios de uma possível manutenção de mutações deletérias no grupo positivo. Com a mesma finalidade se montou também o SFS entre controle e positivo para a variável Pd1.<p>

<br/>
**SNPs Codificadores ( Sinônimos e Não Sinônimos)**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.2 Loci ligados a genes do grupo positivo na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 872 SNPs<sub></div>

<br/>
<p align="justify">

O Teste Exato de Fisher analisa o amalgamado de SNPs que compõe duas categorias, no nosso caso, discriminando os grupos positivo e controle, mas não as diferentes frequências em que esses SNPs se apresentam no SFS. Quando impomos um corte inicial de MAF, com o critério de que variantes em cópia única não passaram por efeitos de seleção natural, estamos criando um novo SFS, e um novo uso do Teste Exato de Fisher realizará a mesma análise. Comparar os P-values desses dois cenários, mesmo que indiretamente, nos permite visualizar não apenas como os grupos se diferem, mas também, como os SNPs estão distribuídos em diferentes frequências. Um P-Value menor no conjunto de dados com cote de MAF, vai ao encontro de nossas expectativas iniciais. Assim, submetemos nossas variáveis Probably Damaging (Pd1) à um Teste Exato de Fisher em dois cortes iniciais de Frequências ( 0 e 0.01) e montamos também um SFS para os dois cenários.<p>


<br/>
**Probably Damaging com MAF maior que zero**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.3 Loci ligados a genes do grupo positivo na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 872<sub></div>
<br/>
   
|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 144     | 645      | 
|**Control**    | 25917   | 147886   |

*p-value = 0.01057*
<br/>

**Probably Damaging maior que 0.1%**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive001.png)
<div align="center"><sub>Fig.4 Loci ligados a genes do grupo positivo na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 872<sub></div>
<br/>

|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 53      | 315      | 
|**Control**    | 8236    | 74270   |

*p-value = 0.006795*
<br/>

##<div align="center"> Estatísticas variadas no Violin Plot</div>##

<br/>

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/genic_violin.png)
<div align="center"><sub>Fig.5 Distribuição do resultado das variáveis Pn, Pd1, Pd2, Pb, Ps, assim como das estatísticas Pn/Ps e Pdel/Pneu para 3000 re-amostragem. Ponto preto indica a mesma estatística para as janelas selecionadas. Controle e Positivo apresentam o mesmo número de genes e SNPs dentro do mesmo espectro de frequências em todas as re-amostragem.<sub></div>
<br/>

**Conclusão Parcial**

<p align="justify"> A re-amostragem que estávamos utilizando, como visto na figura 1, apresenta um viés para P-values extremos, caracterizando um erro do tipo II. As análises refeitas com a nova re-amostragem, que elimina esse viés, apresenta os mesmos resultados que as análises anteriores em todas as estatística, o P-value de todos os testes mudou, porém não o suficiente para tornar as estatísticas não-significantes. <p>