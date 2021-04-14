## Descrever a estrutura de pastas para temas locais e temas "composer-based"
### Em quais pastas os temas podem ser encontrados?
Se criarmos um tema manualmente, ele deve estar localizado na pasta app/design.
Se instalarmos um tema através do Composer, ele está localizado no vendor/catalog e pode ser armazenado em qualquer lugar na raiz.

### O que determina onde um tema é instalado?
Como foi mencionado acima, um local onde um novo tema é instalado depende apenas de como o tema é criado - manualmente ou usando o Composer.

Magento usa o autoloader Composer. Quando o aplicativo é iniciado, o Composer executa cada arquivo na seção autoload.files. registration.php e então é registrado como um tema.

Para instalar um tema, você precisa fazer login no painel de administração ou recarregá-lo (se já tiver feito login).

### Qual é a diferença se um tema for instalado em um ou outro dos diretórios possíveis?

## Descrever as diferentes pastas de um tema
Quais pastas podem existir em um tema? Quais pastas são opcionais e quais são obrigatórias? Qual é a finalidade de cada uma das pastas?

## Descrever os diferentes arquivos de um tema
Quais arquivos devem estar presentes em um tema? Quais arquivos são opcionais? Qual é a finalidade de cada um dos diferentes tipos de arquivo?

## Entender o uso das áreas Magento: adminhtml/base/frontend
Quais áreas de design existem? Qual é a diferença entre eles e o que as áreas de design têm em comum? Para que são utilizadas as áreas de design? Como as áreas de design podem ser utilizadas para temas personalizados ou personalizações?