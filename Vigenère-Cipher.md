El cifrado Vigenère se basa en diferentes series de caracteres o letras del cifrado César. Los caracteres se combinan mediante un producto cartesiano formando una tabla llamada en este caso _Tabula recta_.

![Tabula Recta](https://github.com/ANamelessWolf/crypto_labs/blob/__img__/vigenere_cipher/tabula_recta.png?raw=true)

## Historia

El cifrado de Vigenère fue encontrado por primera vez en el libro de 1553 _La cifra del Sig._ escrito por _Giovan Battista Belasso_. Sin embargo, fue incorrectamente atribuido y más tarde a _Blaise de Vigenère_ de ahí el nombre del algoritmo.

El cifrado es fácil de implementar y por muchos años se mantuvo intocable fue llamado _Le Chiffre Undechiffrable_(El código indescifrable). La seguridad del código se basa en que implementa los 26 vectores posibles del código César, siempre que se use el alfabeto con 26 letras en mayúsculas. Si se usa fuerza bruta el código es difícil de hackear, según la llave usada para encriptar el mensaje.

Las posibles combinaciones para descifrar el mensaje se calculan con la formula `26^k` donde `k` es el tamaño de la llave. Para una llave de tamaño 7 el número de combinaciones haciende a `26^7`, aproximadamente más de 8 mil millones de combinaciones.

Fue hasta 1854 que el británico criptógrafo _Charles Babbage_ logro descifrar el código. _Babbage_ con su equipo de criptografía crearon una técnica de análisis de frecuencia publicada 100 años después en 1970s. 

## Funcionamiento