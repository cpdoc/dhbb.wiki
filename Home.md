1. [Léxicos no Git](https://github.com/cpdoc/dhbb/tree/master/dic) (Git)

1. [Diretrizes para anotação de entidades no DHBB](https://docs.google.com/document/d/1jsVQ1nG1RHYNNqS5RkCsBje2Y-Bath5VDLWSIDJXum8/edit)

1. [Relatório sobre definições das categorias para o DHBB e o alinhamento com as tags semânticas do PALAVRAS](https://docs.google.com/document/d/1EmsIrWqDmV1-U59AGqYYbWlIpnH-4TlkO95w-mSVeIc)

1. [Relatório sobre NER: critérios de identificação e como lidar com entidades encaixadas](https://docs.google.com/document/d/181y_zhZW39E2fk6jPASGGvTYEy7s2Dxl4aAPX_1qNj8)

1. [Relatório sobre a obtenção de léxicos específicos para o domínio do DHBB](https://docs.google.com/document/d/1BudYVZczqwEF0fzj9yetr-hC4cDzvOY-rjILLSxrrYI)

1. [Regras e ordens no PALAVRAS](https://docs.google.com/document/d/1WhlOAdNdi4SGh7ouNjd3Cp_29LBIAFCAvm7CrI57S98)

ADICIONAL: ESTUDO SOBRE OS NOMES PRÓPRIOS (que tem como consequência mais embasamento para a questão junta/separa: https://pt.wikipedia.org/wiki/Onom%C3%A1stica )

*************

Classes: 
* [PER] - PESSOA 
* [ORG] - ORGANIZACAO
* [POL] - FORMULACAO_POLITICA
* [EVN] - EVENTO
* [LOC] - LOCAL
    * [GEOP] - GEOPOLITICO
    * [CONST] - CONSTRUIDO
* [DOC] - DOCUMENTO
    * [PRIV] - PRODUCAO_PRIVADA
    * [PRESS] - IMPRENSA
* [TME] - TEMPO
    * [DAT] - DATA
    * [PER] - PERIODO
    * [DUR] - DURACAO

*************
Relações (1a versão): 
* **[ident]** - usado para correferência e entre itens lexicais que querem dizer a mesma coisa 
* **[local_nascimento]** - vincula uma pessoa ao local de seu nascimento
* **[local_falecimento]** - vincula uma pessoa ao local de sua morte
* **[data_nascimento]** - vincula uma pessoa à data de seu nascimento
* **[data_falecimento]** - vincula uma pessoa à data de seu falecimento
* **[data_de]** -  liga uma data a um acontecimento
* **[ocorre_em_lugar]** - liga alguma coisa (evento, organização) a um lugar
* **[ocorre_em_contexto]** - liga um evento/formulação política a outro evento/ formulação política
* **[vinculo_institucional]** - liga uma organização a uma pessoa
* **[vinculo_familiar]** - liga uma pessoa à outra, por parentesco
* **[vinculo_pessoal]** - liga uma pessoa à outra, por amizade ou conhecimento
* **[papel]** - liga uma pessoa (que denota um papel) a outra pessoa (indivíduo ou grupo)
* **[participante]** - liga uma pessoa ou organização a um evento
* **[é_parte]** - relação de hiperonímia - lugar
* **[atributo]** - liga uma característica a qualquer das entidades

**************
Relações (encontradas nos apostos//modificamos o label para versão em inglês): 
* **[&ident]**: correferência 
	 - ...do Partido Social Democrático (*PSD) 
* **[&role]**:  is-a-role
	 - ...no Rio de Janeiro, então *Distrito Federal
	 - ...palácio de Ondina, *sede oficial do governo
	 - ...Ceilândia, *cidade-satélite de Brasília
	 - ...seu irmão, Alberto Coelho, *presidente
* **[&role-inv]**: has-role
	 - ...ao lado do presidente *Washington Luis
* **[&loc]**: local
	 - ...no porto de Alcântara, em *Lisboa
* **[&date]**: is-a-date
	 - ...promulgação da Nova Carta (*18/9/1946)
* **[&date-inv]**: has-date
* **[&part]**: is-a-part
* **[&part-inv]**: has-part
	 - ...em Porto Seguro (*BA)
	 - ...em Cunha (*SP)
* **[&vinculo-inst]**: is-an-inst
	 - ...Vandilson Costa, do *Partido Comunista do Brasil
* **[&vinculo-inst-inv]**: has-inst
* **[&vinculo-fam]**: is-a-vinc-fam
	 - ...Nilo Augusto ..., *filho de Gercino Coelho e de Eunice Coelho.
* **[&vinculo-fam-inv]**: has-vinc-fam
* **[&vinculo-pers]**: is-a-vinc-pers
* **[&attrib]**: is-an-attribute
	 - ...João Abdalla e Amélia Abdalla, *de origem árabe
* **[&attrib-inv]**: has-an-attribute
 	 - ...outro momento histórico, a *visita do presidente João Batista Figueiredo
* **[&context]**: happens at
 	 - ...XXXVIII ministerial meeting, *of General Agreement on Tariff and Trade