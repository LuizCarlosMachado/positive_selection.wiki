



<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>

#<div align="center"> Diversidade ao redor do grupo positivo com Janelas cumulativas </div>#

<p align="justify">Sob o modelo de varredura seletiva, um alelo selecionado positivamente aumenta de frequência de modo que sua ascensão varre (i.e. diminui) a variação em sítios neutros ligados, reduzindo a diversidade adjacente dentro da população. Assim, a primeira etapa desse estudo, foi verificar se os sítios fornecidos na lista de Colonna estão de acordo com essa previsão. Para tanto, foi montado janelas cumulativas de diversos tamanhos flanqueando os HighD, em seguida, mediu-se a diversidade média para todas as janelas comparando-as com a média da diversidade do genoma. Como se pode ver na figura 1, há uma queda na diversidade nas menores janelas, ou seja, na região mais próximas aos sítios selecionados<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/htz_janela_cumulativa.png)
<div align="center"><sub>Fig.1 Heterosigosidade variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb<sub></div>
<br/>

#<div align="center"> Load ao redor do grupo positivo com Janelas cumulativas </div>#

<br/><p align="justify"> Além da diversidade, algumas estatísticas também variam proporcionalmente conforme o tamanho da janela (Figura 2), indicando que a seleção natural afeta os sítios ligados. Mais especificamente, verificamos o Pn/Ps e o Pdel/Pneu, onde se pode perceber que as estatísticas se aproximam da média genômica em janelas maiores. <p>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/estatistica_janela_cumulativa.png)
<div align="center"><sub>Fig.2 PdelPneu e PnPs variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb a mais em n+1<sub></div>
<br/>

#<div align="center"> Diversidade ao redor do grupo positivo com Janelas fixas deslizantes </div>#

<p align="justify">Montamos janelas de 39 kb e deslizamos elas ao longo do genoma, distanciando dos sítios HighD<p>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/janelas_fixas_heterozigosidade.png)
<div align="center"><sub>Fig.3 Heterosigosidade variando em janelas fixas de 39 kb se distanciando dos sítios highD<sub></div>
<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/janelas_fixas_pdelpneu.png)
<div align="center"><sub>Fig.4 PdelPneu variando em janelas fixas de 39 kb se distanciando dos sítios highD<sub></div>
<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/janelas_fixas_pnps.png)
<div align="center"><sub>Fig.5 PnPs  variando em janelas fixas de 39 kb se distanciando dos sítios highD<sub></div>
<br/>


