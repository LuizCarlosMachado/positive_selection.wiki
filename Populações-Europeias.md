


<div align="center"><h2>Análises Exploratórias de Populações Europeias</h2></div>


<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores, compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p><br/>

<p align="justify"> Aqui, montaremos diversos Site Frequency Spectrum (SFS) para observarmos o comportamento de variantes no genoma europeu. Para eleger as regiões sob seleção positiva, escolhemos os sítios altamente diferenciados entre europeus e africanos. Montamos  uma janela de 20 kb, formadas por 10 kb para cada lado dos loci selecionados e comparamos essas com outras janelas de mesmo tamanho retiradas do resto do genoma. No total, temos 22 genes e o número de SNPs variam nos cenários propostos. <br/><br/>

**Genes Selecionados nesta janela**
```{r}
"ABCA12"       "AGAP1"        "ARHGAP10"     "ATP1A1"       "ATP6V1H"      "CD226"       
"CELSR1"       "CNTNAP4"      "CYP26B1"      "DNAJB6"       "FOXP1"        "MTHFD2L"     
"NECAB2"       "OSGIN1"       "PDE7B"        "PYGM"         "RCBTB2"       "RP11-47I22.3"
"SF1"          "SMYD3"        "TLR1"         "ZEB1" 
```

#### SNPs Codificadores ( Sinônimos e Não Sinônimos)
<p align="justify">SFS formados por todos os SNPs em três cenários diferentes: 1) SFS utilizando LogMAF; 2) SFS utilizando MAF; 3) SFS utilizando MAFs acima de 1%, visando excluir variantes muito raras.<br/><br/>

#####Cenário 1.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_coding_positive.png)
<div align="center"><sub>Fig.1 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 10k comportando 296 SNPs<sub></div>

#####Cenário 2.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/seg_rodada/sfs_coding_positive.png)
<div align="center"><sub>Fig.2 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando MAF, janela de 10k comportando 296 SNPs<sub><br/></div>
 
#####Cenário 3.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/ter_rodada/sfs_coding_positive.png)
<div align="center"><sub>Fig.3 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu,usando MAFs maiores que 1%, janela de 10k comportando 59 SNPs<sub></div><br/>

<p align="justify">É importante ressaltar que o cenário 3, em todas as variáveis analisadas, o corte de frequência foi responsável por uma grande queda de SNPs selecionados (de 296 para 59), formando um cenário com poucas variantes. Quanto maior a janela, maior a diversidade se aproxima da média genômica, assim, ainda serão testadas diferentes tamanhos de janelas visando aumentar o número de SNPs sem que a diversidade atinja limites que prejudique nossa análise .<br/><br/>


#### Não-Sinônimos
<p align="justify">SFS formados por SNPs não-sinônimos em três cenários diferentes: 1) SFS utilizando LogMAF; 2) SFS utilizando MAF; 3) SFS utilizando MAFs acima de 1%, visando excluir variantes muito raras.<br/><br/>

##### Cenário 1.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_non_synonymous_positive.png)
<div align="center"><sub>Fig.1 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 10k comportando 296 SNPs<sub></div><br/>

#####Cenário 2.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/seg_rodada/sfs_non_synonymous_positive.png)
<div align="center"><sub>Fig.2 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando MAF, janela de 10k comportando 296 SNPs<sub></div><br/>
 
 
#####Cenário 3.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/ter_rodada/sfs_non_synonymous_positive.png)
<div align="center"><sub>Fig.3 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu,usando MAFs maiores que 1%, janela de 10k comportando 59 SNPs<sub></div><br/>


#### Sinônimos
<p> SFS formados por SNPs sinônimos em três cenários diferentes: 1) SFS utilizando LogMAF; 2) SFS utilizando MAF; 3) SFS utilizando MAFs acima de 1%, visando excluir variantes muito raras.<br/></div><br/>

##### Cenário 1.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_synonymous_positive.png)
<div align="center"><sub>Fig.1 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 10k comportando 296 SNPs<sub></div><br/>

#####Cenário 2.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/seg_rodada/sfs_synonymous_positive.png)
<div align="center"><sub>Fig.2 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando MAF, janela de 10k comportando 296 SNPs<sub></div><br/>
 
#####Cenário 3.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/ter_rodada/sfs_synonymous_positive.png)
<div align="center"><sub>Fig.3 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu,usando MAFs maiores que 1%, janela de 10k comportando 59 SNPs<sub></div><br/>

**Conclusão parcial**
<p align="justify">Aparentemente os SFS das amostras e dos controles não apresentam grandes diferenças, sendo necessários alguns testes para determinar se a seleção positiva está afetando as regiões vizinhas dos loci selecionados. Estratégias para verificar a diferença entre os histogramas serão discutidas na próxima seção deste documento.<p><br/>

 
#### Tarefas para se discutir em reunião

<p align="justify">Para próxima semana, quais passos seguir? Segue lista de tarefas que acredito serem importantes para esta etapa<p> 

