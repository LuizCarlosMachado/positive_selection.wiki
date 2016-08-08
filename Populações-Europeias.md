


<div align="center"><h2>Análises Exploratórias de Populações Europeias</h2></div>


<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores, compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>


<p align="justify">Sob o modelo de varredura seletiva, um alelo selecionado positivamente aumenta de frequência de modo que sua ascensão varre (i.e. diminui) a variação em sítios neutros ligados, reduzindo a diversidade adjacente dentro da população. Assim, a primeira etapa de nossos estudo, foi verificar se nossos dados vão ao encontro a essa previsão teórica. Para isso, a partir dos sítios europeus anotados por Colonna, montamos janelas de tamanhos distintos e medimos a diversidade média dessas janelas e as comparamos com a média da diversidade do genoma. <br/><br/>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/heterozigosidade.png)
<div align="center"><sub>Fig.1 Heterosigosidade média por janela, janela de 100k comportando 660 SNPs<sub></div><br/>


<p align="justify"> Para eleger as regiões sob seleção positiva, escolhemos os sítios altamente diferenciados entre europeus e africanos. Montamos  uma janela de 60 kb, formadas por 30 kb para cada lado dos loci selecionados e comparamos essas com outras janelas de mesmo tamanho retiradas do resto do genoma. Com essa janela, trabalhamos com 660 SNPs compondo 35 genes. <br/><br/>


**Genes Selecionados nesta janela**
```{r}
"AL136376.1"   "ATP1A1"       "SMYD3"        "CYP26B1"      "GALNT5"              
"FOXP1"        "AC093677.1"   "ARHGAP10"     "MTHFD2L"      "TLR1"               
"TLR6"         "PDE7B"        "DNAJB6"       "HIP1"         "ATP6V1H"             
"MAP4K2"       "PYGM"         "RASGRP2"      "SF1"          "DACH1"              
"RCBTB2"       "PRKCH"        "RP11-47I22.3" "RP11-47I22.4" "CNTNAP4"      
"OSGIN1"       "RP11-505K9.4" "LRRC4B"       "CELSR1"       "TRMU"     
"EPHA6"        "TLR10"        "ZEB1"         "RB1"          "NECAB2"
```

### Site Frequency Spectrum
<p align="justify">Aqui, montaremos diversos Site Frequency Spectrum (SFS) para observarmos o comportamento de variantes no genoma europeu para diferentes variáveis.<br/><br/> 


#### SNPs Codificadores ( Sinônimos e Não Sinônimos)

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_coding_positive.png)
<div align="center"><sub>Fig.1 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div>


#### Não-Sinônimos
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_non_synonymous_positive.png)
<div align="center"><sub>Fig.2 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div><br/>

#### Sinônimos
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_synonymous_positive.png)
<div align="center"><sub>Fig.3 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div><br/>

#### Probably Damaging
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.4 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 60k comportando 490 SNPs<sub></div><br/>

### Estatísticas gerais 
#### Violin Plot

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/coding_region_positive.png)
<div align="center"><sub>Fig.5 Comparações entre a janela selecionada e controle para diversas estatísticas<sub></div><br/>
 
#### Summary load dos genes da janela (30kb)

<p align="justify">As anotações do PolyPhen determinam um SNP não-sinônimo (Pn) como:  probably damaging (Pd1) , "possibly damaging" (Pd2) ou  "benign (Pb).  A soma das três anotações dividido pelos sítios não-sinônimos (PdbPn), permite saber quanto de seus SNPs estão anotados pelo PolyPhen. O sumário abaixo contém 21 genes com PdbPn = 1 e 1 gene (CELSR1) com PdbPn = 0.98, formando um conjunto de SNPs altamente anotados pelo PolyPhen. Para chegarmos a esse conjunto de genes excluímos dos 35 totais aqueles que apresentavam menos de 4 SNPs.<p><br/>


|GeneName | n_snp| pn| ps| pb| pd1| pd2| pnps| pdpb| pdelpneu| PHRED|
|:--------|-----:|--:|--:|--:|---:|---:|----:|----:|--------:|-----:|
|CELSR1   |   101| 50| 51| 26|  14|   9| 0.98| 0.88|     0.30| 12.21|
|ATP6V1H  |     6|  5|  1|  4|   1|   0| 5.00| 0.25|     0.20| 18.91|
|FOXP1    |     8|  4|  4|  1|   2|   1| 1.00| 3.00|     0.60| 14.98|
|TRMU     |     9|  5|  4|  1|   3|   1| 1.25| 4.00|     0.80| 18.35|
|SMYD3    |    10|  6|  4|  4|   2|   0| 1.50| 0.50|     0.25| 13.69|
|RB1      |    10|  6|  4|  2|   2|   2| 1.50| 2.00|     0.67| 19.15|
|HIP1     |    11|  4|  7|  1|   3|   0| 0.57| 3.00|     0.38| 16.05|
|PRKCH    |    11|  7|  4|  6|   1|   0| 1.75| 0.17|     0.10| 16.58|
|ZEB1     |    12|  9|  3|  5|   3|   1| 3.00| 0.80|     0.50| 13.96|
|MAP4K2   |    13|  8|  5|  3|   4|   1| 1.60| 1.67|     0.62| 19.74|
|RASGRP2  |    13| 10|  3|  4|   0|   6| 3.33| 1.50|     0.86| 21.80|
|LRRC4B   |    14|  7|  7|  5|   0|   2| 1.00| 0.40|     0.17| 11.15|
|EPHA6    |    17|  7| 10|  3|   2|   2| 0.70| 1.33|     0.31| 14.73|
|OSGIN1   |    17| 10|  7|  4|   4|   2| 1.43| 1.50|     0.55| 15.07|
|GALNT5   |    18| 14|  4|  8|   5|   1| 3.50| 0.75|     0.50| 15.67|
|ARHGAP10 |    19|  9| 10|  4|   5|   0| 0.90| 1.25|     0.36| 16.38|
|TLR1     |    20| 15|  5|  5|   6|   4| 3.00| 2.00|     1.00| 14.97|
|PYGM     |    21| 14|  7|  6|   6|   2| 2.00| 1.33|     0.62| 20.97|
|NECAB2   |    21| 12|  9|  5|   6|   1| 1.33| 1.40|     0.50| 13.58|
|TLR6     |    22| 16|  6| 14|   1|   1| 2.67| 0.14|     0.10|  6.70|
|TLR10    |    26| 18|  8| 14|   3|   1| 2.25| 0.29|     0.18|  9.82|
|CNTNAP4  |    28| 14| 14|  7|   4|   3| 1.00| 1.00|     0.33| 13.41|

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