# Introducción

En este tutorial se explica cómo hacer el fine-tuning de un modelo NLLB (_No Language Left Behind_) utilizando OpenNMT.py. Si todavía no tienes instalado OpenNMT lee el [Tutorial: instalación de OpenNMT-py](https://github.com/mtuoc/mtuoc.github.io/wiki/Tutorial:-Instalaci%C3%B3n-de-OpenNMT%E2%80%90py).

En este tutorial se explica cómo hacer el fine-tuning para una lengua existente. Si quieres ampliar los modelos NLLB con una nueva lengua mira el *Tutorial: ampliar los modelos NLLB con una nueva lengua*.

# Modelos y archivos necesarios

Además de disponer OpenNMT instalado necesitas los modelos NLLB convertidos a formato OpenNMT. Estos modelos se pueden descargar desde la web de [OpenNMT](https://forum.opennmt.net/t/nllb-200-with-ctranslate2/5090):

* [NLLB 600M 610](https://pretrained-nmt-models.s3.us-west-004.backblazeb2.com/CTranslate2/nllb/nllb-200_600M_int8_ct2.zip) - CTranslate2 int8
* [NLLB 1.3B 164](https://pretrained-nmt-models.s3.us-west-004.backblazeb2.com/CTranslate2/nllb/nllb-200_1.2B_int8_ct2.zip) - CTranslate2 int8
* [NLLB 3.3B 287](https://pretrained-nmt-models.s3.us-west-004.backblazeb2.com/CTranslate2/nllb/nllb-200_3.3B_int8_ct2.zip) - CTranslate2 int8

Fíjate que el modelo NLLB se distribuye en tres tamaños diferentes. El fine-tuning será muy similar para los tres tamaños, pero se tendrán que ajustar algunos parámetros, como indicaremos más adelante.

También es necesario disponer del modelo de sentencepiece, que se puede descargar en el siguiente enlace:

* [SentencePiece model 515](https://pretrained-nmt-models.s3.us-west-004.backblazeb2.com/CTranslate2/nllb/flores200_sacrebleu_tokenizer_spm.model) - 200 languages

Además,