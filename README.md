# jocBonsDolents
Un joc fet amb llenguatge de programació Haskell.

##
Un exercici del laboratori de la assignatura Software per Aplicacions Distribuïdes (SAD), desenvolupada amb el llenguatge Haskell.
##

El joc Bons i Dolents és un joc interactiu criptogràfic. L’aplicació crea un número aleatori de quatre dígits
diferents.

Llavors:
1. Es demana al jugador que entri un número de 4 xifres diferents. Si l’usuari entra un número amb
més de 4 xifres o no són totes diferents se li torna a demanar un número.
2. El programa respon amb el número de dígits que el jugador ha endevinat en la posició correcta
(Bons) i els que ha endevinat però que estan en una posició incorrecta (Dolents).
Per exemple, si el secret és [5,6,0,4], i el jugador juga amb 5408 llavors el programa respon amb:

Entra jugada : 5408
Bons : 2 -- Dolents : 1 -- Queden 9 intents
Seguir Jugant
Jugades previes:
[5,4,0,8]
Entra jugada :

És a dir, després de cada jugada també es mostren totes les jugades anteriors.
4. El programa acaba o bé quan el jugador endevina el número secret, en aquest cas Bons és 4, o bé, ja
no li queden intents. Si el jugador perd, el programa desvela el secret i com al final de cada jugada
també mostra totes les jugades que s’han fet.
