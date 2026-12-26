## Indice efectivo al cambiar el tamaño de la caja

En una caja pequeña, k crece, por lo que la longitud de onda decrece y la energía cinéctica es mayor (esto se puede justificar porque aumenta el momento ya que el deltax es pequeño por lo que por principio de incertidumbre deltap es mayor)-->neff baja

neff baja porque neff=n_core por cos(Theta) si haces más pequeño el dominio el ángulo crece, el coseno baja y baja neff.


## 26 diciembre 2026 - Leo el primer atículo: Sb2S3 sobre guías de silicio 

El artículo en el que me he basado es el de M. Delaney, I. Zeimpekis, H. Du, X. Yan, M. Banakar, D. J. Thomson, D. W. Hewak y O. L. Muskens, "Nonvolatile programmable silicon photonics using an ultralow-loss Sb₂Se₃ phase change material", *Science Advances* **7**(25), eabg3500 (2021). https://doi.org/10.1126/sciadv.abg3500

Datos que voy a usar
- índices del Sb2Se3: n = 3.285 (amorfo) y n = 4,050 (cristalino), con k < 10^-5 en banda telecom.
- Guía: rib de 500 nm de ancho en SOI de 220 nm, con 120 nm de grabado. Capa de Sb2Se3 de 23 nm.
- Cambio de índice del paper: -0.072 al amorfizar.

Sin embargo cuando usaron  250 um de parche midieron un cambio de fase de 10 pi. Esto nos da 0.031 (a una longitud de onda de 1550nm), entonces supongo que lo de un cambio de índice de 0.072 es solo si amorfizas todo el material, pero no estoy seguro la verdad.

Para hacer la guía con el Sb2Se3 no se puede poner solo encima del rib porque requiere una ventana dificil de conseguir por eso se pone en toda la guía de silicio al completo. Por lo que queda el siguiente dibujo:

![Sección de la guía de Delaney et al. (2021), dibujada a mano](figs/dibujo_guia_delaney.jpeg)