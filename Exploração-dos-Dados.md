



<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>

#<div align="center"> Diversidade ao redor do grupo positivo com Janelas cumulativas </div>#

<p align="justify">Sob o modelo de varredura seletiva, um alelo selecionado positivamente aumenta de frequência de modo que sua ascensão varre (i.e. diminui) a variação em sítios neutros ligados, reduzindo a diversidade adjacente dentro da população. Assim, a primeira etapa desse estudo, foi verificar se os sítios fornecidos na lista de Colonna estão de acordo com essa previsão. Para tanto, foi montado janelas cumulativas de diversos tamanhos flanqueando os HighD, em seguida, mediu-se a diversidade média para todas as janelas comparando-as com a média da diversidade do genoma. Como se pode ver na figura 1, há uma queda na diversidade nas menores janelas, ou seja, na região mais próximas aos sítios selecionados<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/htz_janela_cumulativa.png)
<div align="center"><sub>Fig.1 Heterosigosidade variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb<sub></div>
<br/>

#<div align="center"> Load ao redor do grupo positivo com Janelas cumulativas </div>#

<br/><p align="justify"> Além da diversidade, algumas estatísticas também variam proporcionalmente conforme o tamanho da janela (Figura 2), indicando que a seleção natural afeta os sítios ligados. Mais especificamente, verificamos o Pn/Ps e o Pdel/Pneu, onde se pode perceber que as estatísticas se aproximam da média genômica em janelas maiores. <p>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/european_pop/estatistica_janela_cumulativa.png)
<div align="center"><sub>Fig.2 PdelPneu e PnPs variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb a mais em n+1<sub></div>
<br/>

#<div align="center"> Diversidade ao redor do grupo positivo com Janelas fixas deslizantes </div>#

<p align="justify">Montamos janelas de 39 kb e deslizamos elas ao longo do genoma, distanciando dos sítios HighD<p>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figure/janelas_fixas_heterozigosidade.png)
<div align="center"><sub>Fig.3 Heterosigosidade variando em janelas fixas de 39 kb se distanciando dos sítios highD<sub></div>
<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/janelas_fixas_pdelpneu.png)
<div align="center"><sub>Fig.4 PdelPneu variando em janelas fixas de 39 kb se distanciando dos sítios highD<sub></div>
<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/janelas_fixas_pnps.png)
<div align="center"><sub>Fig.5 PnPs  variando em janelas fixas de 39 kb se distanciando dos sítios highD<sub></div>
<br/>



<p align="justify">A fim de verificar se a metodologia de re-amostragem poderia introduzir viés de significância sobre os testes estatísticos, realizamos simulações sobre as Hipóteses Nulas e traçamos o histograma dos valores de p.<p>
<p align="justify">Nas simulações, foram amostrados 50 genes aleatórios 1000 vezes e se mediu o p-valor de várias estáticas usando 3 estratégias de bootstrap.<p>

- Std: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma.
- Sfs: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma controlando pelo espectro de freqüência alélica (SFS).
- Gene: compara a estatística com snps em um conjunto de genes aleatórios controlando o SFS.

O resultado dessas simulações é apresentado na figura abaixo:

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/sanity_test.png)
<div align="center"><sub><sub></div>
<br/>


<p align="justify">Após verificar que a re-amostragem por SNPs impõe um viés as estatísticas, decidimos utilizar da re-amostragem por genes, que, como visto na figura acima, apresentam resultados confiáveis para nossas perguntas.<p>

<p align="justify">Todas as análises realizadas aqui (no grupo controle e no positivo) foram feitas com genes que apresentavam a maior parte de seus SNPs anotados pelo Polyphen ( Pd1+Pd2+Pb/PN > 0.95). Segue um sumário dos genes estudados:<p>


##<div align="center">Site Frequency Spectrum (SFS)</div>##

<p align="justify">O Espectro de Frequências Alélicas ( Site Frequency Spectrum, SFS) é uma contagem do número de polimorfismos existente em diferentes classes de frequência numa amostra. Aqui, comparamos o SFS das janelas do grupo positivo e do grupo controle, pois podem dar indícios de uma possível manutenção de mutações deletérias no grupo positivo. Com a mesma finalidade se montou também o SFS entre controle e positivo para a variável Probably Damaging (Pd1).<p>

