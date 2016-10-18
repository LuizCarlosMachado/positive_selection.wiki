

##<div align="center"> Resultados </div>##


<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>

**Análise exploratória para diferentes tamanhos de janela**

<p align="justify">Sob o modelo de varredura seletiva, um alelo selecionado positivamente aumenta de frequência de modo que sua ascensão varre (i.e. diminui) a variação em sítios neutros ligados, reduzindo a diversidade adjacente dentro da população. Assim, a primeira etapa desse estudo, foi verificar se os sítios fornecidos na lista de Colonna estão de acordo com essa previsão. Para tanto, foi montado janelas cumulativas de diversos tamanhos flanqueando os HighD, em seguida, mediu-se a diversidade média para todas as janelas comparando-as com a média da diversidade do genoma. Como se pode ver na figura 1, há uma queda na diversidade nas menores janelas, ou seja, na região mais próximas aos sítios selecionados<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/htz_janela_cumulativa.png)
<div align="center"><sub>Fig.1 Heterosigosidade variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb<sub></div>
<br/>
##<div align="center">Genes Estudados</div>##

<br/><p align="justify">Considerando que a metade da perda da diversidade está contida nas primeiras 39 kb (i.e. janelas com até este tamanho), que a partir desse tamanho de janela a diversidade não é mais significantemente diferente da média genômica e que o tamanho da janela influencia nas estatísticas calculadas, para as próximas etapas foi adotada a janela de 39kb. Esses sítios ainda passaram por um filtro confiança seguindo as anotações do PolyPhen, que determinam um SNP não-sinônimo (Pn) como:  "Probably Damaging" (Pd1) , "Possibly Damaging" (Pd2) ou  "Benign" (Pb).  A soma das três anotações dividido pelos sítios não-sinônimos (PdbPn), permite saber quanto de seus SNPs estão anotados pelo PolyPhen. O sumário abaixo contém 35 genes com PdbPn = 1 e 1 gene (CELSR1) com PdbPn = 0.98, formando um conjunto de 520 SNPs altamente anotados pelo PolyPhen, os quais trabalharemos nas análises a seguir.<p>
<br/>
**Summary load dos genes da janela (78kb)**
<br/>

