**O porquê dos HighD gênicos**

<p align="justify">Aqui, discutiremos se a utilização de variantes fora de genes, do trabalho de Colonna e colaboradores, contribui ou prejudica a interpretação de nossos resultados. Para isso, é importante de início, nos atentarmos que nessa fase do estudo estamos trabalhando apenas com regiões codificadoras, ou seja, não temos medições de load para íntrons e regiões não-gênicas.<p>

<p align="justify">Até o momento, do trabalho de Colonna e colaboradores, escolhemos apenas as variantes que se encontram em regiões gênicas. Definimos uma janela na adjacência do locus selecionado e em seguida estudamos todos os genes que estão presentes dentro dessa janela. Essa escolha tem aspectos positivos e negativos: Seu ponto positivo é a garantia que em todas as janelas teremos posições codificadoras passiveis de análise. Isto por que, a maioria das variantes selecionadas de Colonna estão em Íntrons, caso a análise fosse feita apenas com os dados presentes na janela, poderíamos ter janelas sem éxons (Figura 1-a), ou com uma parcela pequena do gene sendo analisado (Figura 1-b). Com esse método, em todas as janelas teremos pelo menos 1 gene estudado. Em contrapartida, estaremos analisando genes com proporções desiguais de regiões codificadoras (tamanho e número de éxons) e em distâncias diferentes do locus selecionado, o que também pode interferir nos resultados.<p>


![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/non_genic/exon.png)
<div align="center"><sub>Fig.1 Janelas formadas ao redor da variante sob seleção, "a" mostra que a janela não contem nenhum éxon, enquanto "b", mostra que a janela alcança o éxon adjacente. <sub></div>

<br/>
**Regiões não-gênicas**

<p align="justify">Incluir as variantes sob seleção positiva presentes em regiões não-gênicas aumentaria nosso conjunto de dados, e consequentemente o poder de responder nossas perguntas. Como vimos, trabalhamos até agora escolhendo os SNPs de Colonna dentro de regiões gênicas. Essa escolha é justificada pela correlação direta entre queda da intensidade da força seletiva e a distância do locus selecionado. Como podemos ver na figura 2, ao incluir SNPs selecionados positivamente, que se encontram em regiões não-gênicas, estamos interferindo diretamente na distância entre locus selecionado e a região que será analisada, podendo em diversos casos não ter região codificadora dentro da janela (figura 2-a), e em outros casos, analisando genes que estão em diferentes distâncias do locus referência, interferindo na interpretação dos resultados.<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/non_genic/non-genic.png)
<div align="center"><sub>Fig.2 Janelas formadas ao redor da variante sob seleção, "a" mostra que a janela não contem nenhum éxon, enquanto "b", mostra que a janela alcança o éxon adjacente. <sub></div>


<br/><p align="justify">Cada variante selecionada afeta de maneira distinta as regiões vizinhas, dependendo de alguns fatores, como a taxa de recombinação local e intensidade de seleção. Porém, se imaginarmos hipoteticamente que as 4 variantes da figura 1 apresentam a mesma capacidade de afetar a sua vizinhança, veremos que a distância do SNP selecionado e o próximo gene, pode nos indicar resultados diferentes . Embora a seleção esteja afetando a distribuição de variantes deletérias igualmente nas três janelas, se nossa hipótese inicial estiver correta, os resultados nos indicariam um load maior em d, em seguida c e ao final b. Isso por que dessas três opções, b é o mais distante do SNP selecionado e consequentemente o mais suscetível a seleção purificadora.<p>

<br/>
**Testando essa intuição com nossos dados**
<br/><p align="justify">Com os dados completos de Colonna, ou seja, formaremos janelas ao redor das variantes sob seleção positiva em regiões gênicas e não-gênicas, replicaremos algumas das análises já feitas, com a intenção de ver se a intuição, sobre como a adição dessas novas variáveis afetarão os resultados, se concretiza. Abaixo, um sumário dos genes que estaremos adicionando em nossos dados<p>

