# Introducción

Una operación muy habitual en el entrenamiento de motores de traducción automática es la evaluación de sistemas. Para ello se acostumbran a utilizar conjuntos de oraciones de evaluación, que pueden provenir del propio corpus de entrenamiento (previa separación de estos segmentos antes del entrenamineto del sistema, para evitar que las oraciones de evaluación se hayan utilizado para el entrenamiento) o bien de algunas colecciones como por ejemplo [Flores+](https://github.com/mtuoc/mtuoc.github.io/wiki/Tutorial:-el-corpus-FLORES--para-la-evaluaci%C3%B3n-de-sistemas-de-Traducci%C3%B3n-autom%C3%A1tica). 

Por ejemplo, si queremos evaluar un sistema catalán inglés dispondremos de un corpus de evaluación eval.ca con sus correspondientes oraciones traducidas de referencia eval.en. Traduciremos con nuestro sistema de traducción automática el eval.ca para obtener un eval.ca-TA.en, que serán las hipótesis que utilizaremos en la evaluación.

MTUOC-Translator-lite es una versión simplificada de MTUOC-Translator que nos permite traducir fácilmente conjuntos de evaluación con motores puestos en marcha con MTUOC-server o con algún otro servidor que utilice algunos de los protocolos compatibles: MTUOC, Moses, OpenNMT, NMTWizard o ModernMT.

# Obtención de MTUOC-Translator-lite

