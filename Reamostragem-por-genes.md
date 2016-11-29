#<div align="center"> Resultados </div>#

<p align="justify">A fim de verificar se a metodologia de re-amostragem poderia introduzir viés de significância sobre os testes estatísticos, realizamos simulações sobre as Hipóteses Nulas e traçamos o histograma dos valores de p.<p>
<p align="justify">Nas simulações, foram amostrados 50 genes aleatórios 1000 vezes e se mediu o p-valor de várias estáticas usando 3 estratégias de bootstrap.<p>

- Std: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma.
- Sfs: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma controlando pelo espectro de freqüência alélica (SFS).
- Gene: compara a estatística com snps em um conjunto de genes aleatórios controlando o SFS.

O resultado dessas simulações é apresentado na figura abaixo:

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/sanity_test.png)
<div align="center"><sub>Fig.9 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>
<br/>


<p align="justify">Resultados das estatísticas com re-amostragem por genes controlados pelo MAF<p>

##<div align="center">Site Frequency Spectrum (SFS)</div>##

<br/>
**SNPs Codificadores ( Sinônimos e Não Sinônimos)**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.6 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>

<br/>
**Probably Damaging**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive.png)
<div align="center"><sub>Fig.9 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>
<br/>

**Probably Damaging**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_probably_damaging_positive001.png)
<div align="center"><sub>Fig.9 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>
<br/>


##<div align="center"> Estatísticas variadas no Violin Plot</div>##

<br/>
**Probably Damaging maior que 0.1%**
<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/genic_violin.png)
<div align="center"><sub>Fig.9 Genes selecionados positivamente na Europa, sendo comparados com o resto do genoma europeu, usando logMAF, janela de 78k comportando 520 SNPs<sub></div>
<br/>

**Tabela de contingência**
<br/><p align="justify"> Se nossa hipótese estiver correta, a seleção positiva está permitindo a manutenção de variantes em sítios vizinhos por efeito carona. Desta forma, esperamos que ao excluir as variantes raras, que, como visto nos SFS estão presentes em grandes quantidades nas duas categorias, acentuaríamos as diferenças entre controle e a janela selecionada. Para testar se existe diferença  na composição de polimorfismos entre a janela selecionada e genoma, e, se os cortes iniciais de MAFs vão de encontro com nossa previsão, montamos tabelas de contingências para diferentes cortes iniciais de MAFs e expusemos os dados a um teste exato de Fisher. Como PnPs apresentou um resultado ainda pouco compreendido, aqui, montaremos as tabelas para as variantes Pd1 e vamos compara-las com o genoma utilizando a soma de Pb e Ps (Pneu) como variáveis que flutuam estocasticamente <p>
<br/>
**MAF maior que zero**
<br/>
   
|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 116     | 530      | 
|**Control**    | 28316   | 164158   |

*p-value = 0.02251*
<br/>
**MAF maior que 0.001**
<br/>

|               | **Pd1** | **Pneu** | 
|:-------------:|:-------:|:--------:| 
|**Positive**   | 45      | 252      | 
|**Control**    | 9443    | 82962   |

*p-value = 0.004417*
<br/>