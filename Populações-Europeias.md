


<div align="center"><h2>Análises Exploratórias de Populações Europeias</h2></div>


<math>
	C <box>dV<sub>out</sub><over>dt</box> = I<sub>b</sub>
	&tanh;(<box>κ(V<sub>in</sub>-V<sub>out</sub>)<over>2</box>)
</math>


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
As anotações do PolyPhen determinam um SNP não-sinônimo ($$\Pn$$) como:  probably damaging ($$Pd1$$) , "possibly damaging" (Pd2) ou  "benign (Pb).  A soma das três anotações dividido pelos sítios não-sinônimos (PdbPn), permite saber quanto de seus SNPs estão anotados pelo PolyPhen.

<math>
	
	(<box>Pd1+<box>Pd2+<box>Pb) <over> <box>Pn</box>))
</math>

|selection |GeneName | n_snp| pdbpn| pn| ps| pb| pd1| pd2| pnps| pdpb| pdelpneu| PHRED|
|:---------|:--------|-----:|-----:|--:|--:|--:|---:|---:|----:|----:|--------:|-----:|
|positive  |CELSR1   |   101|  0.98| 50| 51| 26|  14|   9| 0.98| 0.88|     0.30| 12.21|
|positive  |ATP6V1H  |     6|  1.00|  5|  1|  4|   1|   0| 5.00| 0.25|     0.20| 18.91|
|positive  |FOXP1    |     8|  1.00|  4|  4|  1|   2|   1| 1.00| 3.00|     0.60| 14.98|
|positive  |TRMU     |     9|  1.00|  5|  4|  1|   3|   1| 1.25| 4.00|     0.80| 18.35|
|positive  |SMYD3    |    10|  1.00|  6|  4|  4|   2|   0| 1.50| 0.50|     0.25| 13.69|
|positive  |RB1      |    10|  1.00|  6|  4|  2|   2|   2| 1.50| 2.00|     0.67| 19.15|
|positive  |HIP1     |    11|  1.00|  4|  7|  1|   3|   0| 0.57| 3.00|     0.38| 16.05|
|positive  |PRKCH    |    11|  1.00|  7|  4|  6|   1|   0| 1.75| 0.17|     0.10| 16.58|
|positive  |ZEB1     |    12|  1.00|  9|  3|  5|   3|   1| 3.00| 0.80|     0.50| 13.96|
|positive  |MAP4K2   |    13|  1.00|  8|  5|  3|   4|   1| 1.60| 1.67|     0.62| 19.74|
|positive  |RASGRP2  |    13|  1.00| 10|  3|  4|   0|   6| 3.33| 1.50|     0.86| 21.80|
|positive  |LRRC4B   |    14|  1.00|  7|  7|  5|   0|   2| 1.00| 0.40|     0.17| 11.15|
|positive  |EPHA6    |    17|  1.00|  7| 10|  3|   2|   2| 0.70| 1.33|     0.31| 14.73|
|positive  |OSGIN1   |    17|  1.00| 10|  7|  4|   4|   2| 1.43| 1.50|     0.55| 15.07|
|positive  |GALNT5   |    18|  1.00| 14|  4|  8|   5|   1| 3.50| 0.75|     0.50| 15.67|
|positive  |ARHGAP10 |    19|  1.00|  9| 10|  4|   5|   0| 0.90| 1.25|     0.36| 16.38|
|positive  |TLR1     |    20|  1.00| 15|  5|  5|   6|   4| 3.00| 2.00|     1.00| 14.97|
|positive  |PYGM     |    21|  1.00| 14|  7|  6|   6|   2| 2.00| 1.33|     0.62| 20.97|
|positive  |NECAB2   |    21|  1.00| 12|  9|  5|   6|   1| 1.33| 1.40|     0.50| 13.58|
|positive  |TLR6     |    22|  1.00| 16|  6| 14|   1|   1| 2.67| 0.14|     0.10|  6.70|
|positive  |TLR10    |    26|  1.00| 18|  8| 14|   3|   1| 2.25| 0.29|     0.18|  9.82|
|positive  |CNTNAP4  |    28|  1.00| 14| 14|  7|   4|   3| 1.00| 1.00|     0.33| 13.41|