- Criar um sumário dos dados, afim de facilitar a observação padrões claros nas amostras, que algumas vezes se perdem nas análises (algo parecido com a tabela que o Jonatas criou, contendo o número das variáveis para todas as populações)
- montar uma tabela de contingência, contendo variantes sinônimas e não-sinônimas, e testar se existe diferença na distribuiçao dessas variantes entre controle e amostra, para diferentes cortes de MAF e tamanhos de janelas, utilizando o teste de fisher
- Refazer as análises com outras regiões e populações, seguindo Colonna ou pesquisando genes selecionados positivamente em diferentes partes do mundo.


**Summary load dos genes da janela (30kb)**
<p align="justify">As anotações do PolyPhen determinam um SNP não-sinônimo (Pn) como:  probably damaging (Pd1) , "possibly damaging" (Pd2) ou  "benign (Pb).  A soma das três anotações dividido pelos sítios não-sinônimos (PdbPn), permite saber quanto de seus SNPs estão anotados pelo PolyPhen. O sumário abaixo contém 34 genes com PdbPn = 1 e 1 gene (CELSR1) com PdbPn = 0.98, formando um conjunto de SNPs altamente anotados pelo PolyPhen.<p><br/>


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




---------------------------------------------------------------------------------------------------------------

<table>
  <tr>
    <th>CHR</th>
    <th>POS</th>
    <th>GeneName</th>
    <th>POP</th>
    <th>Consequencetotranscript</th>
  </tr>
  <tr>
    <td>1</td>
    <td>116935068</td>
    <td>ATP1A1</td>
    <td>EUR</td>
    <td>downstream_gene_variant;intron_variant;</td>
  </tr>
  <tr>
    <td>14</td>
    <td>62038307</td>
    <td>na</td>
    <td>EUR</td>
    <td>intron_variant;NMD_transcript_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>4</td>
    <td>38803255</td>
    <td>TLR1</td>
    <td>EUR</td>
    <td>intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>2</td>
    <td>215975232</td>
    <td>ABCA12</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>16</td>
    <td>76523792</td>
    <td>CNTNAP4</td>
    <td>EUR</td>
    <td>intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>15</td>
    <td>34258834</td>
    <td>AVEN</td>
    <td>EUR</td>
    <td>intron_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>22</td>
    <td>46771921</td>
    <td>CELSR1</td>
    <td>EUR</td>
    <td>intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>2</td>
    <td>72368190</td>
    <td>CYP26B1</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>10</td>
    <td>31786137</td>
    <td>ZEB1</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>7</td>
    <td>75238617</td>
    <td>HIP1</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>13</td>
    <td>72272535</td>
    <td>DACH1</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>18</td>
    <td>67624554</td>
    <td>CD226</td>
    <td>EUR</td>
    <td>intron_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>4</td>
    <td>148820303</td>
    <td>ARHGAP10</td>
    <td>EUR</td>
    <td>intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>16</td>
    <td>84007565</td>
    <td>NECAB2</td>
    <td>EUR</td>
    <td>intron_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>4</td>
    <td>75036044</td>
    <td>MTHFD2L</td>
    <td>EUR</td>
    <td>intron_variant;NMD_transcript_variant;</td>
  </tr>
  <tr>
    <td>2</td>
    <td>29980408</td>
    <td>ALK</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>6</td>
    <td>136516257</td>
    <td>PDE7B</td>
    <td>EUR</td>
    <td>3_prime_UTR_variant;intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>13</td>
    <td>49067103</td>
    <td>RCBTB2</td>
    <td>EUR</td>
    <td>intron_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>1</td>
    <td>246074181</td>
    <td>SMYD3</td>
    <td>EUR</td>
    <td>intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>3</td>
    <td>188675732</td>
    <td>TPRG1</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>3</td>
    <td>188703960</td>
    <td>TPRG1</td>
    <td>EUR</td>
    <td>downstream_gene_variant;intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>7</td>
    <td>157197114</td>
    <td>DNAJB6</td>
    <td>EUR</td>
    <td>intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>11</td>
    <td>19620227</td>
    <td>NAV2</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>7</td>
    <td>146401434</td>
    <td>CNTNAP2</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>11</td>
    <td>64532579</td>
    <td>SF1</td>
    <td>EUR</td>
    <td>3_prime_UTR_variant;downstream_gene_variant;NMD_transcript_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>8</td>
    <td>54704553</td>
    <td>ATP6V1H</td>
    <td>EUR</td>
    <td>downstream_gene_variant;intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
  </tr>
  <tr>
    <td>2</td>
    <td>158126458</td>
    <td>GALNT5</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>19</td>
    <td>51062940</td>
    <td>LRRC4B</td>
    <td>EUR</td>
    <td>intron_variant;upstream_gene_variant;</td>
  </tr>
  <tr>
    <td>17</td>
    <td>73349497</td>
    <td>GRB2</td>
    <td>EUR</td>
    <td>intron_variant;nc_transcript_variant;</td>
  </tr>
  <tr>
    <td>3</td>
    <td>71088268</td>
    <td>FOXP1</td>
    <td>EUR</td>
    <td>downstream_gene_variant;intron_variant;NMD_transcript_variant;</td>
  </tr>
  <tr>
    <td>2</td>
    <td>236886196</td>
    <td>AGAP1</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
  <tr>
    <td>3</td>
    <td>96610897</td>
    <td>EPHA6</td>
    <td>EUR</td>
    <td>intron_variant;</td>
  </tr>
</table>