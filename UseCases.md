##Ricerca per nome##

- L'utente inserisce del testo nel campo "cosa"
- Il sistema restituisce tutti i bagni che contengono quel nome nel titolo, testo, servizi, città e indirizzo.

## Ricerca per luogo ##

- L'utente inserisce del teso nel campo "dove"
- Il sistema tenta di geolocalizzare il punto:

  - Se ci riesce ordina tutti i bagni per distanza da quel punto
  - Se non ci riesce da un messaggio di luogo non trovato

## Ricerca per nome e luogo ##

- L'utente inserisce del testo sia nel campo "cosa" che nel campo "dove"
- Il sistema restituisce o bagni del caso *Ricerca per nome* ordinati come in *Ricerca per luogo*

## Restrizione dei risultati ##

- L'utente nella pagina dei risultati della ricerca può filtrare per le caratteristiche desiderate
- Tra le faccette vedrà solo i servizi posseduti dai risultati che matchano
- Gli vengono mostrati i risultati filtrati per la caratteristica voluta

## Contatta bagno ##

- L'utente ha trovato il bagno che vuole e vuole contattarrlo
- Sulla pagina dei dettagli è presente un bottone "contattataci" che manda una mail al gestore ed una a noi. 
- Tracciamo anche i click sul bottone.
NB Farlo con un sistema di messaggi interni sarebbe il top vedi dettagli tecnici per componente da usare