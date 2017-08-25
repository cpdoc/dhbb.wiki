1. [Léxicos no Git](https://github.com/cpdoc/dhbb/tree/master/dic) (Git)

1. [Diretrizes para anotação de entidades no DHBB](https://docs.google.com/document/d/1k1_lv5nxKWb-uBc9m13eCrYc5b6p03pC2jvAYVHSiFM/edit)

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
Relações (2a versão --> dhbb-nlp/appos)
Sendo construída aqui: https://github.com/cpdoc/dhbb-nlp/wiki, conforme avança o trabalho de revisão de apostos.

**************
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
* **[vinculo_familiar]** - liga uma pessoa à outra, por amizade ou parentesco
* **[papel]** - liga uma pessoa (que denota um papel) a outra pessoa (indivíduo ou grupo)
* **[participante]** - liga uma pessoa ou organização a um evento
* **[tem_parte]** - relação de hiperonímia - lugar