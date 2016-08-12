


<div align="center"><h2>Análises Exploratórias de Populações Europeias</h2></div>


<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>

*Análise exploratória para tamanho da janela*

<p align="justify">Sob o modelo de varredura seletiva, um alelo selecionado positivamente aumenta de frequência de modo que sua ascensão varre (i.e. diminui) a variação em sítios neutros ligados, reduzindo a diversidade adjacente dentro da população. Assim, a primeira etapa de nossos estudo, foi verificar se os sítios fornecidos na lista de Colonna estão de acordo com essa previsão. Para tanto, escolhemos os sítios altamente diferenciados entre europeus e africanos, montamos janelas de diversos tamanhos flanqueando os loci apontados, medimos a diversidade média para cada classe dessas janelas e as comparamos com a média da diversidade do genoma.<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/heterozigosidade.png)
<div align="center"><sub>Fig.1 Heterosigosidade média por janela, janela de 100k comportando 660 SNPs<sub></div>

<br/><p align="justify"> Há uma queda na diversidade nas menores janelas, ou seja, na região mais próximas aos sítios selecionados (Figura 1). Considerando a variação no tamanho da janela, a partir de 39kb a diferença entre a média genômica e a média da diversidade da janela não são  significativamente diferentes e a partir de uma janela de 2200kb a diversidade atinge numericamente a média genômica. É importante notar que em uma janela de 40kb, ou seja, a essa distância do sítio selecionado, 50% da diferença da diversidade genômica com a diversidade do sítio sob seleção já foi atingida (Figura 2).<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/heterozigosidade_xlim200.png)
<div align="center"><sub>Fig.2 Foco da Heterosigosidade por janela em menores distâncias<sub></div>


<br/><p align="justify"> Para eleger as regiões sob seleção positiva, escolhemos os sítios altamente diferenciados entre europeus e africanos. Montamos  uma janela de 60 kb, formadas por 30 kb para cada lado dos loci selecionados e comparamos essas com outras janelas de mesmo tamanho retiradas do resto do genoma. Com essa janela, trabalhamos com 660 SNPs compondo 35 genes. <p><br/>


**Genes Selecionados nesta janela**
```{r}
[1] "AL136376.1"   "ATP1A1"       "SMYD3"        "CYP26B1"      "EXOC6B"      
 [6] "GALNT5"       "EPHA6"        "FOXP1"        "AC093677.1"   "ARHGAP10"    
[11] "MTHFD2L"      "TLR1"         "TLR10"        "TLR6"         "MTFR2"       
[16] "PDE7B"        "DNAJB6"       "HIP1"         "ATP6V1H"      "ZEB1"        
[21] "MAP4K2"       "PYGM"         "RASGRP2"      "SF1"          "DACH1"       
[26] "RB1"          "RCBTB2"       "PRKCH"        "RP11-47I22.3" "RP11-47I22.4"
[31] "AVEN"         "CNTNAP4"      "NECAB2"       "OSGIN1"       "RP11-505K9.4"
[36] "GRB2"         "LRRC4B"       "CELSR1"       "TRMU"    
```
###Diversas estatísticas em diferentes tamanhos de janelas

<p align="justify">O segundo passo de nosso estudo foi realizar “um experimento” semelhante ao anterior. Verificamos com se comportam diversas estatísticas conforme se aumenta a distância do locus selecionado (Figura 3). Verificamos o Pn/Ps, ou seja, uma simples divisão de contagem entre polimorfismos não-sinônimos (Pn) e sinônimos (Ps). O PdelPneu, onde seguimos anotações do PolyPhen, uma  ferramenta que prediz o possível impacto de uma substituição de aminoácidos na estrutura e a função da proteína, onde Pdel é formado pelos SNPs não-sinônimos categorizados como “Probably Damaging”, e Pneu, a soma dos também não-sinônimos “Possibly Damaging”e “Benign” com as variantes sinônimas. Assim, focaremos nossas analises na possível manutenção de SNPs com maior probabilidade de causarem dano. Também calculamos o PHRED, uma medida escalonada de C-score classifica uma variante em relação a todas as substituições possíveis do genoma humano ( eu preciso ler com atenção o artigo do CADD e definir melhor PHRED).<p><br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/estatistica_por_janela.png)
<div align="center"><sub>Fig.3 Heretozigosidade, PdelPneu, PnPs e PHRED em diferentes tamanhos de janelas<sub></div>

