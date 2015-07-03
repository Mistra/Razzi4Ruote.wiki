A partire dall'ultima raffinazione dello schema verrà di seguito riportato il testo dello schema logico comprensivo di vincoli d'integrità e chiavi.

* hobbista (<u>codice fiscale</u>, nome, cognome, telefono)
* modellino (<u>targa</u>, nome, codice hobbista [fk])
* partecipazione (<u>targa modellino [fk], id gara [fk]</u>, posizione, infrazione)
* gara (<u>id</u>, data, id torneo [fk], codice dipendente [fk], id circuito [fk])
* dipendente (<u>codice fiscale</u>, nome, cognome)
* circuito (<u>id</u>, città, indirizzo, numero civico, lunghezza)
* torneo (<u>id</u>, codice vincitore [fk], anno)

Nota: si indica con [fk] il vincolo di integrità referenziale (riferito all' entità vicina, non esprimibile graficamente su questo supporto)