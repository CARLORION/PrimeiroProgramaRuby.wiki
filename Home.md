## Primeiro programa Ruby
Vamos iniciar o SciTE, o editor Ruby que vem com One Click Ruby Installer para Windows. Para isso, em sua área de trabalho clique em Iniciar/Programas/Ruby-186-25/SciTE. 
A janela do editor se abre. 
Pressione a tecla F8 para abrir uma janela de saída. 
Agora, clique em Options/Open Global Options File e procure por ‘tabsize’. 
Altere e crie tabsize=2 e indent.size=2. 

Eu gosto que a janela do meu SciTE esteja maximizada no início e, para isso, configure position.width=-1 e position.height=-1 Pressione Ctrl+S e Ctrl+W. 

Após isso, pressione Ctrl+Shift+I – isso abrirá a janela de configuração de identação. Aqui, assegure que Tab Size e Indent Size está configurado como 2 e que a opção Use tabs box não está selecionada. 
Clique em OK. Agora nós estamos prontos para escrever nosso primeiro programa Ruby.

## # CRIANDO UM DIRETORIO EXEMPLO
Crie um diretório, como por exemplo, **programasruby** em seu C:/ 
Nós armazenaremos todos os nossos programas neste diretório. 
Nosso primeiro programa irá exibir a string ‘Olá’ na janela de comando e o nome do programa será p001ola.rb
Por convenção, arquivos fonte Ruby tem a extensão .rb. 
No Microsoft Windows, arquivos fonte Ruby algumas vezes terminam com .rbw, como em meuscript.rbw. 
A convenção de codificação Ruby diz que nomes de arquivos/diretórios são escritos em letra minúscula e com extensão .rb. Por exemplo, a classe Foo tem o nome foo.rb

O layout do código é por sua conta; o jeito como você escolher endentar não é relevante (mas usando dois caracteres na identação tornará você mais amigável na comunidade, se você planeja distribuir seu código).

Na janela esquerda do SciTE digite: 
puts ‘Olá’ e então clique em File/Save As… 
Dê o nome p001ola.rb e armazene ele no seu diretório programasruby. 
Pressione F5 para executar o programa. 
Você deveria ver Olá na janela de saída à direita. 
O programa é como o exibido abaixo:

1 # p001ola.rb
2 puts 'Olá'

Nota: Ruby é uma linguagem de script. Não existe nenhum método principal especial por onde a execução do programa inicia. É dado ao interpretador do Ruby um script de instruções para executar, e ele começa da primeira linha e continua até a última linha. puts (a letra s em puts quer dizer string; puts significa coloque uma string) simplesmente escreve na tela seja lá o que vier depois dele, mas ele também vai automaticamente para a próxima linha (exceto quando a string passada já termina com uma nova linha).
a. Parênteses são geralmente opcionais nas chamadas de métodos. Todas as chamadas abaixo são válidas:
foobar
foobar()
foobar(a, b, c)
foobar a, b, c
b. Em Ruby, tudo desde um inteiro até uma string é considerado um objeto (mais sobre isso depois). E cada objeto foi criado com ‘métodos’ (termo Ruby para funções) os quais podem ser usados para várias coisas úteis. Para usar um método, você precisa por um ponto depois do objeto, e então acrescentar o nome do método. Alguns métodos como o puts e o gets estão disponíveis em todos os lugares e não precisam ser associados a um objeto específico. 
Tecnicamente falando, esses métodos são fornecidos pelo módulo Kernel do Ruby (mais sobre isso depois) e eles são incluídos em todos os objetos Ruby (o módulo Kernel é incluído pela classe (mais sobre isso depois) Object, então esses métodos estão disponíveis em todo objeto Ruby). Quando você executa uma aplicação Ruby, um objeto chamado main da classe Object é automaticamente criado. Esse objeto proporciona acesso aos métodos de Kernel.
Observe
Programadores Java e C – não é necessário escrever um método/função main.
Literais string são sequências de caracteres entre aspas simples ou dupla. Eu estou usando aspas simples em volta de Olá. ’ é mais eficiente que " (mais sobre isso depois).
Ruby é uma linguagem interpretada, então você não precisa recompilar para executar um programa escrito em Ruby.
Lançamentos do Ruby mesmo com números de sub-versões – 1.6, 1.8, e outros – são estáveis, versões públicas. Entretanto, em 2007 Matz quebrou a convenção e criou a versão 1.9 como uma pública e estável versão do Ruby.
A convenção de codificação Ruby diz que nomes de arquivos/diretórios são escritos em letra minúscula e com extensão .rb. Por exemplo, a classe Foo tem o nome foo.rb.

