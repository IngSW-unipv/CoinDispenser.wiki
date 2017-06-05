Le istanze della classe `CoinDispenser` meantegono un array di contatori che rappresentano il
numero di monete immagazzinate per ciascun taglio (1, 2, 5, 10, 20, 50, 100 e 200 centesimi).
Tutte i valori monetari sono rappresentati da numeri interi che indicano centesimi di Euro.

L'interfaccia pubblica della classe comprende:

- il costruttore, che crea un nuovo dispenser contenente un certo numero di monete per ciascun taglio.
Il numero è rappresentato dall'unico parametro del costruttore.  In mancanza del parametro il dispenser viene creato vuoto.

- Il metodo `countCoins` restituisce il valore del contatore relativo al taglio specificato come parametro;

- il metodo `addCoins` aumenta il contatore del taglio specificato del valore corrispondente al suo secondo parametro (che non può essere negativo);

- il metodo `dispenseCoins` accetta come parametro un elenco di monete e diminuisce i contatori di conseguenza. Se
le monete richieste non sono disponibili, il metodo lancia un'eccezione.

- Il metodo `composeChange` calcola una lista di monete utilizzabili per comporre un certo valore secondo le regole indicate di seguito.


## Regole di composizione dei resti
Il metodo `composeChange` accetta tre parametri interi
- il valore complessivo V da comporre (0 ≤ V ≤ 10000);
- il numero massimo M di monete utilizzabili (0 ≤ M ≤ 50);
- la cifra massima E di cui è consentito eccedere (0 ≤ E ≤ 199);

La funzione restituisce una lista <C[1], C[2], ..., C[N]> i di valori di monete, riportati in *ordine decrescente*.

Le regole di composizione sono le seguenti:

1. l'elenco di monete non può prevedere, per ciascun taglio, un numero di esemplari superiori a quelli immagazzinati nel dispenser;
2. il totale delle monete restituite non può essere inferiore al valore richiesto e non lo può superare di una quantità superiore all’eccesso specificato (V ≤ C[1] + C[2] + ... + C[N] ≤ V + E);
3. il numero N di monete restituite non può superare il numero massimo di monete utilizzabili (N ≤ M);
4. qualora ci fossero più modi di soddisfare le regole precedenti, deve essere scelto quello che richiede il minor numero di monete; a parità di numero di monete deve essere scelta la composizione più vicina al valore richiesto V;
5. qualora non ci fosse nessun modo per soddisfare le regole, il risultato del metodo dovrà essere `null`.