|GeneName     | n_snp| pdbpn| pn| ps| pb| pd1| pd2| pnps| pdpb| pd1pneu|
|:------------|-----:|-----:|--:|--:|--:|---:|---:|----:|----:|-------:|
|CELSR1       |   101|  0.98| 50| 51| 26|  14|   9| 0.98| 0.88|   14.12|
|ERMN         |     3|  1.00|  2|  1|  0|   1|   1| 2.00|  Inf|    2.00|
|CXCL2        |     3|  1.00|  2|  1|  2|   0|   0| 2.00| 0.00|    0.00|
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
|C19orf81     |     6|  1.00|  6|  0|  4|   2|   0|  Inf| 0.50|    2.00|
|ATP1A1       |     7|  1.00|  2|  5|  2|   0|   0| 0.40| 0.00|    0.00|
|MTHFD2L      |     7|  1.00|  3|  4|  1|   1|   1| 0.75| 2.00|    1.20|
|RCBTB2       |     7|  1.00|  3|  4|  2|   0|   1| 0.75| 0.50|    0.17|
|AVEN         |     7|  1.00|  3|  4|  1|   2|   0| 0.75| 2.00|    2.00|
|MRPS7        |     7|  1.00|  6|  1|  2|   2|   2| 6.00| 2.00|    2.67|
|FAM71E1      |     7|  1.00|  3|  4|  1|   0|   2| 0.75| 2.00|    0.40|
|FOXP1        |     8|  1.00|  4|  4|  1|   2|   1| 1.00| 3.00|    2.20|
|RGS20        |     8|  1.00|  4|  4|  3|   0|   1| 1.00| 0.33|    0.14|
|SYT3         |     8|  1.00|  2|  6|  1|   0|   1| 0.33| 1.00|    0.14|
|TRMU         |     9|  1.00|  5|  4|  1|   3|   1| 1.25| 4.00|    3.20|
|SMYD3        |    10|  1.00|  6|  4|  4|   2|   0| 1.50| 0.50|    2.00|
|AGAP1        |    10|  1.00|  3|  7|  2|   1|   0| 0.43| 0.50|    1.00|
|CYP26B1      |    10|  1.00|  2|  8|  2|   0|   0| 0.25| 0.00|    0.00|
|MEN1         |    10|  1.00|  4|  6|  3|   0|   1| 0.67| 0.33|    0.11|
|RB1          |    10|  1.00|  6|  4|  2|   2|   2| 1.50| 2.00|    2.33|
|MLYCD        |    10|  1.00|  5|  5|  4|   0|   1| 1.00| 0.25|    0.11|
|ASPDH        |    10|  1.00|  7|  3|  5|   0|   2| 2.33| 0.40|    0.25|
|EXOC6B       |    11|  1.00|  5|  6|  2|   2|   1| 0.83| 1.50|    2.12|
|MTFR2        |    11|  1.00|  4|  7|  2|   2|   0| 0.57| 1.00|    2.00|
|HIP1         |    11|  1.00|  4|  7|  1|   3|   0| 0.57| 3.00|    3.00|
|PRKCH        |    11|  1.00|  7|  4|  6|   1|   0| 1.75| 0.17|    1.00|
|ZEB1         |    12|  1.00|  9|  3|  5|   3|   1| 3.00| 0.80|    3.12|
|MAP4K2       |    13|  1.00|  8|  5|  3|   4|   1| 1.60| 1.67|    4.12|
|RASGRP2      |    13|  1.00| 10|  3|  4|   0|   6| 3.33| 1.50|    0.86|
|LRRC4B       |    14|  1.00|  7|  7|  5|   0|   2| 1.00| 0.40|    0.17|
|EPHA6        |    17|  1.00|  7| 10|  3|   2|   2| 0.70| 1.33|    2.15|
|OSGIN1       |    17|  1.00| 10|  7|  4|   4|   2| 1.43| 1.50|    4.18|
|GALNT5       |    18|  1.00| 14|  4|  8|   5|   1| 3.50| 0.75|    5.08|
|MBTPS1       |    18|  1.00| 11|  7|  8|   1|   2| 1.57| 0.38|    1.13|
|GGA3         |    18|  1.00| 12|  6|  5|   6|   1| 2.00| 1.40|    6.09|
|TTC38        |    18|  1.00|  8| 10|  4|   0|   4| 0.80| 1.00|    0.29|
|ARHGAP10     |    19|  1.00|  9| 10|  4|   5|   0| 0.90| 1.25|    5.00|
|SLC38A8      |    19|  1.00| 10|  9|  4|   4|   2| 1.11| 1.50|    4.15|
|TLR1         |    20|  1.00| 15|  5|  5|   6|   4| 3.00| 2.00|    6.40|
|FAM114A1     |    21|  1.00| 14|  7| 11|   3|   0| 2.00| 0.27|    3.00|
|PYGM         |    21|  1.00| 14|  7|  6|   6|   2| 2.00| 1.33|    6.15|
|NECAB2       |    21|  1.00| 12|  9|  5|   6|   1| 1.33| 1.40|    6.07|
|TLR6         |    22|  1.00| 16|  6| 14|   1|   1| 2.67| 0.14|    1.05|
|LPP          |    23|  1.00| 17|  6|  9|   7|   1| 2.83| 0.89|    7.07|
|TLR10        |    26|  1.00| 18|  8| 14|   3|   1| 2.25| 0.29|    3.05|
|GTSE1        |    26|  1.00| 18|  8| 13|   3|   2| 2.25| 0.38|    3.10|
|NRXN2        |    28|  1.00| 15| 13| 12|   2|   1| 1.15| 0.25|    2.04|
|CNTNAP4      |    28|  1.00| 14| 14|  7|   4|   3| 1.00| 1.00|    4.14|
|CDC42BPG     |    35|  1.00| 21| 14|  7|   8|   6| 1.50| 2.00|    8.29|
|ALK          |    36|  1.00| 18| 18|  9|   6|   3| 1.00| 1.00|    6.11|
|RTTN         |    39|  1.00| 28| 11| 18|   5|   5| 2.55| 0.56|    5.17|
|ABCA12       |    45|  1.00| 28| 17| 20|   4|   4| 1.65| 0.40|    4.11|

<br/>

##<div align="center">Site Frequency Spectrum (SFS)</div>##


<p align="justify">Com a recente expansão territorial de nossa espécie, as variantes comuns do genoma humano são, em sua maioria, mais antigas que a saída da África, e suas diferentes frequências entre populações são uma ferramenta valiosa na interpretação dos eventos que levaram à manutenção desses polimorfismos. Estudos recentes mostram que o impacto dessa expanção ao genoma humano foi acúmular mutações segregantes em baixas frequências (Brena; Lomullher). Neste trabalho se hipotetiza que as das variantes ligadas a sítios sob seleção aumentariam de frequência por efeito carona. Assim, o SFS comparando a janela formada ao redor dos sítios selecionados com o resto do genoma, deve apresentar diferença significante emum teste de comparação.<p> 
<p align="justify"> Se montou SFS comparando as regiões selecionada e o controle para as variáveis "Colding Sites" que amalgama todos os SNPs utilizados no estudo ( Pn e Ps) e "Probably Damaging" que compara as variantes anotadas pelo  PolyPhen como Pd1.<p> 

<br/>
**SNPs Codificadores ( Sinônimos e Não Sinônimos)**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.6 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>

<br/>
**Probably Damaging**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.9 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>
<br/>

