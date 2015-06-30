Procedendo ricorsivamente si opera sullo schema scheletro e si procede a:
* raffinare le entità
* correggere le inesattezze
* aggiungere gli attributi
* aggiungere i vincoli di integrità (in linguaggio naturale)
* minimizzare lo schema tagliando le ridondanze
(Non vengono presentati ne usati sottoschemi in quanto il progetto è piuttosto semplice).

Viene quindi riportato lo schema raffinato e completo di attributi.

![Schema Raffinato](https://github.com/Mistra/Razzi4Ruote/blob/master/UML/Schema%20Raffinato.png)

Note:
* La partecipazione di hobbista in Gara e Torneo è ridondante dato che i modellini (che partecipano a Gara) conducono in modo univoco ad un hobbista.
* Viene subito risolta la relazione n,n tra Gara e Modellino. Si sceglie di inserire l'entità Partecipazione frapposta che contiene (oltre a id modellini e gare) la posizione e l'eventuale infrazione commessa.