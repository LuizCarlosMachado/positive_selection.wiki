**DM em 29-Junho-2016**

- Alguns comentários sobre o documento

 - [X] Organize a wiki para ter um "home" e um documento separado em que vamos colocando resultados e discussões.

 - [X] Coloque sempre a data associada a cada atualização (inclusão de novas análises, etc). Veja a wiki do projeto de RNAseq para ter uma ideia.
 
 - [X] Justificativa inicial está clara e convincente. O complemento ideal seria a inclusão da lista de genes ou uma ideia de quantos genes pertencem a esse conjunto.

 - [X] A análise é descrita como fazendo o seguinte: "escolhemos os sítios altamente diferenciados entre europeus e africanos, e esses, comparamos com o resto do genoma". Isso dá a impressão que só foram comprados os próprios sítios altamente diferenciados, que hipotetizamos estarem sob seleção. Mas na verdade deve haver uma janela em torno dos sítios selecionados. Tente deixar isso mais claro.

 - [X] Você fala que janela de 10k comporta 296 SNPs. Isso significa que há uma janela para cada um dos genes selecionados. Novamente, veja que é importante saber quantos genes temos. 

 - [X] Quando você diz "É importante ressaltar que nesse cenário..." você não explicita qual dos cenários tem em mente.

- Comentários sobre planejamento.

  - [X] O que essa análise de SFS lhe informou? Faltou uma conclusão sobre essas análises (ou mesmo sobre o fato delas serem inconclusivas). Mas de qualquer forma, é importante encerrar as análises com uma recado sobre o que elas revelam.

 - [X] O sumário dos dados, listando genes usados etc., é importante.

 - [X] A ideia de uma tabela de contingência é interessante, é uma boa forma de testar se há diferenças entre os genes sob estudo e os controle. Acho interessante. Porém, como você vai lidar com o fato do controle ser definido por um pool de genes gigantesco, em relação aos selecionados? Teria que re-amostrar e ver o resultado da tabela em cada re-amostragem.

 - [X] Sobre estudar outras regiões, sugiro de início focar nos Europeus, para os quais há mais casos de seleção positiva documentada. 

 - Sugiro fazer uma leitura atenta do paper Chun e Fay, pois de certa forma você está replicando as análises deles, porém com outro dataset. Você tb pode considerar que seu estudo examina um conjunto de sítios maior, pois também pode vir a usar o scores que vêem se há mudanças deletérias nas regiões não-codificadoras.

 - [X] De modo geral, acho que as análises propostas devem incluir ideias bem objetivas, referentes a coisas que serão feitas de imediato, além de metas mais amplas. Metas específicas são mais fáceis de discutirmos e implementarmos. Acho que você lista metas nessas duas categorias, o que é bom.

---------------------------------------------------------------------------------------------------------------



**Luiz em 13-Julho-2016**

- Alguns comentários sobre o documento e os próximos passos.

 - O Documento reduziu, como conversamos, os gráficos de MAF seriam redundantes aos de logMAF, e os cortes de MAF reduziriam muito a quantidade de SNP. Assim, estou trabalhando apenas com MAF>0 e gráficos de logMAF. 

 - Todo conteúdo gerado do Wiki até o momento tenho documentado, apenas estou colocando atualizações. Mantenho os Wikis anteriores documentados no local,  porque não achei no GitHub o mesmo padrão de controle de versões que eles têm para scripts, achei prudente manter os markdown anteriores salvos.   
 
 - A média da taxa de heterezigosidade da janela selecionada de 0.039, e do controle 0.056, vou fazer reamostragens do controle para o tamanho da amostra e monto o gráfico para a próxima rodada.
 
 - Vou voltar aos dados iniciais da Colonna buscando possíveis erros e pensei também em retomar aquela sua ideia de olhar genes já classicamente descritos como positivamente selecionados.
 
 - Destrinchar o Chun e Fay ainda tá na lista é a próxima tarefa que farei. 