## Características
Algumas características do Ruby são:
Formato livre – Você pode começar escrevendo seu programa de qualquer linha ou coluna.
Case sensitive – Letras maiúsculas e minúsculas são distintas. A palavra chave end, por exemplo, é completamente diferente da palavra chave END.
Comentários – Qualquer coisa a partir de um # (fora de aspas), até o final da linha onde ele aparece, é ignorado pelo interpretador. Para facilitar grandes blocos de comentários, o interpretador do Ruby também ignora qualquer coisa entre uma linha começando com =begin e outra linha começando com =end. Isto só funciona se o sinal de = é o primeiro caractere em cada linha.
Delimitadores de instruções – Múltiplas instruções em uma mesma linha deve ser separadas por ponto e vírgula, mas eles não são requeridos no final da linha; quebras de linha são tratadas como ponto e vírgula. Se uma linha termina com uma barra invertida (\), a quebra de linha seguinte é ignorada; isso permite a você ter uma única linha lógica distribuída em diversas linhas.
Palavras chaves – Também conhecidas como palavras reservadas (por volta de 41 delas) em Ruby elas tipicamente não podem ser usadas para outros propósitos. Além dessas palavras chaves, existem 3 símbolos que são tratados especialmente pelo analisador do Ruby quando eles aparecem no início de uma linha: =begin, =end, END Você pode estar acostumado a pensar que um valor falso pode ser representado como um zero, uma string nula, um caractere nulo, ou várias outras coisas. Mas em Ruby, todos esses são verdadeiros, tudo é verdadeiro exceto as palavras reservadas false e nil. Palavras chaves seriam chamadas “palavras reservadas” na maioria das linguagens e nunca seriam permitidas como identificadores. O analisador Ruby é flexível e não reclama se você adicionar a essas palavras chaves os prefixos , @ ou $ e utilizar elas como nomes de variáveis de instância, de classe ou globais. A boa prática é tratar essas palavras chaves como reservadas.
Codificação de programa – Em um baixo nível, um programa Ruby é simplesmente uma sequência de caracteres. As regras léxicas do Ruby são definidas utilizando caracteres do conjunto de caracteres ASCII. Todas as palavras chaves do Ruby são escritas utilizando caracteres ASCII, todos os operadores e outras pontuações são desenhadas com o conjunto de caracteres ASCII.

## Números em Ruby
Vamos brincar com números. Em Ruby, números sem pontos decimais são chamados inteiros (integers), e números com pontos decimais são geralmente chamados de números em ponto flutuante (floating-point numbers) ou, mais simples, floats (você deve inserir pelo menos um dígito depois do ponto decimal). Um literal inteiro é uma sequência simples de dígitos ex.: 0, 123, 123456789. Underscores podem ser inseridos em literais inteiros (embora não no começo ou no final), e essa característica é utilizada algumas vezes como separador de casa de milhar ex. 1_000_000_000. Caracteres do tip ounderscore são ignorados no dígito de string. Aqui está o programa p002numerosruby.rb

 1 # p002numerosruby.rb
 2 =begin
 3  Números Ruby
 4  Operadores comuns:
 5  + adição
 6  - subtração
 7  * multiplicação
 8  / divisão
 9 =end
10 
11 puts 1 + 2
12 puts 2 * 3
13 # Divisão de inteiros
14 # Quando você faz um cálculo aritmético com inteiros,
15 # você receberá uma resposta em inteiros
16 puts 3 / 2
17 puts 10 - 11
18 puts 1.5 / 2.6

## OBSERVACOES RELEVANTES
Inteiros Ruby são objetos da classe Fixnum ou Bignum. As classes Fixnum e Bignum representam inteiros de diferentes tamanhos. Ambas as classes descendem de Integer (e, sendo assim, de Numeric). Os números em ponto flutuantes são objetos da classe Float, correspondendo a arquitetura nativa do tipo de dados double. As classes Complex, BigDecimal e Rational não são embutidas no Ruby mas são distribuídas com ele como parte das bibliotecas padrões. Nós falaremos sobre classes em detalhes mais tarde.

## Operadores e precedência

