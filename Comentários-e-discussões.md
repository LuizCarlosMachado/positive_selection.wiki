---
**Luiz em 02-Dez-2016**
- Na page "re-amostragem" já estou usando o controle para anotações do Polyphen como sugerido na anotação anterior e justificado na page "PN ou "Pd1 + Pd2 + Pb".
- Eu tinha encontrado um resultado que esse filtro reduzia a distância entre PN/PS e a re-amostragem, a ponto de não ser mais significantemente menor que o controle ( o que seria bom). Mas refiz as mesmas análises 10 vezes em em 8 delas, o PN/PS, mesmo com o filtro, continua significantemente abaixo do controle. Provavelmente o P-value está na borda e variações na distribuição de re-amostragem provoca essa pequena oscilação. Assim, o filtro influencia muito pouco nosso estudo. Mas mantêm-lo me parece a escolha correta. 
- Esse filtro retirou da distribuição de Pb uma pequena calda fina com Pb baixos. Provavelmente alguns genes com pouco Pb que estavam sendo re-amstrados foram retirados por baixa anotação do Polyphen. Com esses novos resultados, acho esse o maior ganho do filtro, já que esse genes podem ter de fato poucos Pb ou a anotação ruim favorece a ter poucos Pb.

---
**Luiz em 29-Nov-2016**
- Tivemos problemas com a re-amostragem, iniciamos diversos testes para retirar o viés dos p-values da re-amostragem, eliminando o erro do tipo II. 
 - Em todos os meus códigos não constatei redução do víes, utilizando todas as re-amostragem feitas (std por SNPs, SFS por SNPs, Std por genes e SFS por SNPs).
 - O Jonatas porém, apresentou resultados que mostram que não há viés utilizando re-amostragem por genes. Aqui utilizei essa metodoligia de re-amostragem e refiz todos os testes do projeto. Aquí coloquei apenas os mais o importantes a serem discutidos no momento.
 - Retirei do grupo controle os loci classificados como Peri, HLA completo, e genes com assinatura de seleção balanceadora pela metodologia da Bárbara. 





---
**Luiz em 06-Set-2016**
- Fiz uma nova page com a discussão sobre trabalhar ou não com as variantes não gênicas de Colonna. 
 - Não consegui interpretar algumas coisas da figura 4. Nesse Violin plot temos a junção dos dados gênicos e Não-gênicos. Algumas coisas fazem sentido, resultados interdiários entre o uso de HighD gênicos e highD não-gênicos, como pensei que aconteceria e fiz uma discussão no texto. Ainda tô pensando... Continuo a noite. 

---

**Luiz em 12-Ago-2016**

- Fiz algumas análises, mas ainda faltam algumas tarefas importantes. 
 - Melhorar o controle do gráfico que varia o tamanho das janelas, implementando a reamostragem de janelas de mesmo tamanho das amostras, pra verificar se meus dados estão fora do desvio padrão da media normalizada pelo tamanho.
 - Quero terminar um gráfico de número de SNPs por distância ao locus selecionado, esbarrei no mesmo problema de reamostragem. Acho que ele é importante pra mostrar acúmulo de SNPs em nossas janelas, pra mim isso reforça evidência de carona.
 - Tentar esclarecer a história do PnPs.

- Podemos marcar um dia da semana pra eu atualizar o wiki? Eu fico mais confortável tendo um dia fixo, e podendo mudar, claro, de acordo com as necessidades semanais do projeto. Ficaria no mínimo um dia da semana. Tudo bem pra você? Eu pensei em quinta, pra nossa conversa de sexta, mas posso qualquer outro dia. 

---

**Luiz em 21-Jul-2016**

Discutido em reunião

- Análise exploratória em Europeus
 - Incluir todos os SNPs
 - Fazer análise de contingência para Pb1
 - Quantas vezes a janela atinge os genes vizinhos

- Nova abordagem 
 - Partir para uma nova abordagem com genes classicamente descritos sob seleção positiva, todas as análises feitas até agora serão colocadas em uma abordagem baseada em Colonna.


---

**DM em 21-Jul-2016**

Comentários sobre ["Análises exploratórias de populações Europeias"](https://github.com/LuizCarlosMachado/positive_selection/wiki/Popula%C3%A7%C3%B5es-Europeias)

- Sobre forma, busque trabalhar o texto da maneira melhor possível. Há algumas frases com redação pouco clara, e a minha ideia é que se os textos aqui estiverem claros, eles servirão de ponto de partida para a dissertação. Posso editar alguns trechos para ilustrar formas de melhorar.

 - Um exemplo. Você se refere a "Com essa janela, trabalhamos com 490 SNPs compondo 35 genes", mas na verdade a redação mais fácil de entender seria "Com janelas desse tamanho delimitamos 35 regiões do genoma, dentro das quais há 490 SNPs".  

- Sobre os genes usados, notei alguns casos clássicos de genes selecionados em europeus que não aparecem na lista. Entre esses temos o da lactase (LCT) o um de pigmentação (SLC24A5). Eu acho importante você ter em mãos uma revisão detalhada com base em estudos de seleção no 1000 Genomas, para termos uma lista muito confiável de genes selecionados. Talvez esses dois genes não apareçam como selecionados no 1000G, mas vale verificar. 

- Eu ainda não estou enxergando uma conclusão clara quanto à análise do SFS.

- Tente apresentar os resultados numa sequência apropriada. Por exemplo, me parece quando você explora PdbPn = 1 como critério de inclusão você está definindo quais genes devem entrar nas análises para o teste de enriquecimento de deletérias. Sendo assim, isso deveria vir antes dos resultados apresentados usando os violin plots. Porém, caso os violin plots tenham sido realizados sem esse filtro de PdbPn = 1, isso deveria ser dito.

- Os resultados para a tabela de contingência estão feitos apenas para Pn/Ps, entretanto o seu único resultado significativo é para Pd1. Dois pontos aqui: você precisa explicar o que significa esse "Pd1" (o que está sendo estimado e como). Em segundo lugar, dada essa significância, me parece que para a tabela de contingência seria importante justamente ver se há enriquecimento dessa categoria.

- Na discussão final, você se refere a possíveis erros. Para podermos planejar formas de corrigi-los é importante que você seja mais específico sobre a natureza dos erros dos quais suspeita. Erros no uso das coordenadas com diferentes versões do genoma? Erro ao demarcar a janela?

---

**Luiz em 13-Julho-2016**

- Alguns comentários sobre o documento e os próximos passos.

 - O Documento reduziu, como conversamos, os gráficos de MAF seriam redundantes aos de logMAF, e os cortes de MAF reduziriam muito a quantidade de SNP. Assim, estou trabalhando apenas com MAF>0 e gráficos de logMAF. 

 - Todo conteúdo gerado do Wiki até o momento tenho documentado, apenas estou colocando atualizações. Mantenho os Wikis anteriores documentados no local,  porque não achei no GitHub o mesmo padrão de controle de versões que eles têm para scripts, achei prudente manter os markdown anteriores salvos.   
 
 - A média da taxa de heterezigosidade da janela selecionada de 0.039, e do controle 0.056, vou fazer reamostragens do controle para o tamanho da amostra e monto o gráfico para a próxima rodada.
 
 - Vou voltar aos dados iniciais da Colonna buscando possíveis erros e pensei também em retomar aquela sua ideia de olhar genes já classicamente descritos como positivamente selecionados.
 
 - Destrinchar o Chun e Fay ainda tá na lista é a próxima tarefa que farei. 
___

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