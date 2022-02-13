# Sustentación del challenge 2 y 1



## Nota en la explicacion hay imágenes donde se explica mas a profundidad que hace cada cosa y luego escribí una especie de resumen de lo que se hizo ahí pero en las imágenes se explica mas a profundidad 

Código de alto nivel 


![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/alto_nivel.png)
   
## explicacion 
en el código de bajo nivel como se necesitan mas líneas de código para inicializar valores y comparar valores tuve que inicializar 2 variables mas que no estaban en el de alto nivel que con f y c

### alto nivel
### int Dpi = 16384; //valor inicial espacio llenado
 
### equivalente a bajo nivel 
![primera parte del código del bajo nivel ](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/1.png)

y en código 

![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/1_bajonivel.png)

para ya entrar al ciclo  en el alto nivel solo coloque un for , tambien se puede un while  en el codigo de bajo nivel tuvimos que hacerlo con saltos como se mostrara  mas adelante 

ahora si presionaba la tecla F en el código de alto nivel solo se hacia así 

` int P = Dpi; //pixel actual `

 `if (Ram[24576]== 70)`

       `{`

        `//llenado del  la pantalla  `

       `}`
pero  en bajo nivel se hacia así 

![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/2.png)

![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/2_bajonivel.png)


ahí lo que hice fue que cuando se repita el ciclo la variable que tiene la posición actual pase a la inicial y luego comprobamos si presiona la tecla f seguimos  con el código, si no  salta a donde esta la posición en c y esto se hace como se ve en la imagen restando el valor de f y lo que presiono en el teclado y si esto da 0 sigue y esto también se hizo con c 



ahora llenamos  los pixeles en la pantalla , en alto nivel solo colocamos en cada espacio la ram un -1 y aumentamos la posición inicial  hasta que se salga del while
 
`  while (P< 24575)`

`{`

`Ram[P] = -1;`

 `P ++;`

 `}`

### bajo nivel 

![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/3.png)
 
![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/3_bajonivel.png)

ahí seria lo mismo pero  comprobamos si se cumple la condición y si se cumple se salta a donde se comprueba las teclas 
ahora comprobamos c , se hace lo mismo  y luce así en alto nivel 

`else`

`{`

`if (Ram[24576] == 67)`

 `{`

`ciclo vaciado `

 `}`

`}`

en bajo nivel 


![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/4.png)
 
![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/5_bajonivel.png)

si no se a presionado c en bajo nivel salta a donde se comprueba que tecla esta en el teclado para volver a comenzar y ver si se presiona las teclas  y asi funcionando como while  


y ya vaciamos la pantalla  como la llenamos pero cambiando -1 por 1 

alto nivel 

` while (P < 24575)`

                        `{`

                            `Ram[P] = 0;`

                            `P++;`

                        `}`


![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/5.png)
 
![](https://github.com/jfUPB/sc202210u1e1-juanestebanct/blob/master/tools/bin/images/5_bajonivel.png)

y bueno ahí ya  salta al donde se ingresaron las teclas para comprobar infinitamente y listo esto seria mi sustentación del primer y segundo punto muchas gracias y feliz día 



