# Introducción

En este tutorial vamos a aprender a poner en marcha un motor del proyecto [NLLB](https://ai.meta.com/research/no-language-left-behind/es-es/), que también están disponibles en [HuggingFace](https://huggingface.co/docs/transformers/model_doc/nllb). Los modelos de traducción NLLB pueden traducir entre una gran cantidad de lenguas. La lista completa, junto a los códigos que utiliza NLLB se puede encontrar en el anexo de este tutorial.

En los ejemplos ponemos el servidor MTUOC en marcha con el protocolo MTUOC, pero quizás querráis ponerlo en marcha con otro protocolo de los disponibles: MTUOC, Moses, ModernMT, OpenNMT, NMTWizard. Editad el apartado MTUOCserver - type.

# Obtención del servidor MTUOC

Obtén una versión reciente del servidor MTUOC de [https://github.com/mtuoc/MTUOC-server/](https://github.com/mtuoc/MTUOC-server/)

```git clone https://github.com/mtuoc/MTUOC-server.git```

# Puesta en marcha de un motor NLLB

Para poner en marcha un motor bilingüe símplemente tendremos que editar el archivo config-server.yaml e indicar que como MTengine utilizaremos NLLB.

Tendremos que editar algunas partes del config-server.yaml:

```
MTEngine:
  MTengine: NLLB
  #one of Marian, OpenNMT, Moses, GoogleTranslate, DeepL, Lucy, OpusMT, NLLB, Softcatalà, Apertium, Transformers, Aina
  SLcode: en
  TLcode: es
  multilingual: False
  #False or <2tgtlang> or any multilingual code used by the system.
...
NLLB:
  model: facebook/nllb-200-distilled-1.3B
  src_lang: eng_Latn
  tgt_lang: spa_Latn
  beam_size: 5
  num_hypotheses: 5
  src_lang: eng_Latn
  tgt_lang: spa_Latn
```
En el apartado MTEngine:
* En MTengine: NLLB
* En multilingual: False, aunque realmente el modelo NLLB es multilingüe, no le pasamos los códigos de lengua con etiquetas, si no que lo indicamos en la función que consulta al model.

En el apartado NLLB:
* En model: facebook/nllb-200-distilled-1.3B. El servidor, la primera vez que lo ejecutemos, descargará automáticamente el modelo.
* En src_lang: ponemos la lengua de partida (mirar anexo)
* En tgt_lang: ponemos la lengua de llegada (mirar anexo)
* El resto de parámetros son más avanzados y por ahora los puedes dejar como en el ejemplo.

Una vez realizadas las configuraciones podremos poner en marcha el servidor haciendo:

```python3 MTUOC-server.py```

(NOTA: Si ejecutas la versión Python, se supone que tienes instalados los prerequisitos necesarios de Python para ejecutar el servidor. Si no es así, tendrás que instalarlos. Puede ser buena idea crear un entorno virtual de Python.)

# Anexo: lenguas disponibles en NLLB