<br/>
**SNPs Codificadores ( Sinônimos e Não Sinônimos)**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.2 Loci ligados a genes do grupo positivo na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 872 SNPs<sub></div>

<br/>
<p align="justify">O Teste Exato de Fisher analisa o amalgamado de SNPs que compõe duas categorias, no nosso caso, discriminando os grupos positivo e controle, mas não as diferentes frequências em que esses SNPs se apresentam no SFS. Quando impomos um corte inicial de MAF, com o critério de que variantes em cópia única não passaram por efeitos de seleção natural, estamos criando um novo SFS, e um novo uso do Teste Exato de Fisher realizará a mesma análise. Comparar os P-values desses dois cenários, mesmo que indiretamente, nos permite visualizar não apenas como os grupos se diferem, mas também, como os SNPs estão distribuídos em diferentes frequências. Um P-Value menor no conjunto de dados com cote de MAF, vai ao encontro de nossas expectativas iniciais. Assim, submetemos nossos SNPs Pd1 à um Teste Exato de Fisher em dois cortes iniciais de Frequências ( 0 e 0.01) e montamos também um SFS para os dois cenários.<p>


<br/>
**Probably Damaging com MAF maior que zero**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/european_pop/total/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.3 Loci ligados a genes do grupo positivo na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 872<sub></div>
<br/>
   
|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 142     | 631      | 
|**Control**    | 25003   | 143500   |

*p-value = 0.005924*
<br/>

**Probably Damaging maior que 0.19%**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/total/sfs_probably_damaging_positive001.png)
<div align="center"><sub>Fig.4 Loci ligados a genes do grupo positivo na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 872<sub></div>
<br/>

|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 52      | 309      | 
|**Control**    | 7911    | 72011   |

*p-value = 0.004805*

<br/>
##<div align="center"> Estatísticas variadas no Violin Plot</div>##
<br/>

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/total/genic_violin.png)
<div align="center"><sub>Fig.5 Distribuição do resultado das variáveis Pn, Pd1, Pd2, Pb, Ps, assim como das estatísticas Pn/Ps e Pdel/Pneu para 3000 re-amostragem. Ponto preto indica a mesma estatística para as janelas selecionadas. Controle e Positivo apresentam o mesmo número de genes e SNPs dentro do mesmo espectro de frequências em todas as re-amostragem.<sub></div>
<br/>

**Conclusão Parcial**

<p align="justify"> A re-amostragem que estávamos utilizando, como visto na figura 1, apresenta um viés para P-values extremos, caracterizando um erro do tipo II. As análises refeitas com a nova re-amostragem, que elimina esse viés, apresenta os mesmos resultados que as análises anteriores em todas as estatística, o P-value de todos os testes mudou, porém não o suficiente para tornar as estatísticas não-significantes. <p>





[1] "|             |Oral Presentation |Round Table |Talks     |Special Talks  |General    |"
[2] "|:------------|:-----------------|:-----------|:---------|:--------------|:----------|"
[3] "|Sudeste      |0.6 (223)         |0.33 (171)  |0.08 (13) |0.08 (12)      |0.46 (419) |"
[4] "|Sul          |0.42 (31)         |0.37 (30)   |0.33 (3)  |No participant |0.39 (64)  |"
[5] "|Centro Oeste |0.42 (26)         |0.14 (36)   |0 (5)     |0 (1)          |0.24 (68)  |"
[6] "|Nordeste     |0.56 (39)         |0.25 (16)   |0 (3)     |0 (2)          |0.43 (60)  |"
[7] "|Norte        |0.56 (18)         |0.5 (10)    |1 (1)     |No participant |0.55 (29)  |"
[8] "|Total        |0.55 (357)        |0.29 (304)  |0.12 (41) |0.06 (17)      |0.43 (650) |"
attr(,"format")
[1] "markdown"
attr(,"class")
[1] "knit_asis"
attr(,"knit_cacheable")
[1] NA