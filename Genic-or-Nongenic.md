**Por quê escolhemos HighD gênicos**

<p align="justify">Aqui, discutiremos se a utilização de variantes fora de genes, do trabalho de Colonna e colaboradores, contribui ou prejudica a interpretação de nossos resultados. Para isso, é importante de início, nos atentarmos que nessa fase do estudo estamos trabalhando apenas com regiões codificadoras, ou seja, não temos medições de load para íntrons e regiões não-gênicas.<p>

<p align="justify">Até o momento, do trabalho de Colonna e colaboradores, escolhemos apenas as variantes que se encontram em regiões gênicas. Definimos uma janela na adjacência do locus selecionado, e em seguida, estudamos todos os genes que estão presentes dentro dessa janela. Essa escolha tem aspectos positivos e negativos. Seu ponto positivo, é que grande parte dos SNPs selecionados estão presentes em íntrons, com essa metodologia, conseguimos garantir que toda janela apresentará região codificadora. Caso a análise fosse feita apenas os dados presentes na janela, poderíamos ter inúmeras janelas sem éxons (Figura 1-a), ou com uma parcela pequena do gene sendo analisado (Figura 1-b). Com esse método, em todas as janelas teremos pelo menos 1 gene estudado. Em contrapartida, estaremos analisando genes com proporções desiguais de regiões codificadoras (tamanho e número de éxons) e em distâncias diferentes do locus selecionado. O que também pode interferir na interpretação do resultado.<p>


![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/non_genic/exon.png)
<div align="center"><sub>Fig.1 Janelas formadas ao redor da variante sob seleção, "a" mostra que a janela não contem nenhum éxon, enquanto "b", mostra que a janela alcança o éxon adjacente. <sub></div>

<br/><p align="justify">Incluir as variantes sob seleção positiva presentes em regiões não-gênicas aumentaria nosso conjunto de dados, e consequentemente o poder de responder nossas perguntas. Trabalhamos de inicio apenas escolhendo os SNPs de Colonna dentro de regiões gênicas. Essa escolha é justificada pela correlação direta entre queda da intensidade da força seletiva e a distância do locus selecionado. Como podemos ver na figura 2, ao incluir SNPs selecionados positivamente, que se encontram em regiões não-gênicas, estamos interferindo diretamente na distância entre locus selecionado e a região que será analisada, podendo em diversos casos não ter região codificadora dentro da janela (figura 2-a), e em outros casos, analisando genes que estão em diferentes distâncias do locus referência, interferindo na interpretação dos resultados.<p>

![]
(https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/non_genic/non-genic.png)
<div align="center"><sub>Fig.2 Janelas formadas ao redor da variante sob seleção, "a" mostra que a janela não contem nenhum éxon, enquanto "b", mostra que a janela alcança o éxon adjacente. <sub></div>