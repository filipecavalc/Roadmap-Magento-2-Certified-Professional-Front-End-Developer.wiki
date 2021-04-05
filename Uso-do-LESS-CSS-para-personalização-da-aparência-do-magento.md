## Explicar os principais conceitos (core concepts) de LESS
Descreva recursos como importação de arquivo via diretiva @import, seções de código reutilizáveis via mixins junto com parâmetros e o uso de variáveis. Demonstre sua compreensão da variável especial @arguments.

Demonstre como usar a formatação do código de aninhamento (nesting code formatting) e a compreensão das consultas de mídia (media queries) junto com o aninhamento (nesting). Descreva como o &(E comercial) (& (Ampersand)) funciona e sua função. Descreva como os cálculos também são possíveis.

## Explicar a implementação do LESS do magento (@magento_directive)
Demonstrar o processo de arquivos magento-less via pré-processamento php em arquivos reais LESS com diretivas @import extraídas. Onde os arquivos intermediários podem ser encontrados?

O que você deve lembrar ao alterar um arquivo less? Quais arquivos serão reprocessados nas alterações de arquivo? Os arquivos originais são copiados ou linkados simbolicamente (symlinked) em ambientes de desenvolvedor?

## Descrever a finalidade de _module.less, _extend.less, _extends.less
Demonstrar que o LESS não tem recursos de fallback e, portanto, o magento criou as diretivas @magento_import para permitir que os desenvolvedores do FE injetem ou substituam partes das estruturas existentes do LESS de módulos e temas.

## Mostrar configuração e uso de mesclagem (merge) e minimização de CSS
Demonstre o caso de uso principal para merging e minification. Determine como essas opções podem ser encontradas no back-end. Compreenda as implicações que o merging tem em relação à travessia de pastas (folder traversal).

## Uso da biblioteca Magento UI
Demonstre sua compreensão da biblioteca de IU do magento, uma biblioteca baseada em LESS de mixins e variáveis para muitos elementos de design padrão diferentes em sites. Como você pode aproveitar as vantagens da biblioteca de UI? O que você precisa fazer para habilitá-lo em seu tema?

Qual arquivo é usado primariamente para configuração básica de variáveis? Onde os arquivos da biblioteca da UI podem ser encontrados? Como pode ser estendido? Como você pode alterar partes específicas da biblioteca de UI?