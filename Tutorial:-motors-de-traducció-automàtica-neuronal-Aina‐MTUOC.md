# Introducció

El [projecte Aina](https://projecteaina.cat/), liderat pel [Barcelona Super Computing Center](https://www.bsc.es/) entre moltes altres tecnologies del llenguatge relacionades amb el català, entrena i allibera motors de traducció automàtica neuronal per al català des de i cap a diverses llengües. Aquests motors també estan disponibles a [HuggingFace](https://huggingface.co/collections/projecte-aina/mt-models-655e154668c6dd132159081c).

Per augmentar la usabilitat d'aquests motors, el BSC i la UOC col·laboren per incorporar aquests motors en el servidor MTUOC. Això possibilita la integració dels motors Aina en entorns productius de traducció, ja que el servidor MTUOC pot treballar amb diversos protocols i fa que es puguin fer servir en diferents eines de traducció assistida.

A més, la col·laboració BSC-UOC ha permès desenvolupar uns algorismes que permeten als motors Aina recuperar les etiquetes XML presents als texts originals de manera molt precisa. Això permet traduir formats complexos amb moltes etiquetes, com per exemple arxius docx o odt, entre d'altres.

