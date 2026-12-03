Trabalho 1 - Arquivos de dados com índices parciais

Algoritmos e Estruturas de Dados II. Dataset: eCommerce behavior data from multi category store (Kaggle). Programa em C, com menu no terminal.

Compilar e executar

No VS Code, abra a pasta do projeto, compile com Ctrl+Shift+B e execute ./trabalho1 no terminal (no Windows, .\trabalho1.exe). Também funciona com make.

Pelo terminal:

gcc -Wall -Wextra -O2 main.c -o trabalho1

O main.c inclui os outros arquivos .c (tabela.c, modelos.c, consultas.c, arvoreb.c), então basta compilar ele. Assim o botão "play" do VS Code funciona com o main.c aberto.

Os CSVs ficam na mesma pasta do executável. No menu, a opção 1 de Produtos e a opção 1 de Pessoas importam o CSV e geram os arquivos .dat e .idx. Para usar os CSVs completos, basta informar o nome do arquivo na importação.

Arquivos do projeto
Arquivo	Função
tabela.h, tabela.c -	Motor genérico: registros fixos, índice parcial, busca binária, inserção, remoção, reorganização
modelos.h, modelos.c -	Definição dos dois arquivos (campos, tamanhos, chave) e do espaçamento do índice
consultas.h, consultas.c -	As duas consultas
main.c -	Menus
Makefile, compilar.bat	- Atalhos para compilar
produtos.dat, produtos.idx	- Dados e índice de produtos (gerados)
pessoas.dat, pessoas.idx -	Dados e índice de eventos (gerados)


Arquivos de dados

Os arquivos são binários: cada valor é gravado com fwrite do jeito que fica na memória, não como texto. Números são inteiros de 8 bytes (uint64) ou double. Textos são char[N] de tamanho fixo, completados com espaços no final. Todo registro termina com \n. Nos números de 8 bytes, os bytes mais altos ficam zerados (os zeros à esquerda). Os valores ficam em little-endian (Windows e Linux em PC).

O registro 0 é um cabeçalho, do mesmo tamanho dos demais: [registros da área principal: int64][registros da extensão: int64][início da cadeia (cab_elo): int64][assinatura "AEDBIN01"][zeros]['\n']. A assinatura permite reconhecer arquivos de outra versão. Nesse caso o programa renomeia o arquivo para .antigo e começa um novo.

Registro de produtos.dat, 62 bytes:

Campo	            Tipo            (bytes)	         Observação
product_id	      uint64            (8)	           chave primária, não repetida
brand	            char[28]          (28)	         valores repetidos (28 = maior marca do CSV)
price           	double            (8)           	preço
category_id	      uint64            (8)           	valores repetidos
delete	          byte              (1)	           0 ativo, 1 removido
elo	              int64             (8)	           próximo registro da cadeia de extensão (0 = nenhum)

Registro de pessoas.dat, 67 bytes:

Campo	            Tipo            (bytes)	         Observação
id_consulta     	uint64            (8)            	chave primária, escolhida por quem insere
user_id	          uint64            (8)            	valores repetidos
event_time       	char[23]          (23)	          ex.: 2019-11-01 06:18:48 UTC
event_type       	char[10]          (10)	          view, cart, purchase...
product_id	      uint64            (8)           	valores repetidos, relaciona com produtos.dat
delete	          byte              (1)	
elo	              int64             (8)	

Organização física: a área principal (ordenada pela chave, vinda do CSV) vem primeiro, seguida da área de extensão (registros inseridos depois, na ordem de chegada).

Arquivos de índice

O índice é parcial e tem vários níveis. O arquivo .idx guarda um cabeçalho seguido dos níveis (nível 1, nível 2, ..., topo), com entradas de 16 bytes no formato (chave, posição).

Nível 1: uma entrada a cada K registros da área principal, com a posição do registro no .dat.
Nível 2: uma entrada a cada K entradas do nível 1, com o número da entrada no nível 1.
Nível N: sempre uma entrada a cada K entradas do nível anterior.

Os níveis são acrescentados até o topo caber em um bloco (K entradas ou menos). O espaçamento K é K_INDICE em modelos.c (padrão 100) e fica gravado no cabeçalho do .idx. Se K mudar, o índice é refeito na próxima abertura. Com K = 100, 100 mil registros dão 2 níveis (1.000 e 10 entradas) e 10 milhões dão 3 níveis. A opção 10 do menu mostra as informações do arquivo e as entradas de cada nível.

