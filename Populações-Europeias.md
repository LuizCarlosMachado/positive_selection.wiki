




<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>

**Análise exploratória para diferentes tamanhos de janela**

<p align="justify">Sob o modelo de varredura seletiva, um alelo selecionado positivamente aumenta de frequência de modo que sua ascensão varre (i.e. diminui) a variação em sítios neutros ligados, reduzindo a diversidade adjacente dentro da população. Assim, a primeira etapa de nossos estudo, foi verificar se os sítios fornecidos na lista de Colonna estão de acordo com essa previsão. Para tanto, escolhemos os sítios altamente diferenciados entre europeus e africanos, montamos janelas de diversos tamanhos flanqueando os loci apontados, medimos a diversidade média para cada classe dessas janelas e as comparamos com a média da diversidade do genoma.<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/heterozigosidade.png)
<div align="center"><sub>Fig.1 Heterosigosidade variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb<sub></div>

<br/><p align="justify"> Há uma queda na diversidade nas menores janelas, ou seja, na região mais próximas aos sítios selecionados (Figura 1). Considerando a variação no tamanho da janela, a partir de 78kb a diferença entre a média genômica e a média da diversidade da janela não são  significativamente diferentes e a partir de uma janela de 2200kb a diversidade atinge numericamente a média genômica. É importante notar que em uma janela de 80kb, ou seja, a essa distância do sítio selecionado, 50% da diferença da diversidade genômica com a diversidade do sítio sob seleção já foi atingida (Figura 2).<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/heterozigosidade_xlim200.png)
<div align="center"><sub>Fig.2 Heterosigosidade por janela com menor número de janelas. Linha vertical pontilhada marca a janela de 78, onde a Heterosigosidade passa a não ser mais significantemente menor que a média genômica <sub></div>

<br/><p align="justify"> Além da diversidade, algumas estatísticas também variam proporcionalmente conforme o tamanho da janela (Figura 3), indicando  que a seleção natural no sítio de interesse influencia diferentemente regiões mais próximas do que regiões mais distantes do sítio. Mais especificamente, verificamos o Pn/Ps, ou seja, a divisão de contagem entre polimorfismos não-sinônimos (Pn) e sinônimos (Ps); o Pdel/Pneu, para o qual seguimos anotações do PolyPhen, uma  ferramenta que prediz o possível impacto de uma substituição de aminoácidos na estrutura e a função da proteína, onde Pdel = SNPs não-sinônimos categorizados como “Probably Damaging”, e Pneu = a soma dos não-sinônimos “Possibly Damaging”e “Benign” com as variantes sinônimas. Deixando somente os SNPs náo-sinonimos no numerador, focaremos nossas analises na possível manutenção de SNPs com maior probabilidade de causarem dano. Também calculamos o PHRED, uma medida escalonada de C-score que classifica uma variante em relação a todas as substituições possíveis do genoma humano ( eu preciso ler com atenção o artigo do CADD e definir melhor PHRED). Todas as estatísticas se aproximam da média genômica conforme se distanciam da região selecionada (Figura 3). As três medidas mostram como a seleção positiva perturbou longas distâncias do genoma. <p>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/estatistica_por_janela.png)
<div align="center"><sub>Fig.3 Heretozigosidade, PdelPneu, PnPs e PHRED variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb a mais em n+1<sub></div>
<br/>
**Definindo a janela**
<br/><p align="justify">Considerando que a metade da perda da diversidade está contida nas primeiras 39 kb (i.e. janelas com até este tamanho), que a partir desse tamanho de janela a diversidade não é mais significantemente diferente da média genômica e que o tamanho da janela influencia nas estatísticas calculadas, para as próximas etapas foi adotada a janela de 39kb. Esses sítios ainda passaram por um filtro confiança seguindo as anotações do PolyPhen, que determinam um SNP não-sinônimo (Pn) como:  "Probably Damaging" (Pd1) , "Possibly Damaging" (Pd2) ou  "Benign" (Pb).  A soma das três anotações dividido pelos sítios não-sinônimos (PdbPn), permite saber quanto de seus SNPs estão anotados pelo PolyPhen. O sumário abaixo contém 35 genes com PdbPn = 1 e 1 gene (CELSR1) com PdbPn = 0.98, formando um conjunto de 520 SNPs altamente anotados pelo PolyPhen, os quais trabalharemos nas análises a seguir.<p>
<br/>
**Summary load dos genes da janela (78kb)**
<br/>