Vamos dar uma olhada nos operadores do Ruby (cortesia: Dave Thomas – Programming Ruby). Eles estão organizados aqui em ordem de precedência, da mais alta para a mais baixa.
Método 
Operador 
Descrição 
Sim 
[] []= 
Referência a um elemento, conjunto de elementos 
Sim 
** 
Exponenciação 
Sim 
! ~ + – 
Não (negação), complemento, mais e menos unários (os nomes de métodos para os dois últimos são +@ e -@)
Sim 
* / % 
Multiplicação, divisão e módulo 
Sim 
>> << 
Deslocamento para direita e esquerda 
Sim 
& 
“E” (bitwise par inteiros) 
Sim 
^ 
“Ou” exclusivo e “ou” comum (bitwise par inteiros) 
Sim 
<= < > >= 
Operadores de comparação 
Sim 
<= < > >= 
Igualdade e operadores para casamento de padrões (!= e !~ não podem ser definidos como métodos) 

&& 
“E” lógico 


“Ou” lógico 

.. … 
Intervalos inclusivo e exclusivo 

?: 
Operador ternário (If-then-else) 

= %= /= -= += = &= >>= <<= = &&= = *= 
Operadores de atribuição 

defined? 
Checa se um símbolo foi definido 

not 
Negação lógica 

or and 
Composição lógica

if unless while until 
Modificadores de expressão

begin/end 
Expressão de blocos
Os operadores de incremento e decremento (++ e —) não estão disponíveis em Ruby, nem da forma “pré” nem “pós”. Entretanto, note que os operadores += e -= estão disponíveis.
Parênteses funcionam da mesma forma como em expressões aritméticas. Qualquer coisa dentro de parênteses é calculado primeiro (ou, de uma forma mais técnica, é dado uma precedência maior).
Os operadores checados na figura são um tipo de syntactic sugar (“açúcar sintático”, mais sobre isso depois) – onde algo parece com um operador mas na verdade é uma chamada a um método.
O operador módulo (%) do Ruby se comporta da seguinte forma:
1 puts (5 % 3)     # imprime  2
2 puts (-5 % 3)    # imprime  1
3 puts (5 % -3)    # imprime -1
4 puts (-5 % -3)   # imprime -2
A definição do operador módulo do Ruby é diferente do C e do Java. Em Ruby, a operação -7 % 3 retorna 2. Já em Java e C, o resultado é -1. Em Ruby, o sinal do resultado (para o operador %) é sempre o mesmo sinal do segundo operando.
Diferença entre os operadores or e ||
Ambos, or e ||, retornam o primeiro argumento ao menos que este retorne false, neste caso avaliam e retornam o segundo argumento. Isto é demonstrado no exemplo seguinte:
1 puts nil || 2008
2 puts false || 2008
3 puts "ruby" || 2008
A saída é:
1 >ruby test.rb
2 2008
3 2008
4 ruby
5 >Exit code: 0
A única diferença entre or e || é sua precedência. || tem uma precedência mais alta do que or.
Uma prática comum é usar || para atribuir valor a uma variável somente se nenhum valor foi atribuído a ela. Isso pode ser escrito assim:
1 @variavel = @variavel || "valor padrão"
ou, mais idiomático, como:
1 @variavel ||= "valor padrão"
Uma razão para essas versões alternativas de operadores booleanos é o fato de que eles têm precedência mais baixa do que o operador de atribuição. Isto significa que você pode escrever uma expressão booleana como a seguinte que atribui valores à variáveis até que ele encontre um valor false:
1 if a = f(x) and b = f(y) and c = f(z) then d = g(a,b,c) end
Esta expressão simplesmente não funcionaria se escrita com && ao invés de and.

## ## Diversão com strings
Literais string são sequências (ou cadeias) de caracteres entre aspas simples ou dupla. ’’ (duas aspas simples) que não contêm nada dentro delas; nós chamamos de string vazia. Aqui está um programa p003stringsruby.rb que explora strings a um certo nível.
 1 # p003stringsruby.rb  
 2 =begin  
 3   Strings Ruby
 4   Em Ruby, strings são mutáveis  
 5 =end  
 6 
 7 puts "Olá Mundo"
 8 # Pode-se usar " ou ' para strings, mas ' é mais eficiente  
 9 puts 'Olá Mundo'  