Consulta pelo índice: o programa lê o topo (1 leitura) e desce nível a nível. Em cada nível lê só o bloco de até K entradas apontado pelo nível de cima (1 leitura) e procura nele na memória, com busca binária. O nível 1 aponta para um bloco de até K registros do .dat, que é lido com 1 leitura e pesquisado na memória. Se a chave não está na área principal, o programa segue a cadeia de extensão. O total é um acesso por nível mais um no arquivo de dados. Com 100 mil registros são 3 acessos, contra cerca de 17 da pesquisa binária direto no arquivo.

O .idx é carregado ao abrir o programa. O programa confere o cabeçalho, o tamanho do arquivo e o número de registros, e refaz o índice se ele estiver ausente ou desatualizado. O índice é gravado em disco sempre que é refeito (na importação e na reorganização).

Índice árvore B+ em memória (arquivo de produtos)

O arquivo de produtos (o menor) tem também um índice em memória com árvore B+ sobre a chave de ordenação (product_id), em arvoreb.h e arvoreb.c. Ordem da árvore (definição de Bayer & McCreight): numa árvore de ordem d, cada nó tem no máximo 2d chaves e, exceto a raiz, no mínimo d. Quando um nó fica com 2d+1 chaves, ele é dividido em dois nós com d chaves e uma chave sobe para o pai. Se a raiz divide, a árvore ganha um nível. Ordens disponíveis:
ordem 1: até 2 registros por nó (com 67 mil produtos, 16 níveis);
ordem 2: até 4 registros por nó (10 níveis), que é a ordem inicial;
ordem 3: até 6 registros por nó (8 níveis).

A árvore é montada uma vez, quando o programa abre: percorre o arquivo e insere (product_id, endereço) de cada registro. Depois fica inteira na memória, e cada pesquisa só desce da raiz até a folha. Ela também é refeita na importação, na reorganização e quando a ordem é trocada.

Por ser B+, os nós internos só têm chaves separadoras; os endereços dos registros (número do registro no .dat; byte = (endereço + 1) x tamanho do registro) ficam nas folhas, que são ligadas em lista. A árvore guarda os registros ativos do arquivo, inclusive os da extensão; os removidos ficam fora dela.

Menu de produtos: a opção 5 (Consultas) pesquisa um product_id pela pesquisa binária, pelo índice parcial em arquivo, pelo índice parcial carregado em memória (os níveis do .idx são lidos uma vez para a RAM e a descida não lê mais o .idx) ou pela árvore B+, mostrando o tempo de cada uma, e tem uma opção que compara os quatro. A opção 10 mostra ordem, níveis, ocupação e o conteúdo dos nós; a 11 troca a ordem da árvore (1, 2 ou 3) e a monta de novo. As consultas do menu principal usam a árvore para achar o produto.

Índice hash em memória (arquivo de pessoas, coluna product_id)

O arquivo de pessoas tem um índice em memória com tabela hash sobre product_id, que não é a chave de ordenação (a chave é id_consulta). Fica em hash.h e hash.c. A tabela é montada ao abrir o programa, lendo o pessoas.dat em lotes de 4096 registros, e refeita na importação, na reorganização e a cada inserção ou remoção. Registros removidos não entram no hash.

Função hash: método da divisão, h(k) = k mod M, com M primo. A tabela começa com cerca de 1/8 do número de registros em baldes (131101 para 1.048.577 eventos).

Valores repetidos: o mesmo product_id aparece em muitos eventos (há 67.356 valores distintos; o mais repetido aparece 12.293 vezes). Cada valor distinto é um nó da tabela, e o nó guarda a lista dos endereços de todos os registros com aquele valor.

Resolução de colisões: encadeamento separado. Cada balde é uma lista ligada de nós; quando dois product_id diferentes caem no mesmo balde, o novo nó entra no início da lista. Na busca, o programa calcula h(k) e percorre só a lista daquele balde. Se o fator de carga (valores distintos / M) passar de 1, a tabela cresce para o primeiro primo maior ou igual a 2M e os nós são redistribuídos (rehash). Com os dados atuais: fator de carga 0,51, 11.430 baldes com colisão, maior cadeia com 5 nós e 1,22 comparações em média por busca.