|GeneName     | n_snp| pdbpn| pn| ps| pb| pd1| pd2| pnps| pdpb| pd1pneu| PHRED|  htz|
|:------------|-----:|-----:|--:|--:|--:|---:|---:|----:|----:|-------:|-----:|----:|
|CELSR1       |   101|  0.98| 50| 51| 26|  14|   9| 0.98| 0.88|    0.16| 12.21| 0.04|
|DACH1        |     4|  1.00|  3|  1|  3|   0|   0| 3.00| 0.00|    0.00| 13.81| 0.00|
|RP11-47I22.4 |     4|  1.00|  2|  2|  1|   0|   1| 1.00| 1.00|    0.00| 18.37| 0.06|
|PDE7B        |     6|  1.00|  3|  3|  2|   1|   0| 1.00| 0.50|    0.20|  9.26| 0.00|
|ATP6V1H      |     6|  1.00|  5|  1|  4|   1|   0| 5.00| 0.25|    0.20| 18.91| 0.00|
|ATP1A1       |     7|  1.00|  2|  5|  2|   0|   0| 0.40| 0.00|    0.00| 15.39| 0.02|
|MTHFD2L      |     7|  1.00|  3|  4|  1|   1|   1| 0.75| 2.00|    0.17| 16.98| 0.00|
|RCBTB2       |     7|  1.00|  3|  4|  2|   0|   1| 0.75| 0.50|    0.00| 14.34| 0.00|
|AVEN         |     7|  1.00|  3|  4|  1|   2|   0| 0.75| 2.00|    0.40| 14.11| 0.01|
|FOXP1        |     8|  1.00|  4|  4|  1|   2|   1| 1.00| 3.00|    0.33| 14.98| 0.00|
|TRMU         |     9|  1.00|  5|  4|  1|   3|   1| 1.25| 4.00|    0.50| 18.35| 0.03|
|SMYD3        |    10|  1.00|  6|  4|  4|   2|   0| 1.50| 0.50|    0.25| 13.69| 0.07|
|CYP26B1      |    10|  1.00|  2|  8|  2|   0|   0| 0.25| 0.00|    0.00|  9.04| 0.04|
|MEN1         |    10|  1.00|  4|  6|  3|   0|   1| 0.67| 0.33|    0.00| 14.09| 0.05|
|RB1          |    10|  1.00|  6|  4|  2|   2|   2| 1.50| 2.00|    0.25| 19.15| 0.00|
|EXOC6B       |    11|  1.00|  5|  6|  2|   2|   1| 0.83| 1.50|    0.22| 14.16| 0.05|
|MTFR2        |    11|  1.00|  4|  7|  2|   2|   0| 0.57| 1.00|    0.22| 14.61| 0.01|
|HIP1         |    11|  1.00|  4|  7|  1|   3|   0| 0.57| 3.00|    0.38| 16.05| 0.07|
|PRKCH        |    11|  1.00|  7|  4|  6|   1|   0| 1.75| 0.17|    0.10| 16.58| 0.05|
|ZEB1         |    12|  1.00|  9|  3|  5|   3|   1| 3.00| 0.80|    0.33| 13.96| 0.01|
|MAP4K2       |    13|  1.00|  8|  5|  3|   4|   1| 1.60| 1.67|    0.44| 19.74| 0.00|
|RASGRP2      |    13|  1.00| 10|  3|  4|   0|   6| 3.33| 1.50|    0.00| 21.80| 0.01|
|LRRC4B       |    14|  1.00|  7|  7|  5|   0|   2| 1.00| 0.40|    0.00| 11.15| 0.07|
|EPHA6        |    17|  1.00|  7| 10|  3|   2|   2| 0.70| 1.33|    0.13| 14.73| 0.01|
|OSGIN1       |    17|  1.00| 10|  7|  4|   4|   2| 1.43| 1.50|    0.31| 15.07| 0.05|
|GALNT5       |    18|  1.00| 14|  4|  8|   5|   1| 3.50| 0.75|    0.38| 15.67| 0.03|
|ARHGAP10     |    19|  1.00|  9| 10|  4|   5|   0| 0.90| 1.25|    0.36| 16.38| 0.01|
|SLC38A8      |    19|  1.00| 10|  9|  4|   4|   2| 1.11| 1.50|    0.27| 14.55| 0.04|
|TLR1         |    20|  1.00| 15|  5|  5|   6|   4| 3.00| 2.00|    0.43| 14.97| 0.08|
|PYGM         |    21|  1.00| 14|  7|  6|   6|   2| 2.00| 1.33|    0.40| 20.97| 0.01|
|NECAB2       |    21|  1.00| 12|  9|  5|   6|   1| 1.33| 1.40|    0.40| 13.58| 0.04|
|TLR6         |    22|  1.00| 16|  6| 14|   1|   1| 2.67| 0.14|    0.05|  6.70| 0.08|
|TLR10        |    26|  1.00| 18|  8| 14|   3|   1| 2.25| 0.29|    0.13|  9.82| 0.13|
|CNTNAP4      |    28|  1.00| 14| 14|  7|   4|   3| 1.00| 1.00|    0.17| 13.41| 0.04|
|ALK          |    36|  1.00| 18| 18|  9|   6|   3| 1.00| 1.00|    0.20| 15.28| 0.08|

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

