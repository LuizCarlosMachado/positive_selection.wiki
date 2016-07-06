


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




------------------------------------------------------------------------------------------------------------------------


<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-yw4l">LEV</th>
    <th class="tg-yw4l">CHR</th>
    <th class="tg-yw4l">POS</th>
    <th class="tg-yw4l">CV</th>
    <th class="tg-yw4l">VT</th>
    <th class="tg-yw4l">VLENGTH</th>
    <th class="tg-yw4l">GeneStart_bp</th>
    <th class="tg-yw4l">GeneEnd_bp</th>
    <th class="tg-yw4l">EnsemblGeneID</th>
    <th class="tg-yw4l">HGNCsymbol</th>
    <th class="tg-yw4l">GeneBiotype</th>
    <th class="tg-yw4l">MIMMorbidAccession</th>
    <th class="tg-yw4l">Consequencetotranscript</th>
    <th class="tg-yw4l">VariationName</th>
    <th class="tg-yw4l">Ancestralallele</th>
    <th class="tg-yw4l">Consequencespecificallele</th>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">22</td>
    <td class="tg-yw4l">45208343</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">45098355</td>
    <td class="tg-yw4l">45258665</td>
    <td class="tg-yw4l">ENSG00000241484</td>
    <td class="tg-yw4l">ARHGAP8</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs5766051</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">32680950</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">32623792</td>
    <td class="tg-yw4l">32816204</td>
    <td class="tg-yw4l">ENSG00000186714</td>
    <td class="tg-yw4l">CCDC73</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs201848</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">121594964</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">121493199</td>
    <td class="tg-yw4l">121750229</td>
    <td class="tg-yw4l">ENSG00000074047</td>
    <td class="tg-yw4l">GLI2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">610829</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs13394071</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">28577760</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">28339922</td>
    <td class="tg-yw4l">28591995</td>
    <td class="tg-yw4l">ENSG00000150054</td>
    <td class="tg-yw4l">MPP7</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs10826444</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">T/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">49420248</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">49398073</td>
    <td class="tg-yw4l">49430904</td>
    <td class="tg-yw4l">ENSG00000146085</td>
    <td class="tg-yw4l">MUT</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">251000</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs62411930</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">82737478</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7550983</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">76573699</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">19</td>
    <td class="tg-yw4l">5464288</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7247783</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">21</td>
    <td class="tg-yw4l">18537429</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs148407777</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">94815050</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">94657016</td>
    <td class="tg-yw4l">94871353</td>
    <td class="tg-yw4l">ENSG00000239589</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs6776584</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">T/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">158141255</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs930126</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">93545351</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;downstream_gene_variant;</td>
    <td class="tg-yw4l">rs180255</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">4199267</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">3742498</td>
    <td class="tg-yw4l">4508965</td>
    <td class="tg-yw4l">ENSG00000144455</td>
    <td class="tg-yw4l">SUMF1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">272200</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs2686697</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">92328486</td>
    <td class="tg-yw4l">5,30E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">92246095</td>
    <td class="tg-yw4l">92333880</td>
    <td class="tg-yw4l">ENSG00000165929</td>
    <td class="tg-yw4l">TC2N</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;</td>
    <td class="tg-yw4l">rs2430377</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">25713532</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">25530930</td>
    <td class="tg-yw4l">25757410</td>
    <td class="tg-yw4l">ENSG00000170558</td>
    <td class="tg-yw4l">CDH2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs1231267</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">94753415</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">94727048</td>
    <td class="tg-yw4l">94786158</td>
    <td class="tg-yw4l">ENSG00000153347</td>
    <td class="tg-yw4l">FAM81B</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs6895864</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">246857333</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs3007407</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">52314396</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs1477013</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">85257033</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs4782692</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">131766600</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">115923778</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs13252248</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">72736273</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">72399156</td>
    <td class="tg-yw4l">73030654</td>
    <td class="tg-yw4l">ENSG00000182732</td>
    <td class="tg-yw4l">RGS6</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">feature_elongation;intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs199757818</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">-/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">4677340</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">4675179</td>
    <td class="tg-yw4l">4686506</td>
    <td class="tg-yw4l">ENSG00000142484</td>
    <td class="tg-yw4l">TM4SF5</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs8077839</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">100479240</td>
    <td class="tg-yw4l">6,66E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">100422233</td>
    <td class="tg-yw4l">100536626</td>
    <td class="tg-yw4l">ENSG00000111647</td>
    <td class="tg-yw4l">UHRF1BP1L</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs73388057</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">212869909</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">212240446</td>
    <td class="tg-yw4l">213403565</td>
    <td class="tg-yw4l">ENSG00000178568</td>
    <td class="tg-yw4l">ERBB4</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs67361326</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">G/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">20</td>
    <td class="tg-yw4l">34174092</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">34146507</td>
    <td class="tg-yw4l">34195484</td>
    <td class="tg-yw4l">ENSG00000088340</td>
    <td class="tg-yw4l">FER1L4</td>
    <td class="tg-yw4l">pseudogene</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs6142416</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">81560105</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;downstream_gene_variant;</td>
    <td class="tg-yw4l">rs9416226</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">187341438</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs931590</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">93725989</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs201131022</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">46940758</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs570906</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">161623218</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;na;na;</td>
    <td class="tg-yw4l">rs528618</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">35586873</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1019639</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">124249538</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs2270808</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">181817031</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs6826500</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">107849956</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs142366009</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">78512741</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">78224685</td>
    <td class="tg-yw4l">78606790</td>
    <td class="tg-yw4l">ENSG00000067798</td>
    <td class="tg-yw4l">NAV3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs2694682</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">85136156</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">85095022</td>
    <td class="tg-yw4l">85834079</td>
    <td class="tg-yw4l">ENSG00000184672</td>
    <td class="tg-yw4l">RALYL</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs2053243</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">9071311</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">9063359</td>
    <td class="tg-yw4l">9086404</td>
    <td class="tg-yw4l">ENSG00000197241</td>
    <td class="tg-yw4l">SLC2A7</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs61785786</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">2166433</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">2015342</td>
    <td class="tg-yw4l">2193624</td>
    <td class="tg-yw4l">ENSG00000080503</td>
    <td class="tg-yw4l">SMARCA2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">601358</td>
    <td class="tg-yw4l">intron_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs7868807</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">11771516</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">11414170</td>
    <td class="tg-yw4l">11871824</td>
    <td class="tg-yw4l">ENSG00000005108</td>
    <td class="tg-yw4l">THSD7A</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">47248111</td>
    <td class="tg-yw4l">1,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">47143296</td>
    <td class="tg-yw4l">47303276</td>
    <td class="tg-yw4l">ENSG00000068724</td>
    <td class="tg-yw4l">TTC7A</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs919883</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">67269108</td>
    <td class="tg-yw4l">1,36E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs10996483</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">130752842</td>
    <td class="tg-yw4l">1,36E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs1452847</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">110522623</td>
    <td class="tg-yw4l">1,36E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs9521534</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">88154706</td>
    <td class="tg-yw4l">1,36E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">87975289</td>
    <td class="tg-yw4l">88247083</td>
    <td class="tg-yw4l">ENSG00000259560</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs4887308</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">152607568</td>
    <td class="tg-yw4l">1,36E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">152591656</td>
    <td class="tg-yw4l">152682175</td>
    <td class="tg-yw4l">ENSG00000059691</td>
    <td class="tg-yw4l">PET112</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs12647586</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">126438884</td>
    <td class="tg-yw4l">1,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">126423063</td>
    <td class="tg-yw4l">126679249</td>
    <td class="tg-yw4l">ENSG00000159685</td>
    <td class="tg-yw4l">CHCHD6</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs2001976</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">A/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">3291110</td>
    <td class="tg-yw4l">1,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">2792992</td>
    <td class="tg-yw4l">4852494</td>
    <td class="tg-yw4l">ENSG00000183117</td>
    <td class="tg-yw4l">CSMD1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs28504141</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">25645518</td>
    <td class="tg-yw4l">1,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs9507458</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">56469757</td>
    <td class="tg-yw4l">1,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs9954115</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">106950699</td>
    <td class="tg-yw4l">1,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;na;</td>
    <td class="tg-yw4l">rs11966303</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">1291406</td>
    <td class="tg-yw4l">1,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">1253262</td>
    <td class="tg-yw4l">1295184</td>
    <td class="tg-yw4l">ENSG00000164362</td>
    <td class="tg-yw4l">TERT</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">614742</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs71575543</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">32830149</td>
    <td class="tg-yw4l">1,86E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs11052158</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">110603593</td>
    <td class="tg-yw4l">1,87E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">110559351</td>
    <td class="tg-yw4l">110830584</td>
    <td class="tg-yw4l">ENSG00000152495</td>
    <td class="tg-yw4l">CAMK4</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs7714034</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">20</td>
    <td class="tg-yw4l">54387375</td>
    <td class="tg-yw4l">1,88E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs2207895</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">161896198</td>
    <td class="tg-yw4l">1,88E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs9842355</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">173569396</td>
    <td class="tg-yw4l">2,30E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">173472607</td>
    <td class="tg-yw4l">173670504</td>
    <td class="tg-yw4l">ENSG00000170091</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs28688546</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">AFR</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">78461749</td>
    <td class="tg-yw4l">2,88E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs9890487</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">185746827</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">185676749</td>
    <td class="tg-yw4l">185747972</td>
    <td class="tg-yw4l">ENSG00000151726</td>
    <td class="tg-yw4l">ACSL1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs112231838</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">105223398</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">105085753</td>
    <td class="tg-yw4l">105295744</td>
    <td class="tg-yw4l">ENSG00000170017</td>
    <td class="tg-yw4l">ALCAM</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">166456779</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">166326157</td>
    <td class="tg-yw4l">166545917</td>
    <td class="tg-yw4l">ENSG00000178662</td>
    <td class="tg-yw4l">CSRNP3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;intron_variant;intron_variant;</td>
    <td class="tg-yw4l">rs9750673</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">30859240</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">30851916</td>
    <td class="tg-yw4l">31391357</td>
    <td class="tg-yw4l">ENSG00000170959</td>
    <td class="tg-yw4l">DCDC5</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">14247066</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">14184674</td>
    <td class="tg-yw4l">15014402</td>
    <td class="tg-yw4l">ENSG00000136267</td>
    <td class="tg-yw4l">DGKB</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs6461072</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">21</td>
    <td class="tg-yw4l">47960837</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">47878812</td>
    <td class="tg-yw4l">47989926</td>
    <td class="tg-yw4l">ENSG00000160305</td>
    <td class="tg-yw4l">DIP2A</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs8132725</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">C/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">76108145</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">76005626</td>
    <td class="tg-yw4l">76203496</td>
    <td class="tg-yw4l">ENSG00000118407</td>
    <td class="tg-yw4l">FILIP1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;</td>
    <td class="tg-yw4l">rs9443171</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">G/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">6171484</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">6168005</td>
    <td class="tg-yw4l">6179520</td>
    <td class="tg-yw4l">ENSG00000232547</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">antisense</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs5017841</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">130652262</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">103238934</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">103236377</td>
    <td class="tg-yw4l">103241128</td>
    <td class="tg-yw4l">ENSG00000259508</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">processed_transcript</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs12886625</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">68278250</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1828814</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">14425239</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs9396488</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">16162271</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs10962303</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">98461573</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">98353069</td>
    <td class="tg-yw4l">98480271</td>
    <td class="tg-yw4l">ENSG00000155629</td>
    <td class="tg-yw4l">PIK3AP1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs4917748</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">9749246</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">9708162</td>
    <td class="tg-yw4l">9862553</td>
    <td class="tg-yw4l">ENSG00000168461</td>
    <td class="tg-yw4l">RAB31</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs4798846</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">107829462</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">107799229</td>
    <td class="tg-yw4l">107834208</td>
    <td class="tg-yw4l">ENSG00000179331</td>
    <td class="tg-yw4l">RAB39A</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">46611748</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">46581584</td>
    <td class="tg-yw4l">46663800</td>
    <td class="tg-yw4l">ENSG00000111371</td>
    <td class="tg-yw4l">SLC38A1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs10160965</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">T/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">1813749</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">1772142</td>
    <td class="tg-yw4l">1906807</td>
    <td class="tg-yw4l">ENSG00000104728</td>
    <td class="tg-yw4l">ARHGEF10</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">608236</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs13268087</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">56810821</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs12562353</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">30942174</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs2434118</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">19</td>
    <td class="tg-yw4l">9092627</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs60970422</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">20</td>
    <td class="tg-yw4l">18068955</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs8116534</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">13820613</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs13067689</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">108986836</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs31592</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">178895994</td>
    <td class="tg-yw4l">1,28E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs4701167</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">184174065</td>
    <td class="tg-yw4l">1,42E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">183852826</td>
    <td class="tg-yw4l">184402546</td>
    <td class="tg-yw4l">ENSG00000145191</td>
    <td class="tg-yw4l">EIF2B5</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">603896</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs9834672</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">73296991</td>
    <td class="tg-yw4l">1,42E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs28705713</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">9952467</td>
    <td class="tg-yw4l">1,42E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs56173528</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">210580487</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">210501596</td>
    <td class="tg-yw4l">210849638</td>
    <td class="tg-yw4l">ENSG00000054392</td>
    <td class="tg-yw4l">HHAT</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs1033490</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">C/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">91923254</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs12058802</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">4515689</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7979875</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">31772353</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs9598993</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">32207613</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs6855394</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">90306621</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs60586027</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">88361295</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">88339945</td>
    <td class="tg-yw4l">88386039</td>
    <td class="tg-yw4l">ENSG00000233420</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">processed_transcript</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">116064410</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">116059480</td>
    <td class="tg-yw4l">116065656</td>
    <td class="tg-yw4l">ENSG00000165188</td>
    <td class="tg-yw4l">RNF183</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">86884</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">62293</td>
    <td class="tg-yw4l">236045</td>
    <td class="tg-yw4l">ENSG00000181031</td>
    <td class="tg-yw4l">RPH3AL</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs9905036</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">158425231</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">158402888</td>
    <td class="tg-yw4l">158520208</td>
    <td class="tg-yw4l">ENSG00000078269</td>
    <td class="tg-yw4l">SYNJ2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;</td>
    <td class="tg-yw4l">rs9356212</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">C/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">180310042</td>
    <td class="tg-yw4l">1,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">180306709</td>
    <td class="tg-yw4l">180726232</td>
    <td class="tg-yw4l">ENSG00000144331</td>
    <td class="tg-yw4l">ZNF385B</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs3817351</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">39185524</td>
    <td class="tg-yw4l">1,60E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs4257127</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">47084025</td>
    <td class="tg-yw4l">1,60E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">46985486</td>
    <td class="tg-yw4l">47097042</td>
    <td class="tg-yw4l">ENSG00000259255</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs79208369</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">21</td>
    <td class="tg-yw4l">47868321</td>
    <td class="tg-yw4l">1,60E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs11702704</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">178543</td>
    <td class="tg-yw4l">1,60E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">134273</td>
    <td class="tg-yw4l">188859</td>
    <td class="tg-yw4l">ENSG00000103148</td>
    <td class="tg-yw4l">NPRL3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs2562191</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">140247365</td>
    <td class="tg-yw4l">1,85E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">140201348</td>
    <td class="tg-yw4l">140317714</td>
    <td class="tg-yw4l">ENSG00000187609</td>
    <td class="tg-yw4l">EXD3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;NMD_transcript_variant;non_coding_exon_variant;</td>
    <td class="tg-yw4l">rs28688712</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">240317309</td>
    <td class="tg-yw4l">1,85E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">240177648</td>
    <td class="tg-yw4l">240638489</td>
    <td class="tg-yw4l">ENSG00000155816</td>
    <td class="tg-yw4l">FMN2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;</td>
    <td class="tg-yw4l">rs1824113</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">93121106</td>
    <td class="tg-yw4l">1,85E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">92050929</td>
    <td class="tg-yw4l">93519490</td>
    <td class="tg-yw4l">ENSG00000179399</td>
    <td class="tg-yw4l">GPC5</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs9561059</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">100608314</td>
    <td class="tg-yw4l">1,85E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">100025494</td>
    <td class="tg-yw4l">100889808</td>
    <td class="tg-yw4l">ENSG00000132549</td>
    <td class="tg-yw4l">VPS13B</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">216550</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs7816837</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">C/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">86766423</td>
    <td class="tg-yw4l">1,86E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">86685227</td>
    <td class="tg-yw4l">87572283</td>
    <td class="tg-yw4l">ENSG00000166748</td>
    <td class="tg-yw4l">AGBL1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs1496883</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">115439266</td>
    <td class="tg-yw4l">1,89E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs10857029</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">22</td>
    <td class="tg-yw4l">32930142</td>
    <td class="tg-yw4l">1,89E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">32908539</td>
    <td class="tg-yw4l">33454358</td>
    <td class="tg-yw4l">ENSG00000185666</td>
    <td class="tg-yw4l">SYN3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs7291344</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">57172978</td>
    <td class="tg-yw4l">1,96E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">57036361</td>
    <td class="tg-yw4l">57194791</td>
    <td class="tg-yw4l">ENSG00000109265</td>
    <td class="tg-yw4l">KIAA1211</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs1401910</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">164270053</td>
    <td class="tg-yw4l">1,96E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">163723702</td>
    <td class="tg-yw4l">164598649</td>
    <td class="tg-yw4l">ENSG00000241956</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">antisense</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs12520583</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">T/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">6317260</td>
    <td class="tg-yw4l">2,07E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">6310554</td>
    <td class="tg-yw4l">6339997</td>
    <td class="tg-yw4l">ENSG00000250490</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs7714333</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">132981753</td>
    <td class="tg-yw4l">2,33E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">132284871</td>
    <td class="tg-yw4l">133402414</td>
    <td class="tg-yw4l">ENSG00000183715</td>
    <td class="tg-yw4l">OPCML</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">167000</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs7101401</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">144650503</td>
    <td class="tg-yw4l">2,62E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">144648357</td>
    <td class="tg-yw4l">144655141</td>
    <td class="tg-yw4l">ENSG00000204839</td>
    <td class="tg-yw4l">C8orf73</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;non_coding_exon_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs13271361</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">189226420</td>
    <td class="tg-yw4l">2,66E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs57443528</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">141740409</td>
    <td class="tg-yw4l">2,73E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">141607613</td>
    <td class="tg-yw4l">141806547</td>
    <td class="tg-yw4l">ENSG00000257335</td>
    <td class="tg-yw4l">MGAM</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;</td>
    <td class="tg-yw4l">rs10215116</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">117620112</td>
    <td class="tg-yw4l">2,78E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs2437841</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">76323662</td>
    <td class="tg-yw4l">3,42E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1561386</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">ASN</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">248560561</td>
    <td class="tg-yw4l">7,57E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs6694115</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">152521090</td>
    <td class="tg-yw4l">3,68E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs6673418</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">153065011</td>
    <td class="tg-yw4l">3,80E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs56105737</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">182631704</td>
    <td class="tg-yw4l">5,65E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">182615239</td>
    <td class="tg-yw4l">182653711</td>
    <td class="tg-yw4l">ENSG00000135824</td>
    <td class="tg-yw4l">RGS8</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs584101</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">2717690</td>
    <td class="tg-yw4l">6,35E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">2626988</td>
    <td class="tg-yw4l">2734292</td>
    <td class="tg-yw4l">ENSG00000125386</td>
    <td class="tg-yw4l">FAM193A</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs2295499</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">10106683</td>
    <td class="tg-yw4l">7,51E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs2490667</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">C/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">6172348</td>
    <td class="tg-yw4l">7,58E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">6058040</td>
    <td class="tg-yw4l">6233936</td>
    <td class="tg-yw4l">ENSG00000110799</td>
    <td class="tg-yw4l">VWF</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">613554</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs2239159</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">83586837</td>
    <td class="tg-yw4l">8,01E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">83166055</td>
    <td class="tg-yw4l">85338966</td>
    <td class="tg-yw4l">ENSG00000150672</td>
    <td class="tg-yw4l">DLG2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs1400316</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">114547981</td>
    <td class="tg-yw4l">8,52E-04</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">114376750</td>
    <td class="tg-yw4l">114664209</td>
    <td class="tg-yw4l">ENSG00000249853</td>
    <td class="tg-yw4l">HS3ST5</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs9488343</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">162689419</td>
    <td class="tg-yw4l">1,00E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs9985475</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">65766188</td>
    <td class="tg-yw4l">1,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">65663864</td>
    <td class="tg-yw4l">66126649</td>
    <td class="tg-yw4l">ENSG00000204929</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs702905</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">82707154</td>
    <td class="tg-yw4l">1,21E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1361686</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">175714582</td>
    <td class="tg-yw4l">1,21E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">175665365</td>
    <td class="tg-yw4l">175772994</td>
    <td class="tg-yw4l">ENSG00000170085</td>
    <td class="tg-yw4l">SIMC1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs7708898</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">48328116</td>
    <td class="tg-yw4l">1,33E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">5214230</td>
    <td class="tg-yw4l">1,62E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1405252</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">21</td>
    <td class="tg-yw4l">21907210</td>
    <td class="tg-yw4l">1,65E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7510396</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">61587235</td>
    <td class="tg-yw4l">1,66E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7967896</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">27916522</td>
    <td class="tg-yw4l">1,93E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs10036481</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">20</td>
    <td class="tg-yw4l">22885710</td>
    <td class="tg-yw4l">2,07E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1537134</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">32625191</td>
    <td class="tg-yw4l">2,12E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">43177127</td>
    <td class="tg-yw4l">2,16E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">43152198</td>
    <td class="tg-yw4l">43602938</td>
    <td class="tg-yw4l">ENSG00000002746</td>
    <td class="tg-yw4l">HECW1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">feature_elongation;intron_variant;nc_transcript_variant;feature_elongation;intron_variant;nc_transcript_variant;intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs11385196</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">-/ATTTATT</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">93937847</td>
    <td class="tg-yw4l">2,35E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">93855786</td>
    <td class="tg-yw4l">94112712</td>
    <td class="tg-yw4l">ENSG00000257060</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs4503744</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">180133993</td>
    <td class="tg-yw4l">2,35E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1457400</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">123547640</td>
    <td class="tg-yw4l">2,44E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">123499939</td>
    <td class="tg-yw4l">123688316</td>
    <td class="tg-yw4l">ENSG00000107669</td>
    <td class="tg-yw4l">ATE1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs1874660</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">80594743</td>
    <td class="tg-yw4l">2,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">80584915</td>
    <td class="tg-yw4l">80617991</td>
    <td class="tg-yw4l">ENSG00000248408</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs6534482</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">153060519</td>
    <td class="tg-yw4l">2,95E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs6944868</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">19</td>
    <td class="tg-yw4l">3825034</td>
    <td class="tg-yw4l">3,03E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">3804022</td>
    <td class="tg-yw4l">3869030</td>
    <td class="tg-yw4l">ENSG00000105278</td>
    <td class="tg-yw4l">ZFR2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs12611253</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">4263055</td>
    <td class="tg-yw4l">3,11E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">3824127</td>
    <td class="tg-yw4l">4348392</td>
    <td class="tg-yw4l">ENSG00000107249</td>
    <td class="tg-yw4l">GLIS3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">610199</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs7028616</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">20</td>
    <td class="tg-yw4l">52086351</td>
    <td class="tg-yw4l">3,44E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">51588946</td>
    <td class="tg-yw4l">52107617</td>
    <td class="tg-yw4l">ENSG00000182463</td>
    <td class="tg-yw4l">TSHZ2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs6126845</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">C/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">67955051</td>
    <td class="tg-yw4l">3,47E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">67705121</td>
    <td class="tg-yw4l">67998137</td>
    <td class="tg-yw4l">ENSG00000241316</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs7433266</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">43121133</td>
    <td class="tg-yw4l">3,60E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs6676616</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">23799221</td>
    <td class="tg-yw4l">3,60E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7496206</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">235089115</td>
    <td class="tg-yw4l">3,75E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs2176111</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">C/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">90103352</td>
    <td class="tg-yw4l">3,98E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7048706</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">76407052</td>
    <td class="tg-yw4l">4,08E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">76311176</td>
    <td class="tg-yw4l">76593135</td>
    <td class="tg-yw4l">ENSG00000152910</td>
    <td class="tg-yw4l">CNTNAP4</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs34769518</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">69241934</td>
    <td class="tg-yw4l">4,13E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">69187198</td>
    <td class="tg-yw4l">69246192</td>
    <td class="tg-yw4l">ENSG00000260676</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs9958355</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">130856099</td>
    <td class="tg-yw4l">4,47E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs10791111</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">47211847</td>
    <td class="tg-yw4l">4,51E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">47127303</td>
    <td class="tg-yw4l">47325710</td>
    <td class="tg-yw4l">ENSG00000136141</td>
    <td class="tg-yw4l">LRCH1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">52522669</td>
    <td class="tg-yw4l">4,67E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">52471521</td>
    <td class="tg-yw4l">52535712</td>
    <td class="tg-yw4l">ENSG00000087303</td>
    <td class="tg-yw4l">NID2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">feature_elongation;intron_variant;intron_variant;feature_elongation;intron_variant;</td>
    <td class="tg-yw4l">rs59859441</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">-/TTGTGTGTGT</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">102155616</td>
    <td class="tg-yw4l">4,95E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs77977729</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">108490389</td>
    <td class="tg-yw4l">4,99E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">108336940</td>
    <td class="tg-yw4l">108924292</td>
    <td class="tg-yw4l">ENSG00000108018</td>
    <td class="tg-yw4l">SORCS1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs10884344</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">67148207</td>
    <td class="tg-yw4l">5,59E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs2714631</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">17885351</td>
    <td class="tg-yw4l">5,63E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">17759414</td>
    <td class="tg-yw4l">17987854</td>
    <td class="tg-yw4l">ENSG00000137177</td>
    <td class="tg-yw4l">KIF13A</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">feature_truncation;intron_variant;nc_transcript_variant;upstream_gene_variant;intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs724915</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">115333948</td>
    <td class="tg-yw4l">5,79E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">115298151</td>
    <td class="tg-yw4l">115394680</td>
    <td class="tg-yw4l">ENSG00000172901</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">21627884</td>
    <td class="tg-yw4l">5,86E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1380528</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">163718869</td>
    <td class="tg-yw4l">5,93E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">163148164</td>
    <td class="tg-yw4l">163736524</td>
    <td class="tg-yw4l">ENSG00000112530</td>
    <td class="tg-yw4l">PACRG</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">607572</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs12055671</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">135418567</td>
    <td class="tg-yw4l">6,61E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7006328</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">184587094</td>
    <td class="tg-yw4l">6,66E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1598075</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">77883128</td>
    <td class="tg-yw4l">6,89E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">81346508</td>
    <td class="tg-yw4l">6,92E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs9545552</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">13719022</td>
    <td class="tg-yw4l">7,13E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">13690440</td>
    <td class="tg-yw4l">13944652</td>
    <td class="tg-yw4l">ENSG00000039139</td>
    <td class="tg-yw4l">DNAH5</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">608644</td>
    <td class="tg-yw4l">synonymous_variant;</td>
    <td class="tg-yw4l">rs30169</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">T/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">114794070</td>
    <td class="tg-yw4l">7,76E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">114747194</td>
    <td class="tg-yw4l">114898086</td>
    <td class="tg-yw4l">ENSG00000185989</td>
    <td class="tg-yw4l">RASA3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs72659540</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">22</td>
    <td class="tg-yw4l">44482941</td>
    <td class="tg-yw4l">8,10E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">44395091</td>
    <td class="tg-yw4l">44565106</td>
    <td class="tg-yw4l">ENSG00000188677</td>
    <td class="tg-yw4l">PARVB</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs910012</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">241891798</td>
    <td class="tg-yw4l">8,24E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">241815580</td>
    <td class="tg-yw4l">241965435</td>
    <td class="tg-yw4l">ENSG00000162843</td>
    <td class="tg-yw4l">WDR64</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs10926553</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">104705682</td>
    <td class="tg-yw4l">8,48E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">104689921</td>
    <td class="tg-yw4l">104754406</td>
    <td class="tg-yw4l">ENSG00000258913</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs4998590</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">224030230</td>
    <td class="tg-yw4l">8,76E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">223916532</td>
    <td class="tg-yw4l">224063117</td>
    <td class="tg-yw4l">ENSG00000152049</td>
    <td class="tg-yw4l">KCNE4</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs2121947</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">162741704</td>
    <td class="tg-yw4l">8,83E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">184477510</td>
    <td class="tg-yw4l">9,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">184474177</td>
    <td class="tg-yw4l">184490943</td>
    <td class="tg-yw4l">ENSG00000229433</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs2889553</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">CON</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">85220173</td>
    <td class="tg-yw4l">9,86E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs7205262</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">85996039</td>
    <td class="tg-yw4l">1,91E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">85991349</td>
    <td class="tg-yw4l">86001217</td>
    <td class="tg-yw4l">ENSG00000148602</td>
    <td class="tg-yw4l">LRIT1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs12263473</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">211643017</td>
    <td class="tg-yw4l">1,91E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs10449313</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">39221710</td>
    <td class="tg-yw4l">1,91E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">39157523</td>
    <td class="tg-yw4l">39719396</td>
    <td class="tg-yw4l">ENSG00000259345</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">processed_transcript</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs2411218</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">5321787</td>
    <td class="tg-yw4l">2,05E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs6867431</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">87992930</td>
    <td class="tg-yw4l">2,11E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs4771960</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">100777966</td>
    <td class="tg-yw4l">2,11E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs164444</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">21321146</td>
    <td class="tg-yw4l">2,11E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">21284136</td>
    <td class="tg-yw4l">21392180</td>
    <td class="tg-yw4l">ENSG00000134538</td>
    <td class="tg-yw4l">SLCO1B1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">237450</td>
    <td class="tg-yw4l">feature_truncation;intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs201160131</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">CATAT/-</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">25466837</td>
    <td class="tg-yw4l">2,39E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs12969295</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">22358573</td>
    <td class="tg-yw4l">2,40E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs2473289</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">65652777</td>
    <td class="tg-yw4l">2,58E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1618894</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">57829972</td>
    <td class="tg-yw4l">2,58E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs574763</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">166478405</td>
    <td class="tg-yw4l">2,58E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7648700</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">18</td>
    <td class="tg-yw4l">71705192</td>
    <td class="tg-yw4l">2,63E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs1943940</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">21</td>
    <td class="tg-yw4l">40124625</td>
    <td class="tg-yw4l">2,81E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs2836664</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">240808263</td>
    <td class="tg-yw4l">2,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs10926314</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">140797743</td>
    <td class="tg-yw4l">2,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1918615</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">138248861</td>
    <td class="tg-yw4l">2,88E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs11945669</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">12</td>
    <td class="tg-yw4l">125989033</td>
    <td class="tg-yw4l">2,88E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">125671382</td>
    <td class="tg-yw4l">126146917</td>
    <td class="tg-yw4l">ENSG00000139364</td>
    <td class="tg-yw4l">TMEM132B</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs1405562</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">86694977</td>
    <td class="tg-yw4l">2,90E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">86679907</td>
    <td class="tg-yw4l">86702529</td>
    <td class="tg-yw4l">ENSG00000261161</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">lincRNA</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs414347</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">A/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">65742371</td>
    <td class="tg-yw4l">2,92E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">64429876</td>
    <td class="tg-yw4l">66417118</td>
    <td class="tg-yw4l">ENSG00000188107</td>
    <td class="tg-yw4l">EYS</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">602772</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs10944777</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">139279321</td>
    <td class="tg-yw4l">2,92E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">139224630</td>
    <td class="tg-yw4l">139309398</td>
    <td class="tg-yw4l">ENSG00000135597</td>
    <td class="tg-yw4l">REPS1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs7775630</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">C/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">43380613</td>
    <td class="tg-yw4l">2,93E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">43152198</td>
    <td class="tg-yw4l">43602938</td>
    <td class="tg-yw4l">ENSG00000002746</td>
    <td class="tg-yw4l">HECW1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs11765609</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">T/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">22995042</td>
    <td class="tg-yw4l">2,94E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs6738199</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">20</td>
    <td class="tg-yw4l">13565179</td>
    <td class="tg-yw4l">3,08E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">13246709</td>
    <td class="tg-yw4l">13619587</td>
    <td class="tg-yw4l">ENSG00000089123</td>
    <td class="tg-yw4l">TASP1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">28380576</td>
    <td class="tg-yw4l">3,17E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">28351729</td>
    <td class="tg-yw4l">28431775</td>
    <td class="tg-yw4l">ENSG00000104290</td>
    <td class="tg-yw4l">FZD3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs13282744</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">175726</td>
    <td class="tg-yw4l">3,21E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">134273</td>
    <td class="tg-yw4l">188859</td>
    <td class="tg-yw4l">ENSG00000103148</td>
    <td class="tg-yw4l">NPRL3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;upstream_gene_variant;intron_variant;nc_transcript_variant;NMD_transcript_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs8051955</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">19969226</td>
    <td class="tg-yw4l">3,34E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">19492779</td>
    <td class="tg-yw4l">20079330</td>
    <td class="tg-yw4l">ENSG00000204740</td>
    <td class="tg-yw4l">C10orf112</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs10764127</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">A/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">55189096</td>
    <td class="tg-yw4l">3,42E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs6797175</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">93557081</td>
    <td class="tg-yw4l">3,42E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs13275569</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">88133671</td>
    <td class="tg-yw4l">3,45E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;na;</td>
    <td class="tg-yw4l">rs1834265</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">918987</td>
    <td class="tg-yw4l">3,60E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">upstream_gene_variant;</td>
    <td class="tg-yw4l">rs10902231</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">52519213</td>
    <td class="tg-yw4l">3,89E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">52506809</td>
    <td class="tg-yw4l">52585630</td>
    <td class="tg-yw4l">ENSG00000123191</td>
    <td class="tg-yw4l">ATP7B</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">277900</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">8166162</td>
    <td class="tg-yw4l">4,08E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs2139204</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">150667195</td>
    <td class="tg-yw4l">4,08E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">150656323</td>
    <td class="tg-yw4l">150683327</td>
    <td class="tg-yw4l">ENSG00000186334</td>
    <td class="tg-yw4l">SLC36A3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs373671</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">50619058</td>
    <td class="tg-yw4l">4,19E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">50145643</td>
    <td class="tg-yw4l">51259674</td>
    <td class="tg-yw4l">ENSG00000179915</td>
    <td class="tg-yw4l">NRXN1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs10191436</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">18895566</td>
    <td class="tg-yw4l">4,20E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs4599412</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">81299269</td>
    <td class="tg-yw4l">4,26E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs11232737</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">156726335</td>
    <td class="tg-yw4l">4,33E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs1993309</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">10</td>
    <td class="tg-yw4l">101769392</td>
    <td class="tg-yw4l">4,33E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">101635334</td>
    <td class="tg-yw4l">101769676</td>
    <td class="tg-yw4l">ENSG00000107554</td>
    <td class="tg-yw4l">DNMBP</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs11592868</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">T/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">19</td>
    <td class="tg-yw4l">51820101</td>
    <td class="tg-yw4l">4,51E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">51815102</td>
    <td class="tg-yw4l">51833608</td>
    <td class="tg-yw4l">ENSG00000142549</td>
    <td class="tg-yw4l">IGLON5</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;feature_truncation;intron_variant;</td>
    <td class="tg-yw4l">rs8103884</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">118129261</td>
    <td class="tg-yw4l">4,81E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">117904097</td>
    <td class="tg-yw4l">118164923</td>
    <td class="tg-yw4l">ENSG00000173077</td>
    <td class="tg-yw4l">DEC1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs9408861</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">G/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">15</td>
    <td class="tg-yw4l">83551606</td>
    <td class="tg-yw4l">4,89E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">83509838</td>
    <td class="tg-yw4l">83654661</td>
    <td class="tg-yw4l">ENSG00000103942</td>
    <td class="tg-yw4l">HOMER2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">22</td>
    <td class="tg-yw4l">45201080</td>
    <td class="tg-yw4l">4,90E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">45098355</td>
    <td class="tg-yw4l">45258665</td>
    <td class="tg-yw4l">ENSG00000241484</td>
    <td class="tg-yw4l">ARHGAP8</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs5765030</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">16</td>
    <td class="tg-yw4l">60597380</td>
    <td class="tg-yw4l">5,53E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs8059735</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">11</td>
    <td class="tg-yw4l">131977277</td>
    <td class="tg-yw4l">5,71E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">131240373</td>
    <td class="tg-yw4l">132206716</td>
    <td class="tg-yw4l">ENSG00000182667</td>
    <td class="tg-yw4l">NTM</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs10894501</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">G/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">113424720</td>
    <td class="tg-yw4l">5,78E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs11940204</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">1127767</td>
    <td class="tg-yw4l">5,81E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">906758</td>
    <td class="tg-yw4l">1132315</td>
    <td class="tg-yw4l">ENSG00000159842</td>
    <td class="tg-yw4l">ABR</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;</td>
    <td class="tg-yw4l">rs4075436</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">171219927</td>
    <td class="tg-yw4l">5,82E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">171034655</td>
    <td class="tg-yw4l">171511662</td>
    <td class="tg-yw4l">ENSG00000071909</td>
    <td class="tg-yw4l">MYO3B</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs876778</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">183249777</td>
    <td class="tg-yw4l">5,84E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">183065140</td>
    <td class="tg-yw4l">183724177</td>
    <td class="tg-yw4l">ENSG00000218336</td>
    <td class="tg-yw4l">TENM3</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs2675525</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">T/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">136840755</td>
    <td class="tg-yw4l">5,93E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">136370306</td>
    <td class="tg-yw4l">136866854</td>
    <td class="tg-yw4l">ENSG00000234352</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">antisense</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;nc_transcript_variant;</td>
    <td class="tg-yw4l">rs1405234</td>
    <td class="tg-yw4l">A</td>
    <td class="tg-yw4l">A/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">8</td>
    <td class="tg-yw4l">140611843</td>
    <td class="tg-yw4l">6,05E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;</td>
    <td class="tg-yw4l">rs2447342</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">240559945</td>
    <td class="tg-yw4l">6,18E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs7605243</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">6</td>
    <td class="tg-yw4l">33547440</td>
    <td class="tg-yw4l">6,19E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">33540329</td>
    <td class="tg-yw4l">33548019</td>
    <td class="tg-yw4l">ENSG00000030110</td>
    <td class="tg-yw4l">BAK1</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs210145</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">G/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">178231482</td>
    <td class="tg-yw4l">6,25E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">177990720</td>
    <td class="tg-yw4l">178562217</td>
    <td class="tg-yw4l">ENSG00000197584</td>
    <td class="tg-yw4l">KCNMB2</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs1441881</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">162321600</td>
    <td class="tg-yw4l">6,34E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">162039564</td>
    <td class="tg-yw4l">162353321</td>
    <td class="tg-yw4l">ENSG00000198929</td>
    <td class="tg-yw4l">NOS1AP</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">610141</td>
    <td class="tg-yw4l">intron_variant;NMD_transcript_variant;</td>
    <td class="tg-yw4l">rs6685342</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">17</td>
    <td class="tg-yw4l">80786261</td>
    <td class="tg-yw4l">6,81E-03</td>
    <td class="tg-yw4l">INDEL</td>
    <td class="tg-yw4l">5</td>
    <td class="tg-yw4l">80709940</td>
    <td class="tg-yw4l">80900724</td>
    <td class="tg-yw4l">ENSG00000141556</td>
    <td class="tg-yw4l">TBCD</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;</td>
    <td class="tg-yw4l">rs185044657</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">T/C</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">9</td>
    <td class="tg-yw4l">130578404</td>
    <td class="tg-yw4l">7,01E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">130577291</td>
    <td class="tg-yw4l">130617035</td>
    <td class="tg-yw4l">ENSG00000106991</td>
    <td class="tg-yw4l">ENG</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">187300</td>
    <td class="tg-yw4l">downstream_gene_variant;intron_variant;nc_transcript_variant;non_coding_exon_variant;upstream_gene_variant;</td>
    <td class="tg-yw4l">rs10760503</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">A/G</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">7</td>
    <td class="tg-yw4l">152461248</td>
    <td class="tg-yw4l">7,77E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">152456834</td>
    <td class="tg-yw4l">152552463</td>
    <td class="tg-yw4l">ENSG00000133627</td>
    <td class="tg-yw4l">ACTR3B</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;intron_variant;</td>
    <td class="tg-yw4l">rs75256223</td>
    <td class="tg-yw4l">G</td>
    <td class="tg-yw4l">G/A</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">14</td>
    <td class="tg-yw4l">98175467</td>
    <td class="tg-yw4l">7,83E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">na;</td>
    <td class="tg-yw4l">rs11625817</td>
    <td class="tg-yw4l">C</td>
    <td class="tg-yw4l">na</td>
  </tr>
  <tr>
    <td class="tg-yw4l">EUR</td>
    <td class="tg-yw4l">13</td>
    <td class="tg-yw4l">112240988</td>
    <td class="tg-yw4l">7,99E-03</td>
    <td class="tg-yw4l">SNP</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">112240638</td>
    <td class="tg-yw4l">112324955</td>
    <td class="tg-yw4l">ENSG00000204398</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">protein_coding</td>
    <td class="tg-yw4l">na</td>
    <td class="tg-yw4l">intron_variant;</td>
    <td class="tg-yw4l">rs1163642</td>
    <td class="tg-yw4l">T</td>
    <td class="tg-yw4l">C/T</td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
  <tr>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
    <td class="tg-yw4l"></td>
  </tr>
</table>