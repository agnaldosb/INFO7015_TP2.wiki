# TP2

Este conteúdo refere-se ao Trabalho Prático 2 da disciplina de Gestão de Redes (INFO 7015) do Programa de Pós-Graduação em Informática da UFPR.

A seguir, instruções para reprodução e respostas para os três exercícios propostos.

## Instruções de uso

O repositório está divido em 3 partes distintas, uma para cada exercício proposto. Dentro do diretório "datagrump" de cada exercício encontra-se o arquivo _controller.cc_, que foi o único arquivo modificado durante os testes. 

**Exercício de aquecimento A [10%]**: Varie o tamanho da janela fixa editando _controller.cc_ para ver o que acontece. Faça um gráfico 2D de taxa de transferência versus um atraso no sinal com percentil de 95 à medida que você altera esse valor. Qual é o melhor tamanho de janela única que você pode encontrar para maximizar a potência (taxa de transferência/atraso)? Quão repetíveis são as medições feitas com o mesmo tamanho de janela em várias execuções?

O tamanho da janela foi variado de 5 a 100, com incrementos de 5 datagramas. Os resultados são apresentados na Tabela 1. Pode-se observar que o melhor score para a potência (taxa de transferência/atraso) foi obtido para uma janela 10 datagramas, conforme assinalado em negrito na Tabela 1.

INSERIR TABELA 1 AQUI!

Os valores constantes da tabela foram plotados em no Figura 1 da taxa de transferência versus um atraso no sinal com percentil de 95%.

INSERIR FIGURA 1 AQUI!

INSERIR FIGURA 2 AQUI!

Foram feitas 10 execuções com um mesmo tamanho de janela, quando foi utilizado o valor 10 datagramas, que foi a janela que apresentou o melhor score para a potência. Observa-se que os resultados obtidos foram praticamente idênticos, sendo que sempre inferiores ao obtido durante a execução dos testes variando-se o tamanho da janela. Os resultados encontram-se na Tabela 2.

INSERIR TABELA 2 AQUI!

**Exercício de aquecimento B [40%]**: Implemente um esquema AIMD simples, semelhante à fase de prevenção de congestionamento do TCP. Quão bem isso funciona? Quais constantes você escolheu?

Foi implementado um esquema AIMD (_Additive-Increase Multiplicative-Decrease_) simples, usando duas constantes: ALPHA e BETA. Elas representam, respectivamente, o aumento da janela quando o RTT está abaixo de um limite pré-estabelecido e o seu decréscimo, quando excede a esse limite. Para isso, foi modificado o arquivo _controller.cc_, especificamente o método _ack_received_, a fim de se realizar os testes em torno do RTT. A partir desse momento, o tamanho da janela foi variado conforme as situações envolvidas. Os seguintes parâmetros são utilizados no arquivo controler.cc são elencados na Tabela 3.

INSERIR TABELA 3 AQUI!

A avaliação desse esquema se deu inicialmente apenas pela variação do tamanho da janela. Na situação padrão, sem o uso de qualquer esquema para controle de congestionamento, a melhor janela obtida foi de 10 datagramas. Esse valor foi usado inicialmente nos testes do AIMD. Em seguida, foram feitos testes com a janela variando de 1 a 9. Dessa forma, observou-se que a melhor janela para o esquema implementado foi de 5 datagramas, quando a potência atingiu o valor de 30,70. A variação dos valores da potência pode ser observada na Figura 3.

INSERIR FIGURA 3 AQUI!

Adicionalmente, como se pode verificar pela Figura 2, foram feitos testes com janelas variando de 10 em 10 até o limite de 70, tendo sido observado que os valores de potência obtidos não superaram o valor para a janela com 5 datagramas.

Em seguida, foram feitos testes variando BETA para 0.75. O objetivo era verificar se reduzindo menos o tamanho da janela quando de uma situação de congestionamento, o AIMD ofereceria um resultado de potência melhor. Assim, conforme ilustra a Figura 3, o melhor tamanho de janela foi de 8 datagramas. Logo, melhor que na situação anterior. A potência teve uma sensível melhor, atingindo o valor de 31,29.

INSERIR FIGURA 4 AQUI!

Finalmente, foi variado o valor de ALPHA para 2, mantendo o BETA em 0.75. Os resultados podem ser observados na Figura 5. A melhor janela obtida foi de 10 datagramas, tendo a potência atingido um valor de 29,62.

INSERIR FIGURA 5 AQUI!

**Exercício C [50%]**: Tente diferentes abordagens e trabalhe para maximizar a potência (compare com os resultados dos demais colegas da sala e tente melhorar). Em seu relatório, explique sua abordagem, incluindo as decisões importantes que você teve que tomar e como você as fez. Inclua gráficos ilustrativos com os resultados.


**Exercício D [0%]**: escolha um nome legal para o seu esquema!