<br/><p align="justify">Na figura 3 podemos perceber que todas as estatísticas se aproximam da média genômica conforme se distanciam da região selecionada. As três medidas mostram como a seleção positiva perturbou longas distâncias do genoma.<p><br/>
<p align="justify">A janela de 78 kb apresentou desvio significante da média genômica para a heterozigosidade. Resolvemos então observar como se comportam as outras estatísticas nessa janela (Figura 4).<p><br/>



![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/coding_region_positive.png)
<div align="center"><sub>Fig.4 Comparações entre a janela selecionada e controle para diversas estatísticas<sub></div>


<br/>
### Site Frequency Spectrum
<p align="justify">Aqui, montaremos diversos Site Frequency Spectrum (SFS) para observarmos o comportamento de variantes no genoma europeu para diferentes variáveis.<br/><br/> 


#### SNPs Codificadores ( Sinônimos e Não Sinônimos)

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_coding_positive.png)
<div align="center"><sub>Fig.5 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div>

<br/>
#### Não-Sinônimos
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_non_synonymous_positive.png)
<div align="center"><sub>Fig.6 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div><br/>

#### Sinônimos
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_synonymous_positive.png)
<div align="center"><sub>Fig.7 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div><br/>

#### Probably Damaging
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.8 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div><br/>

### Estatísticas gerais 

#### Summary load dos genes da janela (78kb)

<p align="justify">As anotações do PolyPhen determinam um SNP não-sinônimo (Pn) como:  "Probably Damaging" (Pd1) , "Possibly Damaging" (Pd2) ou  "Benign" (Pb).  A soma das três anotações dividido pelos sítios não-sinônimos (PdbPn), permite saber quanto de seus SNPs estão anotados pelo PolyPhen. O sumário abaixo contém 35 genes com PdbPn = 1 e 1 gene (CELSR1) com PdbPn = 0.98, formando um conjunto de SNPs altamente anotados pelo PolyPhen.<p><br/>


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



#### Tabela de contingência
<p align="justify"> Com a recente expansão territorial de nossa espécie, as variantes comuns do genoma humano são, em sua maioria, mais antigas que a saída da África, e suas diferentes frequências entre populações são uma ferramenta valiosa na interpretação dos eventos que levaram à manutenção desses polimorfismos.  Se nossa hipótese estiver correta, a seleção positiva está permitindo a manutenção de variantes em sítios vizinhos por efeito carona. Desta forma, esperamos que ao excluir as variantes raras, que, como visto nos SFS estão presentes em grandes quantidades nas duas categorias, acentuaríamos as diferenças entre controle e a janela selecionada. Para testar se existe diferença  na composição de polimorfismos entre a janela selecionada e genoma, e, se os cortes iniciais de MAFs vão de encontro com nossa previsão, montamos tabelas de contingências para diferentes cortes iniciais de MAFs e expusemos os dados a um teste exato de Fisher. <p><br/>

**MAF maior que zero**
         
|               | **Pn**  | **Ps**  | 
|:-------------:|:-------:|:-------:| 
|**Positive**   | 276     | 214     | 
|**Control**    | 137985  | 91915   |

*p-value = 0.09673*

**MAF maior que 0.001**

|               | **Pn**  | **Ps**  | 
|:-------------:|:-------:|:-------:|
|**Positive**   | 276     | 214     |
|**Control**    | 137985  | 91915   |

*p-value = 0.3525*

**MAF maior que 0.05**

|               | **Pn**  | **Ps**  | 
|:-------------:|:-------:|:-------:|
|**Positive**   | 46      | 49      |
|**Control**    | 28545   | 27888   |

*p-value = 0.2493*

**Conclusão parcial**

<p align="justify">O teste exato de Fisher nos mostra que não há diferença na composição de polimorfismo entre a janela selecionada e o controle genômico. As estatísticas utilizadas no violin plot também descartam o acúmulo de variantes deletérias na região de estudo. Podemos ter a ausência do efeito de seleção positiva nas variantes vizinhas, ausência real ou ausência  para as estatísticas utilizada nesse estudo.<p>
<p align="justify">Outra possibilidade, é que a janela montada, com base nos dados de Colonna, não corresponda a variantes com forte seleção positiva. Essa segunda opção pode ser um erro meu, ao manipular erroneamente os dados da Colonna, ou, seus dados não sejam os ideias para responder nossa pergunta. <p><br/>