*Linkoln* nasce nell'ambito di un progetto promosso e finanziato nel 2015 dal Servizio Informatica del Senato della Repubblica e realizzato dall'Istituto di Teoria e Tecniche dell'Informazione Giuridica del CNR (ITTIG), finalizzato allo sviluppo di uno strumento per l'estrazione automatica di riferimenti normativi nazionali ed europei dai testi legislativi italiani.

Linkoln è un progetto open-source sviluppato in Java, rilasciato con licenza GPL ver. 3 e disponibile sotto forma di libreria *jar*. La libreria può essere facilmente integrata all'interno di *web applications* o in applicazioni *stand-alone*, oppure può essere utilizzata direttamente da linea di comando.

## Getting started

Per provare Linkoln è sufficiente scaricare la libreria Java *ittig-linkoln.jar*. La libreria può essere utilizzata direttamente da linea di comando oppure integrata all'interno di un'applicazione Java, attraverso la *API* fornita.

### Uso da linea di comando
Nella modalità di esecuzione da linea di comando, Linkoln offre la possibilità di analizzare un file in formato testo piatto (*txt*) e restituisce sullo standard output il testo originale marcato con i tag *html* verso i risolutori *normattiva* e *eur-lex* in corrispondenza dei riferimenti normativi nazionali ed europei identificati.

Esempio di utilizzo da linea di comando:

`java -jar ittig-linkoln.jar input_file.txt`

### Utilizzo tramite API
La API di Linkoln fornisce i metodi per:
- impostare un oggetto String come input;
- impostare un oggetto File come input;
- aggiungere metadati del documento citante;
- impostare dei vincoli sui tipi di citazioni da estrarre;
- ottenere il testo orginale marcato con i tag html verso i risolutori *normattiva* ed *eur-lex*;
- ottenere il testo con dei segnaposto di tipo <span> a cui sono associati gli oggetti LegalRef;
- ottenere i singoli oggetti LegalRef relativi ai riferimenti identificati;
- comporre e richiedere gli identificatori dei riferimenti normativi nei formati *urn:nir* e *celex*;
- possibilità di impostare o correggere manualmente i singoli campi di un LegalRif;
- possibilità di supervisionare e confermare i riferimenti normativi trovati nel testo.

Esempio di utilizzo della API:


	String text = "ai sensi dell'art. 27 del D.P.R. n. 600 del 1973";

	Linkoln linkoln = new Linkoln();
	linkoln.setInputText(text);
	linkoln.run();

	System.out.println( linkoln.getHrefText() );

	for(LegalRef ref : refs) {
	    System.out.println("...");
	}


## La classe *Linkoln*
Un oggetto di questa classe rappresenta un'istanza di esecuzione dell'analizzatore di riferimenti normativi su uno specifico input testuale.


## La classe *LegalRef*
La classe astratta *LegalRef* rappresenta generici riferimenti normativi relativi ad una citazione testuale. Le classi *ItLegalRef* ed *EuLegalRef* estendono *LegalRef*.

### *ItLegalRef*
Rappresenta un riferimento normativo nazionale, ovvero un riferimento ad un documento emanato da un'autorità italiana. 

### *EuLegalRef*
Rappresenta un riferimento normativo europeo, ovvero un riferimento ad un documento emanato da un'autorità dell'Unione Europea. 






