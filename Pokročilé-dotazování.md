V rámci vývoje Krameria byly sjednoceny vyhledávací operátory tak, aby Kramerius a Knihovny.cz používaly shodnou syntaxi
 
* Karel Hynek Mácha 
* při vyhledávání víceslovného výrazu je v pořadí upřednostněna přesná shoda výrazu se jmény autorů (ve tvaru jméno příjmení) a hlavními názvy publikací
* "Máchův Máj" 
* vyhledá výrazy obsahující frázi v uvozovkách, tj. Máchův Máj
* Mácha AND Máj 
* vyhledá výrazy obsahující zároveň jak Mácha, tak Máj
* Mácha OR Máj
* vyhledá výrazy obsahující aspoň jedno ze slov Mácha nebo Máj
* Mácha NOT Máj 
* Mácha -Máj 
* vyhledá záznamy, které obsahují Mácha a neobsahují Máj
* macha AND (maj OR (zivot AND dilo)) 
* v dotazech lze používat závorky (i vnořené) 
* v dotazech se nerozlišují malá/velká písmena, interpunkce a diakritika
* +Mácha Máj 
vyhledá záznamy, které musí obsahovat Mácha a můžou obsahovat Máj
* M*cha (nelze použít místo prvních písmen) 
* M?cha 
vyhledá výrazy začínající na M a končící na cha s jedním libovolným znakem na místě ? (nelze použít místo prvního písmene)
* Mácha~ / Mácha~0.8 
vyhledá výrazy podobné jako Mácha (Mucha, Vácha); míra podobnosti se nastavuje hodnotou od 0 do 1 (není-li zadána, nastaví se na 0.5)
* "Mácha Máj"~3 
proximitní vyhledávání; vyhledá výrazy, kde mezi Mácha a Máj (v libovolném pořadí) leží maximálně tři jiná slova
* Mácha Máj^8 básně^6  
preferenční vyhledávání, kde váhu slova určuje hodnota za ^ (nejnižší váhu má výraz bez ^)
* {Ma TO Mc} / [2001 TO 2003] 
rozsahové vyhledávání (výrazy začínající na Ma, Mb a Mc / čísla od 2001 do 2003)
