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


<p align="justify">Após verificar que a re-amostragem por SNPs impõe um viés as estatísticas, decidimos utilizar da re-amostragem por genes, que, como visto na figura acima, apresentam resultados confiáveis para nossas perguntas.<p>

<p align="justify">Todas as análises realizadas aqui (no grupo controle e no positivo) foram feitas com genes que apresentavam a maior parte de seus SNPs anotados pelo Polyphen ( Pd1+Pd2+Pb/PN > 0.95). Segue um sumário dos genes estudados:<p>

<br/>

|GeneName | n_snp| ps| pn| pd1| pd2| pn| pnps| pd1pneu|
|:--------|-----:|--:|--:|---:|---:|--:|----:|-------:|
|NAV2     |    55| 26| 29|  15|   1| 29| 1.12|   15.03|
|CELSR1   |   100| 51| 49|  13|   9| 49| 0.96|   13.12|
|PDE7B    |     6|  3|  3|   1|   0|  3| 1.00|    1.00|
|SLC25A19 |     6|  3|  3|   1|   0|  3| 1.00|    1.00|
|FAM71E1  |     6|  3|  3|   0|   2|  3| 1.00|    0.50|
|MTHFD2L  |     7|  4|  3|   1|   1|  3| 0.75|    1.20|
|RCBTB2   |     7|  4|  3|   0|   1|  3| 0.75|    0.17|
|AVEN     |     7|  4|  3|   2|   0|  3| 0.75|    2.00|
|FOXP1    |     8|  4|  4|   2|   1|  4| 1.00|    2.20|
|TRMU     |     9|  4|  5|   3|   1|  5| 1.25|    3.20|
|SMYD3    |    10|  4|  6|   2|   0|  6| 1.50|    2.00|
|AGAP1    |    10|  7|  3|   1|   0|  3| 0.43|    1.00|
|MTFR2    |    10|  6|  4|   2|   0|  4| 0.67|    2.00|
|MEN1     |    10|  6|  4|   0|   1|  4| 0.67|    0.11|
|MLYCD    |    10|  5|  5|   0|   1|  5| 1.00|    0.11|
|ASPDH    |    10|  3|  7|   0|   2|  7| 2.33|    0.25|
|EXOC6B   |    11|  6|  5|   2|   1|  5| 0.83|    2.12|
|HIP1     |    11|  7|  4|   3|   0|  4| 0.57|    3.00|
|ZEB1     |    12|  3|  9|   3|   1|  9| 3.00|    3.12|
|RASGRP2  |    13|  3| 10|   0|   6| 10| 3.33|    0.86|
|MAP4K2   |    13|  5|  8|   4|   1|  8| 1.60|    4.12|
|LRRC4B   |    14|  7|  7|   0|   2|  7| 1.00|    0.17|
|EPHA6    |    17| 10|  7|   2|   2|  7| 0.70|    2.15|
|OSGIN1   |    17|  7| 10|   4|   2| 10| 1.43|    4.18|
|TTC38    |    17|  9|  8|   0|   4|  8| 0.89|    0.31|
|GALNT5   |    18|  4| 14|   5|   1| 14| 3.50|    5.08|
|GGA3     |    18|  6| 12|   6|   1| 12| 2.00|    6.09|
|ARHGAP10 |    19| 10|  9|   5|   0|  9| 0.90|    5.00|
|SLC38A8  |    19|  9| 10|   4|   2| 10| 1.11|    4.15|
|TLR1     |    20|  5| 15|   6|   4| 15| 3.00|    6.40|
|PYGM     |    21|  7| 14|   6|   2| 14| 2.00|    6.15|
|NECAB2   |    21|  9| 12|   6|   1| 12| 1.33|    6.07|
|TLR6     |    22|  6| 16|   1|   1| 16| 2.67|    1.05|
|TLR10    |    26|  8| 18|   3|   1| 18| 2.25|    3.05|
|GTSE1    |    26|  8| 18|   3|   2| 18| 2.25|    3.10|
|CNTNAP4  |    28| 14| 14|   4|   3| 14| 1.00|    4.14|
|CNTNAP2  |    29| 15| 14|   5|   2| 14| 0.93|    5.09|
|CDC42BPG |    34| 14| 20|   8|   6| 20| 1.43|    8.30|
|ALK      |    36| 18| 18|   6|   3| 18| 1.00|    6.11|
|ABCA12   |    45| 17| 28|   4|   4| 28| 1.65|    4.11|

<br/>

##<div align="center">Site Frequency Spectrum (SFS)</div>##

<p align="justify">O Espectro de Frequências Alélicas ( Site Frequency Spectrum, SFS) é uma contagem do número de polimorfismos existente em diferentes classes de frequência numa amostra. Aqui, comparamos o SFS das janelas do grupo positivo e do grupo controle, pois podem dar indícios de uma possível manutenção de mutações deletérias no grupo positivo. Com a mesma finalidade se montou também o SFS entre controle e positivo para a variável Probably Damaging (Pd1).<p>

<br/>
**SNPs Codificadores ( Sinônimos e Não Sinônimos)**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.2 Loci ligados a genes do grupo positivo na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 872 SNPs<sub></div>

<br/>
<p align="justify">O Teste Exato de Fisher analisa o amalgamado de SNPs que compõe duas categorias, no nosso caso, discriminando os grupos positivo e controle, mas não as diferentes frequências em que esses SNPs se apresentam no SFS. Quando impomos um corte inicial de MAF, com o critério de que variantes em cópia única não passaram por efeitos de seleção natural, estamos criando um novo SFS, e um novo uso do Teste Exato de Fisher realizará a mesma análise. Comparar os P-values desses dois cenários, mesmo que indiretamente, nos permite visualizar não apenas como os grupos se diferem, mas também, como os SNPs estão distribuídos em diferentes frequências. Um P-Value menor no conjunto de dados com cote de MAF, vai ao encontro de nossas expectativas iniciais. Assim, submetemos nossos SNPs Pd1 à um Teste Exato de Fisher em dois cortes iniciais de Frequências ( 0 e 0.01) e montamos também um SFS para os dois cenários.<p>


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