**Probably Damaging com MAF maior que 0.1%**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive_MAFmaior0.001.png)
<div align="center"><sub>Fig.9 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs para variantes com MAFs maiores que 0.1%<sub></div>
<br/>


**Tabela de contingência**
<br/><p align="justify"> Se nossa hipótese estiver correta, a seleção positiva está permitindo a manutenção de variantes em sítios vizinhos por efeito carona. Desta forma, esperamos que ao excluir as variantes raras, que, como visto nos SFS estão presentes em grandes quantidades nas duas categorias, acentuaríamos as diferenças entre controle e a janela selecionada. Para testar se existe diferença  na composição de polimorfismos entre a janela selecionada e genoma, e, se os cortes iniciais de MAFs vão de encontro com nossa previsão, montamos tabelas de contingências para diferentes cortes iniciais de MAFs e expusemos os dados a um teste exato de Fisher. Como PnPs apresentou um resultado ainda pouco compreendido, aqui, montaremos as tabelas para as variantes Pd1 e vamos compara-las com o genoma utilizando a soma de Pb e Ps (Pneu) como variáveis que flutuam estocasticamente <p>
<br/>
**MAF maior que zero**
<br/>
   
|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 146     | 712      | 
|**Control**    | 29317   | 170530   |

*p-value = 0.0592*
<br/>
**MAF maior que 0.001**
<br/>

|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 56      | 348      | 
|**Control**    | 9443    | 86883   |

*p-value = 0.009128*
<br/>

**Conclusão parcial**
<br/><p align="justify">O teste exato de Fisher nos mostra que há diferença na composição de polimorfismo entre a janela selecionada e o controle genômico quando colocamos um corete inicial de MAF maior que 0.001. O que vai ao encontro de nossa espectativa em que mutações <p>

<br/><p align="justify"> Além da diversidade, algumas estatísticas também variam proporcionalmente conforme o tamanho da janela (Figura 2), indicando que a seleção natural influencia os sítios ligados. Mais especificamente, verificamos o Pn/Ps e o Pdel/Pneu, onde se pode perceber que as estatísticas se aproximam da média genômica em janelas maiores. <p>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/estatistica_janela_cumulativa.png)
<div align="center"><sub>Fig.2 PdelPneu e PnPs variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb a mais em n+1<sub></div>
<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/janelas_fixas.png)
<div align="center"><sub>Fig.4 Heretozigosidade, PdelPneu, PnPs e PHRED se distanciando do SNP HighD com duas janelas fixas de 39kb, janelas com sobreposição de 75%<sub></div>

<br/>
**Estatísticas em janela de 78kb**
<br/>

<p align="justify">Definido a janela, fizemos 3000 reamostragem com janelas de tamanhos iguais selecionadas ao acaso no genoma e as expomos as três estatísticas descritas anteriormente . Em seguida, verificamos onde, nessa distribuição de estatísticas, nossos dados estavam inseridos em uma análise de outlier (Figura 4).<p>

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/coding_region_positive.png)
<div align="center"><sub>Fig.5 Distribuição do resultado da Heterozigosidade, pdelpneu, pnps e PHRED para 3000 reamostragem de janelas de 78kb. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho. <sub></div>

<br/><p align="justify">Os resultados de PdelPneu vai ao encontro da previsão teórica, onde regiões adjacentes a sítios selecionados positivamente apresentariam um enriquecimento de variantes deletérias. Já PnPs , embora significante, apresentam resultados contrários aos que esperávamos, sendo necessário entender melhor seu significado. PHRED em janelas maiores (não apresentadas) se mostram significantemente diferentes do genoma, porém, se trata de uma análise de conservação filogenética onde se considera regiões excluídas nessas análises (íntrons, regiões intergenicas). É interessante verificar a captação de um sinal provocado pela seleção natural, porém será mais informativo quando realizada análise com todas regiões de interesse.<p>





<br/><p align="justify"> Os SFS como mostrado em estudos anteriores, apresentam um grande excesso de variantes raras, muitas vezes em cópia única e muitas poucas variantes comum ou fixadas na população. De forma geral, as duas classes seguem um padrão bastante semelhante. Alguns testes podem ser feitos para verificar se há diferença entre amostra e controle.<p>


<br/>
**Pn/Ps**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/variaveis.png)
<div align="center"><sub>Fig.10 Distribuição do resultado das variáveis Pn, Ps, Pd1, Pd2 e Pb para 3000 reamostragem de janelas de 78kb. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho. <sub></div>

<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/pd2_anlz.png)
<div align="center"><sub>Fig.11 Distribuição do resultado das variáveis Pn/Ps, Pdel/Pneu, Pdel/Pneu sem Pd2, Pdel/Pneu sem Pb e Pd1/Ps para 3000 reamostragem de janelas de 78kb. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho. <sub></div>