Menu de pessoas: a opção 5 (Consultas) pesquisa id_consulta pela pesquisa binária ou pelo índice parcial em arquivo, e product_id pela leitura do arquivo inteiro ou pela tabela hash, mostrando o tempo de cada uma; há também uma opção que compara arquivo x hash. A opção 10 mostra a função, o fator de carga, as colisões e a distribuição dos baldes.

Criptografia dos arquivos de dados (XOR)

Os arquivos de dados ficam sempre criptografados. Ao abrir, se algum .dat estiver em claro (por exemplo, um arquivo de versão anterior), o programa o criptografa uma vez e mostra o tempo; a importação de CSV também grava cifrado. Não há opção para descriptografar o arquivo. A chave é a letra 'A' (0x41 = 0100 0001): cada byte do registro é gravado como byte XOR 'A'. Por exemplo, 's' (0111 0011) XOR 'A' (0100 0001) = '2' (0011 0010). Para ler, faz-se o mesmo XOR: '2' XOR 'A' = 's', porque (x XOR k) XOR k = x. Assim a mesma operação cifra e decifra, sem perda nenhuma. O '
' do fim do registro não é cifrado, e o tamanho do registro não muda; por isso posições, elos e índices continuam valendo e não precisam ser refeitos.

O cabeçalho (registro 0) fica sempre em claro e guarda a flag "cifrado". Com o arquivo criptografado, não é preciso descriptografar o arquivo para consultar: cada leitura decifra só o registro lido, na memória, e cada gravação (inserir, remover, reorganizar, importar) cifra antes de gravar. As varreduras que só olham uma coluna (leitura do arquivo inteiro por product_id e montagem da hash) decifram só essa coluna e o byte delete. Criptografar levou cerca de 2 ms para produtos.dat e 40 ms para pessoas.dat. É uma cifra didática e fraca: com uma chave de 1 letra, quem souber um único byte do original descobre a chave (byte cifrado XOR byte original = 'A'). Além disso, a chave fica no código e os arquivos .idx (que têm as chaves) não são cifrados.

Tempo de criação dos índices

Ao abrir, o programa carrega na memória o índice parcial de cada arquivo (todos os níveis do .idx), a árvore B+ de produtos e a tabela hash de pessoas, e mostra quanto tempo cada um levou. Os mesmos tempos aparecem depois de Importar (opção 1) e de Reorganizar (opção 8), que refazem o .idx, a cópia em memória, a árvore e a hash; ao trocar a ordem da árvore (opção 11) é mostrado o tempo de montá-la; e a opção 9 (Informações) mostra os tempos da última vez que foram feitos. Valores medidos: pessoas.idx refeito em ~30 ms, hash de pessoas ~50 ms, produtos.idx ~2 ms, árvore B+ de produtos ~130 ms, cópia do índice em memória menos de 0,1 ms.

Inserção, remoção e reconstrução do índice:
Inserção: o registro novo vai para o fim do arquivo (extensão), sem reescrever nada. Ele é ligado pelo campo elo a uma cadeia ordenada por chave, que parte do registro da área principal de maior chave menor que a dele (ou do cab_elo do cabeçalho, se a chave for menor que todas). Assim a busca encontra o registro seguindo os elos. No menu, valor grande demais para o campo ou inválido gera erro e o programa pede o valor de novo. Chave já ativa é recusada. Chave que existia removida é reativada no mesmo lugar.
Remoção: no arquivo, só troca o campo delete de 0 para 1 (1 byte alterado). O registro continua no arquivo para manter a ordenação e as cadeias. Depois de remover ou inserir um registro, o programa refaz o .idx, a cópia do índice em memória, a árvore B+ e a tabela hash (que guardam só os registros ativos) e mostra o tempo de cada um. Assim o registro removido não é mais achado; nas pesquisas pelo arquivo (binária e índice parcial), que ainda chegam até ele, aparece como "não encontrado (foi removido)".
Reconstrução do índice: o índice cobre só a área principal, que não muda com inserções e remoções. Por isso ele não é refeito a cada operação. A reconstrução acontece na reorganização (opção 9 do menu): o programa percorre a ordem lógica (área principal e cadeias), grava um arquivo novo só com os registros ativos, já ordenados e sem elos, troca o arquivo e refaz o índice.
Importação: linhas fora de ordem, com chave repetida ou com valor inválido não entram. Elas são gravadas em <arquivo>.dat.rejeitados.csv e contadas no resumo.
Consultas

