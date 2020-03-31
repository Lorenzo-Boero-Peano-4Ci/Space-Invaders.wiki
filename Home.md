# Space Invaders    NOTA: LA VERSIONE CORRETTA E' TestSpaceInvaders

## Step 1

### Come step 1, inizialmente ho creato la classe TestSpaceInvaders, che andrò ad usare come classe main del progetto. Dopodichè ho creato la classe SpaceInvaders estendendola a JFrame, per poterci permettere di chiudere la pagina una volta provata l'esecuzione del lavoro. Poi ho creato la classe Spazio (alludendo allo sfondo del gioco) che estendeva la classe Canvas, dato che mi serviva una finestra da poter colorare e modificare secondo ciò che mi serviva per creare lo spazio. Poi ho creato una classe Intro che estende la classe Spazio che, proprio come dice il nome, ci serve per creare l'introduzione che ci appare appena avviamo il gioco; tutto ciò con l'utilizzo di un override e del metodo Paint. Ho anche aggiunto la schermata di intro nella classe SpaceInvaders, per far apparire le scritte al momento dell'esecuzione.

## Step 2

### Ora la scritta, però, appare statica nel foglio, mentre noi dobbiamo farla apparire da lato, facendola rimpicciolire mano a mano che entra. Come facciamo a realizzare ciò? Dobbiamo utilizzare un metodo Run che ci servirà per creare un ciclo for, così da incrementare la variabile di comodo i ogni volta che il ciclo viene eseguito. Tutto ciò non basta, dobbiamo anche modificare il metodo Paint con dei "+i" da scrivere vicino ai valori di grandezza delle varie scritte, così da ottenere il risultato sperato.
