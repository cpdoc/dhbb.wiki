
[[https://us-south.knowledge-studio.watson.cloud.ibm.com/knowledge-studio/tools/app/rzhz11/tn7z9g4i0uq17s4e/ui/#/][IBM Watson Knowledge Studio Instance]]

No sistema de tipos atual, anotamos poucas entidades, priorizando as entidades que, se anotadas, poderão facilitar ou ajudar a corrigir as análises sintáticas. Uma grande fonte de inspiração para o projeto de anotação do DHBB é o projeto [[https://catalog.ldc.upenn.edu/LDC2013T19][OntoNotes]].

O [[https://dominoweb.draco.res.ibm.com/FB16D9292E24319F852577A60047FBB8.html][KLUE Annotation Guidelines - Version 2.0]] da IBM também contém boas referências sobre os tipos que definimos abaixo.

** GPE

A sigla é de `geopolitical entity`. Nomes de paises, estados, cidades ou qualquer outro local identificado por um nome, tipicamente coisas que aparecem em mapas. Não entram aqui nomes de lugares geográficos (montanhas, regiões, lagos, mares etc), talvez um tipo específico possa ser definido. 

Dois tipos de lugares constumam aparecer no DHBB: o GEOPOLÍTICO, ou seja, espaços delimitados política e/ou administrativamente (Distrito Federal, Rio de Janeiro, Nordeste), documentado acima; O CONSTRUÍDO, como instalações e construções (Embaixada do Brasil, Palácio de Ondina, Palácio Guanabara, Porto de Alcântara) ainda não temos tipo para este.

** Pessoa

Nomes de pessoas.

** Instituicao

Nomes de instituições, grupos, comissões, nomes de jornais/revistas ou qualquer outra entidade/organização composta por pessoas para um dado fim. Qualquer entidade comercial, militar, educacional ou civíl está neste grupo. Engloba empresa privada ou governamental; instituições de um modo geral; órgãos de um modo geral; organizações político-administrativas; instâncias de um modo geral; e grupos de indivíduos (formalizados ou não) que detenham um nome cristalizado (comissões, grupos guerrilheiros, etc).   

A decisão mais complicada durante a anotação e o escopo que deve ser tomado para identificação do nome. Em aberto temos o problema de como tratar nomes de entidade alinhados à outros nomes como `[Universidade Federal do [Rio de Janeiro]/GPE]/INSTITUICAO`. Este fenômeno é tão comum no DHBB que talvez mereça um tratamento adequado ao invés da simples decisão de tratar todo o span como instituição ou desmembrar como instituição e GPE.

Por exemplo, anotamos por enquanto, `Tribunal Regional Eleitoral do Rio de Janeiro` sendo tudo uma instituição. Mas isto pode ser um problema para o aprendizado da maquina primeiro por acabar ficando uma anotação longa. Segundo porque não capturamos o fato deste nome ter uma estrutura interna. 

Na documentação do [[https://cloud.ibm.com/docs/watson-knowledge-studio?topic=watson-knowledge-studio-user-guide][WKS]]:

1. Some decisions regarding annotation guidelines are arbitrary, like whether car trim lines should be considered part of model names, such as Camry or Camry LX. Which of the policies is chosen is far less important than that the project team agrees on one or the other and annotates in accordance with that policy consistently.

2. Avoid overlapping mentions, which are two different entity type labels that are applied to a single phrase in a document. For example, given the sentence, She donated her father's journals to the JFK Library., you would overlap mentions if you annotate JFK=PERSON and JFK Library=LOCATION for the single phrase JFK Library. The use of the term is more about the library than the person in this sentence, so only the latter annotation should be applied.

Existem pesquisas sobre isso, https://www.aclweb.org/anthology/N18-1079/, talvez em algum momento seja interessante investigar isso. 

** Data

Expressões temporais em geral. Aqui entram data, expressões que remetam a um determinada data em qualquer granularidade ou expressões que remetam a duração, um intervalo de tempo. A decisão mais difícil é quando incluir ou não preposições como parte da anotação. O risco aqui é o nome ‘data’ dado ao tipo ser muito restrito. Um nome melhor seria `expressão de tempo` ou `expressão temporal`, é isso que queremos anotar com este tipo. Pode ser que no futuro seja importante refinar este tipo e reconhecer subtipos, mas o objetivo inicial é capturar todas as expressões que remetem a um momento ou intervalo entre momentos, considerando as diferentes níveis: século, ano, mês, dia ou mesmo hora etc.

As únicas coisas que ficam fora deste tipo são períodos que recebem nomes como `Segunda Guerra Mundial`, veja abaixo *Período*. Incluir nomes no mesmo tipo iria confundir muito o sistema.

A expressão deve ser mais inclusiva possível. Então `dia 12 de março de 1999` é melhor que apenas `12 de março de 1999`. O mesmo para `ano 1999`. Entendendo o tipo como expressão temporal, estas incluem não apenas um momento específico mas também um período/intervalo de tempo. Logo `1991-1995` seria um anotação, de um intervalo. O mesmo para `entre março de 1999 e abril de 2000`. 

Este ultimo caso levanta outro problema: incluir ou não as preposições? `no dia 3 de agosto` ou apenas `dia 3 de agosto`? Note que `no` é uma contração no Português em+o, e pensando assim na verdade temos `em o dia 3 de agosto`. E `entre março de 1999 e abril de 2000` ou apenas `março de 1999 e abril de 2000`? Aqui tirar o `entre` parece não capturar toda o significado de intervalo. Por enquanto, podemos usar nossas intuições assumindo a intenção de anotar o span do texto que captura toda a expressão temporal. 

** Lei

Nomes de leis, projetos de leis, acordos, decretos, tratados, decisões ou casos judiciais. Em suma, qualquer documento com valor legal. Indiscutivelmente o nome `lei` não parece ser adequado para o tipo, isto pode ser revisado.

Um possivel melhor nome seria `formulação política: planos, programas, projetos, reformas e alianças (Projeto de Irrigação Formoso, Aliança para o Progresso, Plano Collor, Programa de Estabilização Monetária, Reformas de Base] quanto acordos, tratados e cooperações (Acordo Nuclear Brasil-Alemanha, Acordo Comercial Brasil-Estados Unidos, Acordo MEC-USAID, Tratado de Cooperação Amazônica), além de leis, decretos, códigos e constituições.

** Periodo

Nomes de períodos históricos. Por exemplo, `Segunda Guerra Mundial`. A idéia deste tipo foi capturar expressões temporais que recebem nomes próprios e geralmente são grafadas em maiusculas. 

Podemos usar o nome `evento` talvez. Uma ocorrência pública marcante e nomeada (guerra, manifestação, desfile, deposição, revolta, golpe, passeata, atentado, reunião). 

** Documento

Este tipo para gerar bastante confusão com `lei`. Existe para qualquer outro documento que não tenha um valor legal mas seja relevante de anotação. Em algum momento usamos para anotação de títulos de trabalhos como livros, artigos etc. Suspeito que isto pode gerar grande confusão para o sistema, mas por outro lado, parece bastate relevante para IE dos dados do DHBB. Em especial, muitos verbetes terminam com a bibliografia do verbetado.

Podemos ainda futuramente distinguir documentos em dois tipos básicos: os de produção privada (obras produzidas pelos biografados, cartas, anotações e diários); e os de imprensa, para jornais e revistas. Mas se formos assim definir, deve ficar claro que uma revista é uma instituição e também um veículo de informação. Documentos seriam artigos neste veículo.
