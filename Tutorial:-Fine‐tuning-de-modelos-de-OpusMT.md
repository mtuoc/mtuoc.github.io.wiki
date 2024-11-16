# Introducción

En el [Tutorial: poner en marcha motores OpusMT con MTUOC‐server](https://github.com/mtuoc/mtuoc.github.io/wiki/Tutorial:-poner-en-marcha-motores-OpusMT-con-MTUOC%E2%80%90server) tuvimos un primer contacto con los modelos de OpusMT y aprendimos a ponerlos en marcha con el MTUOC-server.

En este tutorial vamos a aprender a adaptar estos motores a nuestras necesidades mediante el proceso que se denomina _fine-tuning_. Este proceso consiste en tomar un modelo ya creado y continuar el entrenamiento con otro corpus del mismo par de lenguas. Este segundo corpus será el corpus especializado y nuestro objetivo es que las traducciones que ofrezca el modelo una vez adapatado se asemejen a las traducciones que hay en el corpus.

Al igual con lo que ocurre en el entrenamiento de modelos de traducción automática neuronal, el _fine-tuning_ de modelos también requiere de unidades GPU, ya que si no se dispone de ellas el proceso puede llegar a ser extremadamente largo.