10 # Concatenação de strings  
11 puts 'Eu gosto de' + ' Ruby'  
12 # Sequência com escape
13 puts 'It\'s my Ruby'  
14 # Exibe a string 3 vezes  
15 puts 'Olá' * 3  
16 # Definindo uma constante
17 # Mais sobre constantes depois, aqui  
18 # nomes_em_ruby.html  
19 PI = 3.1416
20 puts PI
Se é passado ao puts um objeto que não é uma string, o puts chama o método to_s deste objeto e imprime a string retornada pelo método.
Em Ruby, strings são mutáveis. Elas podem expandir quando necessário, sem utilizar muito tempo ou memória. O Ruby armazena uma string como uma sequência de caracteres.
Vale a pena saber que existe um tipo especial de string que usa acento grave (`) como delimitador de início e fim. Por exemplo:
1 puts `dir`
A string é enviada para o sistema operacional como um comando a ser executado (no exemplo nós estamos enviando o comando dir para o sistema operacional Windows), a saída do comando (dir numa janela de comando exibiria todos os arquivos e subdiretórios de um diretório) é então exibida pelo puts.
No Linux e no Mac, você pode usar, ao invés:
1 puts `ls`
Outro modo de executar um processo separado é utilizando o método system de Kernel. O método executa um comando dado a ele em um sub-processo; ele retorna true se o comando for encontrado e executado propriamente. Ele retorna false se o comando encerrar com um status de saída diferente de zero, e nil se o comando falhar ao executar. Lembre-se, a saída do comando simplesmente irá para o mesmo destino da saída do seu programa.
1 system("tar xzf teste.tgz") # => true

## ## Variáveis e atribuição
Para armazenar um número ou string na memória de seu computador para usar posteriormente em seu programa, você precisa dar um nome para esse número ou string. Programadores frequentemente referem-se a esse processo como atribuição e chamam os nomes de variáveis. Uma variável começa a existir assim que o interpretador vê uma atribuição para essa variável.
1 s = 'Olá Mundo!'
2 x = 10
Uma bareword é qualquer combinação de letras, números e underscores, e não é qualificada por nenhum símbolo (Referência: http://alumnus.caltech.edu/~svhwan/prodScript/avoidBarewords.html). Variáveis locais e barewords parecem similares; elas devem iniciar com underscore (_) ou uma letra minúscula, e elas devem consistir inteiramente de letras, números e underscores. Lembre-se, referências a variáveis locais parecem com invocações de métodos e palavras chaves não podem ser usadas como nomes de variáveis (locais).
Chamadas a métodos também podem ser barewords, como em meu_metodo. gets é uma chamada a um método; assim como system. Seja lá onde o Ruby vê uma bareword, ele interpreta-a como uma entre três coisas: (a) Se existe um sinal de igual do lado direito da bareword, ela é uma variável local sofrendo uma atribuição. (b) Ruby tem uma lista interna de palavras chaves e uma bareword pode ser uma delas. © Se uma bareword não é (a) ou (b), ela é assumida como sendo uma chamada a método. Se não existe nenhum método com esse nome, Ruby lança um NameError.
O programa p004usodestring.rb mostra-nos mais algumas formas de uso de strings.
 1 # p004usodestring.rb
 2 # Definindo uma constante  
 3 PI = 3.1416  
 4 puts PI  
 5 # Definindo uma variável local  
 6 minha_string = 'Eu amo minha cidade'  
 7 puts minha_string  
 8 =begin  
 9   Conversões
10   .to_i, .to_f, .to_s  
11 =end  
12 var1 = 5;  
13 var2 = '2'  
14 puts var1 + var2.to_i  
15 # << juntando a uma string
16 a = 'Olá '  
17 a<<'mundo. 
18 Eu amo esse mundo...'  
19 puts a  
20 =begin 
21   << marca o início de seu literal string e
22   é seguido por um delimitador de sua escolha.
23   O literal string inicia então na próxima linha
24   e termina quando o delimitador é repetido em
25   uma linha onde ele aparece sozinho.
26   Isso é conhecido como "Here document syntax".
27 =end  
28 a = <<FIM_STR  
29 Essa é a string  
30 E uma segunda linha  
31 FIM_STR  
32 puts a
33 
No exemplo:
x = “200.0”.to_f
o ponto significa que a mensagem “to_f” está sendo enviada para a string “200.0”, ou que o método to_f está sendo chamado na string “200.0”. A string “200.0” é chamada de receptor da mensagem. Assim, quando você vê um ponto nesse contexto, você deveria interpretá-lo como uma mensagem (à direita) sendo enviada para um objeto (à esquerda).


## ## Sumário
Eu listei todos os pontos importantes que você precisa lembrar depois de ter completado os seguintes tópicos: Introdução, Instalação, Primeiro programa Ruby, Características, Números em Ruby, Diversão com strings e Variáveis e atribuição.

Quer mais?
Em toda a internet, tem milhares de informações, sobre Ruby, se gostar vamos la aprenda vendo


