

#<div align="center"> Resultados </div>#


<p align="justify">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>

**Análise exploratória para diferentes tamanhos de janela**

<p align="justify">Sob o modelo de varredura seletiva, um alelo selecionado positivamente aumenta de frequência de modo que sua ascensão varre (i.e. diminui) a variação em sítios neutros ligados, reduzindo a diversidade adjacente dentro da população. Assim, a primeira etapa desse estudo, foi verificar se os sítios fornecidos na lista de Colonna estão de acordo com essa previsão. Para tanto, foi montado janelas cumulativas de diversos tamanhos flanqueando os HighD, em seguida, mediu-se a diversidade média para todas as janelas comparando-as com a média da diversidade do genoma. Como se pode ver na figura 1, há uma queda na diversidade nas menores janelas, ou seja, na região mais próximas aos sítios selecionados<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/htz_janela_cumulativa.png)
<div align="center"><sub>Fig.1 Heterosigosidade variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb<sub></div>
<br/>


##<div align="center"> Calculando o Load </div>##
<br/>

<p align="justify"> Definida a janela se passou ao cálculo do load utilizando das estatísticas de Pn/Ps e Pdel/Pneu, comparando as variantes selecionadas com distribuição controle formada pela re-amostragem<p>

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/violin.pnps.pedelpneu.png)
<div align="center"><sub>Fig.5 Distribuição do resultado da pdelpneu e pnps para 3000 reamostragem. Ponto preto indica a mesma estatística para as janelas selecionadas. Controle e Selecionado apresentam o mesmo número de SNP em todas as reamostragem. <sub></div>

<br/><p align="justify"> Os resultados de PdelPneu vai ao encontro da previsão teórica, onde regiões adjacentes a sítios selecionados positivamente apresentariam um enriquecimento de variantes deletérias. Já PnPs , embora significante, apresentam resultados contrários ao esperado. Resultados como esses, que compartilham espectativas iniciais e divergem ao final, abrem discussões sobre metodologias de cálculo do load. Como visto, as duas metodologias utilizadas nesse estudo requerem uma observação mais detalhada, pois se tratam de razões de componentes heterogênios, e estes, podem levar a conclusões precipitadas. <p>

<br/><p align="justify"> Com vista nos resultados inesperados do load, se destrinchou as variáveis que compunham a divião, seja no Pn/Ps ou Pdel/Pneu, em suas formas mais elementares, e foi refeita a análise de comparação entre os selecionados e o controle seguindo as mesmas regras na re-amostragem, obtendo a figura a seguir.<p>

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/violin.variaveis.separadas.png)
<div align="center"><sub>Fig.6 Distribuição do resultado das variáveis Pn, Pd1, Pd2, Pb e Ps para 3000 reamostragem. Ponto preto indica a mesma estatística para as janelas selecionadas. Controle e Selecionado apresentam o mesmo número de SNP em todas as reamostragem. <sub></div>


<br/><p align="justify"> Os SFS como mostrado em estudos anteriores, apresentam um grande excesso de variantes raras, muitas vezes em cópia única e muitas poucas variantes comum ou fixadas na população. De forma geral, as duas classes seguem um padrão bastante semelhante. Alguns testes podem ser feitos para verificar se há diferença entre amostra e controle.<p>


<br/>
**Pn/Ps**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/variaveis.png)
<div align="center"><sub>Fig.10 Distribuição do resultado das variáveis Pn, Ps, Pd1, Pd2 e Pb para 3000 reamostragem de janelas de 78kb. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho. <sub></div>

<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/pd2_anlz.png)
<div align="center"><sub>Fig.11 Distribuição do resultado das variáveis Pn/Ps, Pdel/Pneu, Pdel/Pneu sem Pd2, Pdel/Pneu sem Pb e Pd1/Ps para 3000 reamostragem de janelas de 78kb. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho. <sub></div>




<br/><p align="justify"> Além da diversidade, algumas estatísticas também variam proporcionalmente conforme o tamanho da janela (Figura 2), indicando que a seleção natural influencia os sítios ligados. Mais especificamente, verificamos o Pn/Ps e o Pdel/Pneu, onde se pode perceber que as estatísticas se aproximam da média genômica em janelas maiores. <p>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/estatistica_janela_cumulativa.png)
<div align="center"><sub>Fig.2 PdelPneu e PnPs variando em diferentes tamanhos de janelas, onde a janela n e n+1 se diferenciam por 10kb a mais em n+1<sub></div>
<br/>

![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/janelas_fixas.png)
<div align="center"><sub>Fig.4 Heretozigosidade, PdelPneu, PnPs e PHRED se distanciando do SNP HighD com duas janelas fixas de 39kb, janelas com sobreposição de 75%<sub></div>

<br/>