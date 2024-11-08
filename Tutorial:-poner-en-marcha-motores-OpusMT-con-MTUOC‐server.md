# Introducción

En este tutorial vamos a aprender a poner en marcha los motores de [OpusMT](https://github.com/Helsinki-NLP/Opus-MT), que también están disponibles en [HuggingFace](https://huggingface.co/Helsinki-NLP). Los modelos de OpusMT se descargarán automáticamente cuando pongamos en marcha el servidor MTUOC la primera vez después de configurarlo. Hay que tener en cuenta que los motores OpusMT pueden ser bilingües o multilingües. En este segundo caso, cuando pongamos en marcha el servidor MTUOC seleccionaremos el par de lenguas con el que queremos trabajar y el motor MTUOC resultante pasará a ser bilingüe.

# Obtención del servidor MTUOC

Obtén una versión reciente del servidor MTUOC de [https://github.com/mtuoc/MTUOC-server/](https://github.com/mtuoc/MTUOC-server/)

```git clone https://github.com/mtuoc/MTUOC-server.git```

# Puesta en marcha de un motor bilingüe

Para poner en marcha un motor bilingüe símplemente tendremos que editar el archivo config-server.yaml. Escoge un modelo OpusMT bilingüe de entre los disponibles en HuggingFace. En el ejemplo utilizaremos 

```
MTEngine:
  MTengine: OpusMT
  #one of Marian, OpenNMT, Moses, GoogleTranslate, DeepL, Lucy, OpusMT, NLLB, Softcatalà, Apertium, Transformers, Aina
  SLcode: en
  TLcode: es
  multilingual: False
  #False or <2tgtlang> or any multilingual code used by the system.
```