#<div align="center"> Resultados </div>#

<p align="justify">A fim de verificar se a metodologia de re-amostragem poderia introduzir viés de significância sobre os testes estatísticos, realizamos simulações sobre as Hipóteses Nulas e traçamos o histograma dos valores de p.<p>
<p align="justify">Nas simulações, foram amostrados 50 genes aleatórios 1000 vezes e se mediu o p-valor de várias estáticas usando 3 estratégias de bootstrap.<p>

- Std: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma.
- Sfs: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma controlando pelo espectro de freqüência alélica (SFS).
- Gene: compara a estatística com snps em um conjunto de genes aleatórios controlando o SFS.

O resultado dessas simulações é apresentado na figura abaixo:

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/sanity_test.png)
<div align="center"><sub><sub></div>
<br/>


<p align="justify">Após verificar que sob alguns cenários a re-amostragem impõe um viés as estatísticas, se decidiu utilizar da re-amostragem por genes, que, como visto na figura acima, apresentam resultados confiáveis para nossas perguntas.<p>

<p align="justify"> Da base de dados que vinha sendo utilizado, modificamos também nosso corte de frequência mínima. Ele era muito rigoroso e estávamos perdendo SNPs confiáveis para as análises. A seguir os resultados utilizando a re-amostragem por gene e o novo conjunto de dados entendo mais SNPs.<p>

##<div align="center">Site Frequency Spectrum (SFS)</div>##

O Espectro de Frequências Alélicas ( \(Site Frequency Spectrum\), SFS) é uma contagem do número de polimorfismos existente em diferentes classes de frequência numa amostra. Aqui, comparamos o SFS das janelas centradas em SNPs HighD e janelas vindas de outras regiões do genoma, pois podem dar indícios de uma possível manutenção de mutações deletérias no grupo $positivo$. Assim, Se montou $SFS$ comparando $SNPs$ codificanres e deletérios do grupo $positivo$ com o grupo $controle$.

<br/>
**SNPs Codificadores ( Sinônimos e Não Sinônimos)**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.2 Loci ligados a genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 717 SNPs<sub></div>

<br/>
<p align="justify">Se nossa hipótese estiver correta, a seleção positiva está permitindo a manutenção de variantes em sítios vizinhos por efeito carona. Desta forma, esperamos que ao excluir as variantes raras, que, como visto nos SFS estão presentes em grandes quantidades nas duas categorias, acentuaríamos as diferenças entre controle e a janela selecionada. Para testar se existe diferença na composição de polimorfismos entre a janela selecionada e genoma, e, se os cortes iniciais de MAFs vão de encontro com nossa previsão, montamos tabelas de contingências para diferentes cortes iniciais de MAFs e expusemos os dados a um teste exato de Fisher. Como PnPs apresentou um resultado ainda pouco compreendido, aqui, montaremos as tabelas para as variantes Pd1 e vamos compara-las com o genoma utilizando a soma de Pb e Ps (Pneu) como variáveis que flutuam de acordo com a demografia.<p>

<br/>
**Probably Damaging**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.3 Loci ligados a genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 717<sub></div>
<br/>
   
|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 116     | 530      | 
|**Control**    | 28316   | 164158   |

*p-value = 0.02251*
<br/>

**Probably Damaging com MAF maior que zero**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive001.png)
<div align="center"><sub>Fig.4 Loci ligados a genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 200k comportando 717<sub></div>
<br/>

|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 45      | 252      | 
|**Control**    | 9443    | 82962   |

*p-value = 0.004417*
<br/>

##<div align="center"> Estatísticas variadas no Violin Plot</div>##

<br/>
**Probably Damaging maior que 0.1%**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/genic_violin.png)
<div align="center"><sub>Fig.5 Distribuição do resultado das variáveis Pn, Pd1, Pd2, Pb, Ps, assim como das estatísticas Pn/Ps e Pdel/Pneu para 3000 re-amostragem. Ponto preto indica a mesma estatística para as janelas selecionadas. Controle e Selecionado apresentam o mesmo número de genes e SNPs dentro do mesmo espectro de frequências em todas as re-amostragem.<sub></div>
<br/>

**Conclusão Parcial**

<p align="justify"> A re-amostragem que estávamos utilizando, como visto na figura 1, apresenta um viés para P-values extremos, caracterizando um erro do tipo II. As análises refeitas com a nova re-amostragem, que elimina esse viés, apresenta os mesmos resultados que as análises anteriores em todas as estatística, o P-value de todos os testes mudou, porém não o suficiente para tornar as estatísticas não-significantes. <p>