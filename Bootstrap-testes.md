# <div align="center"> Testando os Bootstrap</div>

<p align="justify">A fim de verificar se a metodologia de re-amostragem poderia introduzir viés de significância sobre os testes estatísticos, realizamos simulações sobre as Hipóteses Nulas e traçamos o histograma dos valores de p.<p>
<p align="justify">Nas simulações, foram amostrados 50 genes aleatórios 1000 vezes e se mediu o p-valor de várias estáticas usando 3 estratégias de bootstrap.<p>

- Std: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma.
- Sfs: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma controlando pelo espectro de freqüência alélica (SFS).
- Gene: compara a estatística com snps em um conjunto de genes aleatórios controlando o SFS.

--------------------------
### Std Bootstrap 

<code> 
p_valor_tab<-as.data.frame(matrix(NA,1,7))
for(j in 1:1000){
  # Sample dos genes e gravamos pra ser lido no set_snp_selection
  genes<-select(data[data$GeneName%in%sample(data$GeneName, 50)], POP, CHR, GeneName)
  write.table(genes, "~/Dropbox/laboratorio/data/bootstrap_teste.tsv", row.names=F)
  </code>