Estão no menu principal, opção 3. As duas ligam os arquivos pelo campo product_id.

Marca: informa uma marca e lista os acessos a produtos dela (user_id, id_consulta, product_id e tipo do evento). Percorre pessoas.dat um registro por vez e, para cada acesso, busca o produto pelo índice de produtos.dat e confere a marca. Cada acesso encontrado é impresso na hora.
id_consulta: informa um id_consulta, acha o evento pelo índice de pessoas, pega o product_id, acha o produto pelo índice de produtos e mostra o preço.
Uso de memória

Nenhuma operação carrega o arquivo de dados na memória. Tudo roda sobre os arquivos em disco, com fseek, fread e fwrite.

Operação -	O que fica na memória
Importar CSV -	1 linha do CSV e 1 registro por vez
Mostrar dados e reorganizar -	1 registro por vez (a reorganização grava o arquivo novo aos poucos)
Pesquisa binária	- 1 registro por leitura
Consulta pelo índice -	1 bloco de até K entradas por nível e 1 bloco de até K registros (K = 100)
Construir o índice - 1 registro por vez (lê só 1 a cada K)
Consultas -	1 registro de pessoas e 1 de produtos por vez


Sobre uso da IA no trabalho:

Foi usado o Claude Sonnet 5.5 médio como ferramenta para gerar código, foi utilizado um prompt geral para criação de menus e funções, conforme testes fui solicitando para alterar funções, mudar funcionalidades para se adaptar com nosso conteudo.

Foi solicitado para ter a importação de arquivo para facilitar o uso do algoritmo, o programa transforma o CSV em arquivo binario par usar na consulta.

A maneira que o índice funciona, criando níveis conforme a quantidade de entradas, foi ideia minha, solicitei que o índice deveria ser a quantidade de linhas dividido pelo valor K (atualmente é 100), esse seria o nível 1, depois se esse valor continuasse maior que K, ele cria o nível 2, que repete o processo, a cada K entradas do nível 1, cria uma entrada no nível 2, se o nível 2 tiver mais de K entradas, é criado o nível 3 e assim por diante.

As funcionalidades no menu foram escolhidas uma por uma, conforme necessidade e para atender os requisitos indicados no AVA, foi solicitado para IA gerar o código para manipular o arquivo de dados e arquivo de índice para gerar a saída desejada.

Pedido para dividir o código entre consultas, modelos, main, e tabela, esses mesmos arquivos foram detalhados mais acima a funcionalidade.
O código ia sendo gerado pelo Claude IA e manualmente ia encaixando no programa.

Solicitado para as pesquisas feitas com índice carregassem um nível por vez na memória para não sobrecarregar e após achar o bloco de tamanho K, pesquisar apenas dentro desse bloco.

Para adição de registros foi pedido para que fosse criado uma área de extensão dentro do próprio arquivo de dados, após a pesquisa dentro dos blocos, era pesquisado dentro da área de extensão, para essa área funcionar, foi criado um campo ELO ainda antes de importar as tabelas, para colocar o valor da próxima posição de memória que deve ser acessado antes de continuar a sequencia. 
Foi também adicionado a coluna EXCLUIDO, caso o registro fosse excluído era adicionado uma marcação nessa coluna, ao ler o registro com esse campo marcado, esse registro era ignorado.

Solicitado a criação de uma função que reescreve a tabela, excluí fisicamente os itens excluídos e reorganiza a ordem dos registros baseado no campo ELO.

Em resumo, a IA gerou grande parte do código, meu trabalho foi entender o que a IA gerou e ir encaixando os códigos para gerar o programa, solicitar para a IA o que preciso e a maneira que tem que ser feito e testar a funcionalidade, não só se está saindo o resultado esperado, mas se o método solicitado está realmente sendo utilizado.

----------------------------------------------------------------------------------------------------
TABELA DE TEMPOS
----------------------------------------------------------------------------------------------------
Como foi medido: programa atual (gcc -O2, Windows), numa cópia dos dados, dirigido pelo menu.
Valores = MEDIANA de várias execuções: buscas com 5 chaves diferentes x 3 vezes (15 medidas);
inserção e remoção com 3 registros de cada; abertura 3 vezes.
1 µs = 0,001 ms.