|GeneName     | n_snp| pdbpn| pn| ps| pb| pd1| pd2|  pnps| pdpb| pd1pneu| PHRED|
|:------------|-----:|-----:|--:|--:|--:|---:|---:|-----:|----:|-------:|-----:|
|NXNL2        |     2|     1|  1|  1|  0|   0|   1|  1.00|  Inf|    0.00| 18.37|
|SLC24A5      |     2|     1|  1|  1|  1|   0|   0|  1.00| 0.00|    0.00|  5.81|
|RP11-661C8.3 |     3|     1|  3|  0|  2|   0|   1|   Inf| 0.50|    0.00|  4.29|
|ARPC1A       |     3|     1|  2|  1|  1|   0|   1|  2.00| 1.00|    0.00| 22.48|
|NAA30        |     3|     1|  2|  1|  2|   0|   0|  2.00| 0.00|    0.00| 13.70|
|C16orf72     |     4|     1|  2|  2|  1|   1|   0|  1.00| 1.00|    0.33| 21.11|
|TRIP13       |     5|     1|  1|  4|  1|   0|   0|  0.25| 0.00|    0.00| 11.74|
|CRIP2        |     5|     1|  2|  3|  1|   1|   0|  0.67| 1.00|    0.25| 14.80|
|APPBP2       |     5|     1|  4|  1|  4|   0|   0|  4.00| 0.00|    0.00| 14.73|
|GCNT6        |     6|     1|  6|  0|  4|   1|   1|   Inf| 0.50|    0.20| 12.12|
|C6orf52      |     7|     1|  4|  3|  2|   0|   2|  1.33| 1.00|    0.00| 11.13|
|ADD3         |     7|     1|  6|  1|  4|   1|   1|  6.00| 0.50|    0.17| 20.46|
|CRIP1        |    10|     1|  6|  4|  2|   0|   4|  1.50| 2.00|    0.00| 18.63|
|C14orf80     |    11|     1| 10|  1|  7|   3|   0| 10.00| 0.43|    0.38| 18.03|
|GCNT2        |    12|     1| 12|  0|  6|   1|   5|   Inf| 1.00|    0.09| 18.98|
|MTA1         |    13|     1|  3| 10|  3|   0|   0|  0.30| 0.00|    0.00| 12.87|
|C20orf195    |    14|     1|  6|  8|  2|   1|   3|  0.75| 2.00|    0.08| 11.50|
|PTK6         |    14|     1|  7|  7|  7|   0|   0|  1.00| 0.00|    0.00| 10.37|
|SRMS         |    31|     1| 17| 14| 11|   3|   3|  1.21| 0.55|    0.11| 11.51|
|HELZ2        |   111|     1| 58| 53| 39|  12|   7|  1.09| 0.49|    0.12|  8.99|



<br/><p align="justify">A figura 3 nos mostra algumas análises realizadas apenas com as variantes mostradas acima. Em comparação aos resultados obtidos apenas com as variantes gênicas de Colonna, esses são mais próximos a média genômica, em aguns casos, sendo o oposto do que observamos até então. Como vemos na tabela, há muitos genes com poucos SNPs, o que poderia explicar os desvios de Pd1, Pd2 e Pb do genoma.<p>
<br/>
**Não-Gênicos**
![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/non_genic/just_non_genic.png)
<div align="center"><sub>Fig.3 Distribuição do resultado da pd1, pb, pd2, ps e heterozigosidade (htz), para 3000 reamostragem de janelas de 78kb, com variantes sob seleção positiva não-gênicas. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho.<sub></div>



<br/>
**Gênicos e Não-Gênicos**

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/non_genic/genic_and_non_genic.png)
<div align="center"><sub>Fig.4 Distribuição do resultado da pd1, pb, pd2, ps e heterozigosidade (htz), para 3000 reamostragem de janelas de 78kb, com variantes sob seleção positiva gênicas e não-gênicas. Ponto vermelho indica a mesma estatística para a amostra selecionada de mesmo tamanho.<sub></div>

<br/><p align="justify">Os Violin plots nos mostram que todas as nossas estatísticas foram perdidas quando adicionado os locus selecionados não-gênicos.<p>