# <div align="center"> Testando os Bootstrap</div>

<p align="justify">A fim de verificar se a metodologia de re-amostragem poderia introduzir viés de significância sobre os testes estatísticos, realizamos simulações sobre as Hipóteses Nulas e traçamos o histograma dos valores de p.<p>
<p align="justify">Nas simulações, foram amostrados 50 genes aleatórios 1000 vezes e se mediu o p-valor de várias estáticas usando 3 estratégias de bootstrap.<p>

- Std: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma.
- Sfs: compara a estatística com um conjunto de snps re-amostrados aleatoriamente no genoma controlando pelo espectro de freqüência alélica (SFS).
- Gene: compara a estatística com snps em um conjunto de genes aleatórios controlando o SFS.

--------------------------

```
data <- fread("~/Dropbox/laboratorio/data/eur.maf.tsv") 
```
### Std Bootstrap 
```
p_valor_tab<-as.data.frame(matrix(NA,1,7))
for(j in 1:1000){
  # Sample dos genes e gravamos pra ser lido no set_snp_selection
  genes<-select(data[data$GeneName%in%sample(data$GeneName, 50)], POP, CHR, GeneName)
  write.table(genes, "~/Dropbox/laboratorio/data/bootstrap_teste.tsv", row.names=F)
  
  
  luiz <- 
    unique(fread('~/Dropbox/laboratorio/data/bootstrap_teste.tsv'))
  system.time(
    data2 <-
      set_snv_selection(data = data[Consequence %in% c("SYNONYMOUS", "NON_SYNONYMOUS")],
                        selected_genes = luiz[,GeneName])
  )
  
  std_boot <-std_bootstrap_control(data2, region = c("positive"), n_samples = 1000)
  controle <- as.data.frame(eval_load(std_boot,  groups = c("POP", "replica")))
  positive <- cbind(c("A"),as.data.frame(eval_load(data2[selection %in% c("positive")], groups = c("POP")))) 
  p_valor<-c(NA)
  for(i in 3:ncol(controle)){
    p_valor[i-2]<-sum(controle[ ,i]< positive[,i])/length(controle[,i])}
  p_valor_tab[j,]<-p_valor
}
colnames(p_valor_tab)<- colnames(positive)[3:ncol(positive)]
p_valor_std_boot <- p_valor_tab

```

### Sfs Bootstrap 
```
p_valor_tab<-as.data.frame(matrix(NA,1,7))
for(j in 1:1000){
  # Sample dos genes e gravamos pra ser lido no set_snp_selection
  genes<-select(data[data$GeneName%in%sample(data$GeneName, 50)], POP, CHR, GeneName)
  write.table(genes, "~/Dropbox/laboratorio/data/bootstrap_teste.tsv", row.names=F)
  luiz <- 
    unique(fread('~/Dropbox/laboratorio/data/bootstrap_teste.tsv'))
  system.time(
    data2 <-
      set_snv_selection(data = data[Consequence %in% c("SYNONYMOUS", "NON_SYNONYMOUS")],
                        selected_genes = luiz[,GeneName])
  )
  
  sfs_boot <-sfs_bootstrap_control(data2, region = c("positive"), n_samples = 1000)
  controle <- as.data.frame(eval_load(sfs_boot,  groups = c("POP", "replica")))
  positive <- cbind(c("A"),as.data.frame(eval_load(data2[selection %in% c("positive")], groups = c("POP")))) 
  p_valor<-c(NA)
  for(i in 3:ncol(controle)){
    p_valor[i-2]<-sum(controle[ ,i]< positive[,i])/length(controle[,i])}
  p_valor_tab[j,]<-p_valor
}
colnames(p_valor_tab)<- colnames(positive)[3:ncol(positive)]
p_valor_sfs_boot <- p_valor_tab
```


### Gene Sfs Bootstrap 
```
p_valor_tab<-as.data.frame(matrix(NA,1,7))
for(j in 1:5){
  # Sample dos genes e gravamos pra ser lido no set_snp_selection
  genes<-select(data[data$GeneName%in%sample(data$GeneName, 15)], POP, CHR, GeneName)
  write.table(genes, "~/Dropbox/laboratorio/data/bootstrap_teste.tsv", row.names=F)
  
  
  luiz <- 
    unique(fread('~/Dropbox/laboratorio/data/bootstrap_teste.tsv'))
  system.time(
    data2 <-
      set_snv_selection(data = data[Consequence %in% c("SYNONYMOUS", "NON_SYNONYMOUS")],
                        selected_genes = luiz[,GeneName])
  )
  
  gene_sfs_boot <- gene_sfs_bootstrap_control(data2, region = c("positive"), n_samples = 100)
  controle <- as.data.frame(eval_load(gene_sfs_boot,  groups = c("POP", "replica")))
  positive <- cbind(c("A"),as.data.frame(eval_load(data2[selection %in% c("positive")], groups = c("POP")))) 
  p_valor<-c(NA)
  for(i in 3:ncol(controle)){
    p_valor[i-2]<-sum(controle[ ,i]< positive[,i])/length(controle[,i])}
  p_valor_tab[j,]<-p_valor
}
colnames(p_valor_tab)<- colnames(positive)[3:ncol(positive)]
p_valor_gene_sfs_boot <- p_valor_tab
```