PESQUISA POR CHAVE (registro único)

  Arquivo   Campo        Método                      Tempo      Acessos por busca
  --------  -----------  --------------------------  ---------  -----------------------------------
  produtos  product_id   Pesquisa binária (arquivo)    41,6 µs  17-18 leituras no .dat
  produtos  product_id   Índice parcial (.idx disco)   11,9 µs  2 leituras no .idx + 2 no .dat
  produtos  product_id   Índice parcial (memória)       8,2 µs  2 níveis na memória + 2 no .dat
  produtos  product_id   Árvore B+ ordem 2 (memória)    2,6 µs  10 nós na memória + 1 no .dat
  pessoas   id_consulta  Pesquisa binária (arquivo)    48,9 µs  20-21 leituras no .dat
  pessoas   id_consulta  Índice parcial (.idx disco)   14,2 µs  3 leituras no .idx + 2 no .dat

  -> Árvore B+ ~16x mais rápida que a binária e ~4,6x mais rápida que o índice em disco.

PESQUISA POR product_id EM PESSOAS (coluna que não é a chave)

  product_id  Registros   Leitura do arquivo inteiro   Tabela hash   Resultado
  ----------  ---------   --------------------------   -----------   ---------------------------
  12716811            5                     16,2 ms        19,5 µs   hash ~830x mais rápida
  1003746             8                     17,1 ms        23,1 µs   hash ~740x mais rápida
  1005100         4.030                     16,5 ms         9,7 ms   hash 1,7x mais rápida
  1002544         5.427                     16,9 ms        13,2 ms   hash 1,3x mais rápida
  1004767        10.631                     16,6 ms        24,5 ms   hash 1,5x mais LENTA
  1004856        12.293                     16,7 ms        28,3 ms   hash 1,7x mais LENTA

  -> A leitura do arquivo inteiro custa sempre o mesmo (~16,5 ms: 1.048.577 registros).
     A hash custa proporcional ao nº de registros encontrados (1 leitura espalhada para cada um);
     acima de ~7.000 registros, ler tudo em sequência fica mais barato.

INSERIR E REMOVER REGISTRO

  Arquivo   Operação   Tempo total   Localizar e gravar   Refazer índices   Detalhe dos índices
                                     no arquivo
  --------  ---------  -----------   ------------------   ---------------   ----------------------
  produtos  Inserir       139,3 ms         0,04 ms           139,2 ms        .idx ~2 ms + árvore
  produtos  Remover       139,5 ms         0,04 ms           139,5 ms        ~137 ms
  pessoas   Inserir       102,9 ms         0,04 ms           102,8 ms        .idx ~31 ms + hash
  pessoas   Remover       107,0 ms         0,07 ms           106,9 ms        ~70 ms

  -> No arquivo, inserir é gravar 1 registro no fim + ajustar 1 elo, e remover é trocar 1 byte
     (delete = 1): menos de 0,1 ms. Quase todo o tempo é refazer o .idx e a árvore/hash em
     memória, para que o registro novo seja achado e o removido deixe de ser.

CRIAÇÃO DOS ÍNDICES (ao abrir o programa / ao refazer)

  Arquivo   Estrutura                         Tempo       Tamanho
  --------  --------------------------------  ----------  ------------------------------------
  produtos  .idx refeito (gravado no disco)      2,2 ms   681 entradas (2 níveis), 11 KiB
  produtos  .idx lido do disco e conferido       0,2 ms
  produtos  .idx copiado para a memória          9 µs     10 KiB
  produtos  Árvore B+ ordem 2                  135,9 ms   67.354 chaves, 10 níveis
  pessoas   .idx refeito (gravado no disco)     30,5 ms   10.593 entradas (3 níveis), 166 KiB
  pessoas   .idx lido do disco e conferido       0,3 ms
  pessoas   .idx copiado para a memória         50 µs     165 KiB
  pessoas   Tabela hash                         68,1 ms   67.356 valores, 131.101 baldes, ~10 MiB

  -> O .idx é barato de refazer porque lê só 1 registro a cada 100. A árvore e a hash custam
     mais porque precisam passar por TODOS os registros.

====================================================================================================
