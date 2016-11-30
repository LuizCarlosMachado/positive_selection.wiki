
<p align="justify">Essa página é mais uma exploração de dados com o objetivo de compreender por que a estatística Pn/Ps, em todas as análises anteriores difere, fortemente da estátistica Pd1/Pneu <p>

**Uso de PN ou " Pd1 + Pd2 + Pb"**
<p align="justify">A Polyphen classifica os SNPs PN em Pd1, Pd2 e Pb. Assim a estatística PN/PS deveria apresentar os mesmos resultados de (Pd1+ Pd2 + Pb)/PS. A diante segue essas duas estatísticas comparadas com 2000 re-amostragem por genes controladas por MAF<p>



<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.1 Estatísticas PN/PS e PN_Poly/PS, sendo PN_Poly definida como a soma de Pd1, Pd2 e Pb divididas po PS. As estatísticas são comparadas com 2000 re-amostragens por genes controlados pelo MAF<sub></div>


<p align="justify">É importante entender que nem todos os SNPs anotados são classificados pelo Polyphen. Na comparação anterior os SNPs do grupo "positivo" passaram por um filtro que retirava genes com poucos SNPs anotados pelo Polyphen. O controle não passou por essa filtragem. Então podemos concluir que esse artefato metodológico estária influenciando na diferença entre as estatísticas. Para quantificar a diferença pode-se somar as variáveis anotadas pelo Polyphen e compara-las com o PN, se a diferença for pequena, as estatísticas PN/PS  e PN_Poly deveriam apresentar os mesmos resultados.<p>


<br/>
**Comparação entre PN e " Pd1 + Pd2 + Pb" sem filtro de anotação**

|               | **PN** | **Pd1 + Pd2 + Pb** | **Diferença** |**Proporção** |
|:-------------:|:-------:|:--------:| :--------:| :--------:|
|**Positive**   | 405     | 405      | 0      |0      |
|**Control**    | 132552   | 125187   | 7365   |0.0555631   |


<p align="justify">A estratégia para comparar essas duas estatísticas sem esse viés foi trabalhar apenas com os genes com alta sobreposição entre PN e anotações do Polyphen. Para isso, retiramos os genes que apresentavam poucos SNPs apresentados e repetimos as análises.<p>


<br/>
**Comparação entre PN e " Pd1 + Pd2 + Pb" com filtro de anotação**

|               | **PN** | **Pd1 + Pd2 + Pb** | **Diferença** |**Proporção** |
|:-------------:|:-------:|:--------:| :--------:| :--------:|
|**Positive**   | 405     | 405      | 0      |0      |
|**Control**    | 115042   | 115036   | 6   |5.215487e-05 ~ 0   |

<br/>
![](https://github.com/LuizCarlosMachado/positive_selection/blob/master/Figures/positive/total/sfs_coding_positive.png)
<div align="center"><sub>Fig.2 Estatísticas PN/PS e PN_Poly/PS, sendo PN_Poly definida como a soma de Pd1, Pd2 e Pb divididas po PS. As estatísticas são comparadas com 2000 re-amostragens por genes controlados pelo MAF. Os genes escolhidos para essa análise apresentam alta correlação entre PN e (Pd1+Pd2+Pb) <sub></div>