<br/>
**Site Frequency Spectrum**

<br/><p align="justify">Aqui, montaremos diversos Site Frequency Spectrum (SFS) para observarmos o comportamento de variantes no genoma europeu para diferentes variáveis.<p>

<br/>
**SNPs Codificadores ( Sinônimos e Não Sinônimos)**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_coding_positive.png)
<div align="center"><sub>Fig.6 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>



<br/>
**Não-Sinônimos**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_non_synonymous_positive.png)
<br/><div align="center"><sub>Fig.7 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>
<br/>
**Sinônimos**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_synonymous_positive.png)
<div align="center"><sub>Fig.8 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>

<br/>
**Probably Damaging**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.9 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>


<br/><p align="justify"> Os SFS como mostrado em estudos anteriores, apresentam um grande excesso de variantes raras, muitas vezes em cópia única e muitas poucas variantes comum ou fixadas na população. De forma geral, as duas classes seguem um padrão bastante semelhante. Alguns testes podem ser feitos para verificar se há diferença entre amostra e controle.<p>

<br/>
**Tabela de contingência**
<br/><p align="justify"> Com a recente expansão territorial de nossa espécie, as variantes comuns do genoma humano são, em sua maioria, mais antigas que a saída da África, e suas diferentes frequências entre populações são uma ferramenta valiosa na interpretação dos eventos que levaram à manutenção desses polimorfismos.  Se nossa hipótese estiver correta, a seleção positiva está permitindo a manutenção de variantes em sítios vizinhos por efeito carona. Desta forma, esperamos que ao excluir as variantes raras, que, como visto nos SFS estão presentes em grandes quantidades nas duas categorias, acentuaríamos as diferenças entre controle e a janela selecionada. Para testar se existe diferença  na composição de polimorfismos entre a janela selecionada e genoma, e, se os cortes iniciais de MAFs vão de encontro com nossa previsão, montamos tabelas de contingências para diferentes cortes iniciais de MAFs e expusemos os dados a um teste exato de Fisher. Como PnPs apresentou um resultado ainda pouco compreendido, aqui, montaremos as tabelas para as variantes Pd1 e vamos compara-las com o genoma utilizando Pd2, Pb e Ps (Pneu) como variáveis que flutuam estocasticamente <p>
<br/>
**MAF maior que zero**
<br/>
         
|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 85      | 426      | 
|**Control**    | 29386   | 192683   |

*p-value = 0.02622*
<br/>
**MAF maior que 0.001**
<br/>

|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 31      | 202      | 
|**Control**    | 9472    | 106301   |

*p-value = 0.007944*
<br/>
**MAF maior que 0.02**
<br/>

|               | ** Pd1**| **Pneu** |  
|:-------------:|:-------:|:--------:| 
|**Positive**   | 22      | 161      |
|**Control**    | 6724    | 77831    |

*p-value = 0.05383*

<br/>
**Conclusão parcial**
<br/><p align="justify">O teste exato de Fisher nos mostra que há diferença na composição de polimorfismo entre a janela selecionada e o controle gnômico, em MAF > 0.02 vemos uma queda muito acentuada de SNPs que podem interferir na análise. As estatísticas utilizadas no violin plot também apontam para a mesma direção. Tendo como ressalva o pnps. Esse teremos que trabalhar mais em sua compreensão<p>

<br/>
**Pn/Ps**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/variaveis.png)
<div align="center"><sub>Fig.10 Distribuição do resultado das variáveis Pn, Ps, Pd1, Pd2 e Pb para 3000 reamostragem de janelas de 78kb. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho. <sub></div>

<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/pd2_anlz.png)
<div align="center"><sub>Fig.11 Distribuição do resultado das variáveis Pn/Ps, Pdel/Pneu, Pdel/Pneu sem Pd2, Pdel/Pneu sem Pb e Pd1/Ps para 3000 reamostragem de janelas de 78kb. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho. <sub></div>