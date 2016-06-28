
<center> <h1>Análises Exploratórias<center> <h1>

<br/>
<p style="text-align: justify;">No presente documento partimos do pressuposto que a lista de genes fornecida por Colonna e colaboradores, compreende um conjunto de genes com evidência forte para seleção recente (documentado pela alta diferenciação) e com achados robustos (pois há apoio para a hipótese seletiva com base em outros estudos). Nesse sentido, esses loci constituem um conjunto ideal para testar nossa hipótese a respeito do acúmulo de mutações deletérias em regiões adjacentes a sítios selecionados. Assumimos que o alelo derivado está sob seleção, situação mais frequentemente encontrada na espécie humana.<p>

<p style="text-align: justify;">Aqui, montaremos diversos Site Frequency Spectrum (SFS) para observarmos o comportamento de variantes no genoma europeu. Para eleger as regiões sob seleção positiva, escolhemos os sítios altamente diferenciados entre europeus e africanos, e esses, comparamos com o resto do genoma. No total, temos 30 genes e o número de SNPs variam nos cenários propostos <br/><br/>

#### SNPs Codificadores ( Sinônimos e Não Sinônimos)
<p style="text-align: justify;"> SFS formados por todos os SNPs em três cenários diferentes: 1) SFS utilizando LogMAF; 2) SFS utilizando MAF; 3) SFS utilizando MAFs acima de 1%, visando excluir variantes muito raras.<br/><br/>

#####Cenário 1.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_coding_positive.png)

 <center><small>Fig.1 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 10k comportando 296 SNPs</small></center><br/>

#####Cenário 2.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/seg_rodada/sfs_coding_positive.png)
 <center><small>Fig.2 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando MAF, janela de 10k comportando 296 SNPs</small></center><br/>
 
#####Cenário 3.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/ter_rodada/sfs_coding_positive.png))
<center><small>Fig.3 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu,usando MAFs maiores que 1%, janela de 10k comportando 59 SNPs</small></center><br/>

<p style="text-align: justify;">É importante ressaltar que nesse cenário, o corte de frequência foi resposável pela queda de SNPs selecionados de 296 para 59, formando um cenário com poucas variantes. Aumentamos a janela para 20k (o dobro dos cenários mostrados) objetivando conseguir um número maior de SNPs com o mesmo corte inicial de MAF, e obtivemos 77 SNPs. Quanto maior a janela, maior a diversidade se aproxima da média genomica, como o ganho de SNPs não foi significativo, mantivemos a janela de 10k.<br/><br/>


#### Não-Sinônimos
<p> SFS formados por SNPs não-sinônimos em três cenários diferentes: 1) SFS utilizando LogMAF; 2) SFS utilizando MAF; 3) SFS utilizando MAFs acima de 1%, visando excluir variantes muito raras.<br/><br/>

##### Cenário 1.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_non_synonymous_positive.png)
<center><small>Fig.1 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 10k comportando 296 SNPs</small></center><br/>

#####Cenário 2.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/seg_rodada/sfs_non_synonymous_positive.png))
 <center><small>Fig.2 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando MAF, janela de 10k comportando 296 SNPs</small></center><br/>
 
 
#####Cenário 3.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/ter_rodada/sfs_non_synonymous_positive.png))
<center><small>Fig.3 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu,usando MAFs maiores que 1%, janela de 10k comportando 59 SNPs</small></center><br/>


#### Sinônimos
<p> SFS formados por SNPs sinônimos em três cenários diferentes: 1) SFS utilizando LogMAF; 2) SFS utilizando MAF; 3) SFS utilizando MAFs acima de 1%, visando excluir variantes muito raras.<br/><br/>

##### Cenário 1.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/prim_rodada/sfs_synonymous_positive.png))
<center><small>Fig.1 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 10k comportando 296 SNPs</small></center><br/>

#####Cenário 2.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/seg_rodada/sfs_synonymous_positive.png))
 <center><small>Fig.2 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando MAF, janela de 10k comportando 296 SNPs</small></center><br/>
 
#####Cenário 3.
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/ter_rodada/sfs_synonymous_positive.png))
<center><small>Fig.3 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu,usando MAFs maiores que 1%, janela de 10k comportando 59 SNPs</small></center>


#### Tarefas para se discutir em reunião

<p> Para próxima semana, quais passos seguir? Segue lista de tarefas que acredito serem importantes para esta etapa<p> 

- Criar um sumário dos dados, afim de facilitar a observação padrões claros nas amostras, que algumas vezes se perdem nas análises (algo parecido com a tabela que o Jonatas criou, contendo o número das variáveis para todas as populações)
- montar uma tabela de contingência, contendo variantes sinônimas e não-sinônimas, e testar se existe diferença na distribuiçao dessas variantes entre controle e amostra, para diferentes cortes de MAF e tamanhos de janelas, utilizando o teste de fisher
- Refazer as análises com outras regiões e populações, seguindo Colonna ou pesquisando genes selecionados positivamente em diferentes partes do mundo.
