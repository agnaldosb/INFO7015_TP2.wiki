# TP2

Este conteúdo refere-se ao Trabalho Prático 2 da disciplina de Gestão de Redes (INFO 7015 / 2018-2) do Programa de Pós-Graduação em Informática da UFPR.

A seguir, são apresentadas as instruções para reprodução dos resultados, bem como as respostas para os três exercícios propostos.

## Instruções de uso

O experimento deverá ser instalado conforme as instruções contidas em [CS 244 Congestion-Control Contest](https://web.stanford.edu/class/cs344g/contest.html), sendo que o código exemplo (sourdough) deve ser baixado de [Ex1](https://github.com/agnaldosb/INFO7015_TP2/tree/master/Ex1).

Este repositório está divido em 3 partes distintas - Ex1, Ex2 e Ex3, uma para cada exercício proposto. Dentro do diretório "datagrump" da pasta Ex1 encontram-se todos os arquivos do experimento, especialmente o arquivo _controller.cc_, que foi o único arquivo modificado durante os testes. Nesse caso, o arquivo _controller.cc_ é relativo ao primeiro exercício. Nas pastas Ex2 e Ex3 estão apenas os arquivos _controller.cc_ correspondentes aos respectivos exercícios, sendo necessário apenas substituir aquele já instalado no Ex1 pelo correspondente disponível nessas pastas.

## Respostas dos exercícios

**Exercício de aquecimento A [10%]: Varie o tamanho da janela fixa editando _controller.cc_ para ver o que acontece. Faça um gráfico 2D de taxa de transferência versus um atraso no sinal com percentil de 95 à medida que você altera esse valor. Qual é o melhor tamanho de janela única que você pode encontrar para maximizar a potência (taxa de transferência/atraso)? Quão repetíveis são as medições feitas com o mesmo tamanho de janela em várias execuções?**

O tamanho da janela foi variado de 5 a 100, com incrementos de 5 datagramas. Os resultados são apresentados na Tabela 1. Pode-se observar que o melhor score para a potência (taxa de transferência/atraso) foi obtido para uma janela 10 datagramas, conforme assinalado em negrito na Tabela 1.

Tabela 1: Taxa de transferência e Atraso vs Tamanho da janela
![Tabela 1](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Tabela1.png)

Os valores constantes da tabela foram plotados em um gráfico, que se encontra na Figura 1, relacionando a taxa de transferência com o atraso no sinal com percentil de 95%.

![Figura 1](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura1.png)
Figura 1: Taxa de Transferência vs Atraso de sinal com percentil de 95% para janelas de tamanho variado


A Figura 2 apresenta a potência resultante à medida que o tamanho da janela é variado. Pode-se observar que a melhor potência foi obtida com uma janela de tamanho 10. A partir desse ponto, os valores de potência diminuem gradativamente, resultado do aumento da taxa de transferência, mas especialmente do atraso, que atinge valores bastante elevados, conforme registra a Tabela 1.

![Figura 2](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura2.png)
Figura 2: Potência x Tamanho da janela


Finalmente, para concluir esse exercício, foram feitas 10 repetições com um mesmo tamanho de janela, 10 datagramas, que foi a janela que apresentou o melhor score para a potência. Observa-se que os resultados obtidos foram praticamente idênticos, sendo que sempre inferiores ao obtido durante a execução dos testes variando-se o tamanho da janela e que ofereceu o melhor resultado para a pontência. Os resultados encontram-se na Tabela 2.

Tabela 2: Taxa de transferência e Atraso vs Janela de 10 datagramas
![Tabela 2](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Tabela2.png)

**Exercício de aquecimento B [40%]**: Implemente um esquema AIMD simples, semelhante à fase de prevenção de congestionamento do TCP. Quão bem isso funciona? Quais constantes você escolheu?

Foi implementado um esquema AIMD (_Additive-Increase Multiplicative-Decrease_) simples, usando duas constantes: ALPHA e BETA. Elas representam, respectivamente, o aumento da janela quando o RTT está abaixo de um limite pré-estabelecido e o seu decréscimo, quando o rtt excede a esse limite. Para isso, foi modificado o arquivo _controller.cc_, especificamente o método _ack_received_, a fim de se realizar os testes em torno do rtt. A partir desse momento, o tamanho da janela foi variado conforme as situações envolvidas. Os parâmetros  utilizados no arquivo controler.cc e que foram objeto de ajustes estão elencados na Tabela 3.

Tabela 3: Parâmetros  de configuração iniciais do AIMD 
![Tabela 3](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Tabela3.png)

A avaliação desse esquema se deu inicialmente apenas pela variação do tamanho da janela. Na situação padrão, sem o uso de qualquer esquema para controle de congestionamento, a melhor janela obtida foi de 10 datagramas. Esse valor foi usado inicialmente nos testes do AIMD. Em seguida, foram feitos testes com a janela variando de 1 a 9. Dessa forma, observou-se que a melhor janela para o esquema implementado foi de 5 datagramas, quando a potência atingiu o valor de 30,70. A variação dos valores da potência pode ser observada na Figura 3.

![Figura 3](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura3.png)
Figura 3: Potência x Tamanho da janela

Adicionalmente, como se pode verificar pela Figura 3, também foram feitos testes com janelas variando de 10 em 10 datagramas, até o limite de 70, tendo sido observado que os valores de potência obtidos não superaram o valor para a janela com 5 datagramas.

Em seguida, foram feitos testes variando BETA para 0.75. O objetivo era verificar se reduzindo menos o tamanho da janela quando de uma situação de congestionamento, o AIMD ofereceria um resultado de potência melhor. Assim, conforme ilustra a Figura 4, o melhor tamanho de janela foi de 8 datagramas. Logo, melhor que na situação anterior. A potência teve uma sensível melhora, atingindo o valor de 31,29.

![Figura 4](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura4.png)
Figura 4: Potência vs Tamanho da Janela (BETA = 0.75)

Finalmente, foi variado o valor de ALPHA para 2 e mantido o BETA em 0.75. Os resultados podem ser observados na Figura 5. A melhor janela obtida foi de 10 datagramas, tendo a potência atingido um valor de 29,62.

![Figura 5](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura5.png)
Figura 5: Potência vs Tamanho da Janela (ALPHA = 2 e BETA = 0.75)

**Exercício C [50%]: Tente diferentes abordagens e trabalhe para maximizar a potência (compare com os resultados dos demais colegas da sala e tente melhorar). Em seu relatório, explique sua abordagem, incluindo as decisões importantes que você teve que tomar e como você as fez. Inclua gráficos ilustrativos com os resultados.**

Nessa atividade, a estratégia adotada para obter uma melhor potência do que aquela obtida nos exercícios anteriores foi usar o tempo que o datagrama leva desde a sua origem (sender) até o destino (receiver), chamado de DATAtt. Em seguida, é calculado o RTT (_round trip time_) e, com base no RTT mínimo, é possível estimar o DATAtt mínimo, que corresponde à metade do RTT mínimo. Esses cálculos são realizados sempre que um ACK é recebido. O próximo passo é estimar o valor do DATAtt do próximo datagrama a ser enviado, que será usado na comparação com o DATAtt mínimo estimado. Eles possuem uma relação entre si, que é utilizada para aumentar ou diminuir o tamanho da janela. O tamanho da janela aumenta e diminui de maneira bem mais lenta que os mecanismos usuais, o que vai de encontro com o mecanismo slow start usado no TCP.

Outro teste realizado foi para avaliar limite superior do tamanho da janela, que deve ficar restrito ao intervalo [1,73]. Com isso, evita-se um congestionamento muito grande do canal de dados, bem como sua subutilização por conta de janelas muito pequenas. Os parâmetros utilizados no mecanismo e objeto de ajustes encontram-se na Tabela 4.

Tabela 4: Parâmetros de configuração do mecanismo utilizado 
![Tabela 4](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Tabela4.png)

O tamanho inicial da janela foi afixado em 1, limitado ao intervalo [1,73]. Após diversas repetições, foi constatado que o limite superior, 73, levou a um resultado melhor de potência - 37,69, conforme pode ser observado através da Figura 6.

![Figura 6](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura6.png)
Figura 6: Potência vs Limite Superior do Tamanho da Janela

A relação entre est_DATAtt e est_DATAtt_min também foi avaliada, sendo constatado que uma relação limite de 1,5 entre ambas oferece o melhor resultado para impor uma redução ou aumento no tamanho da janela. Nesse caso, quando essa relação supera 1,5, a janela é reduzida de 0,3. Caso contrário, é aumentada de 0,5. Os resultados dessa avaliação podem ser observados na Figura 7.

![Figura 7](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura7.png)
Figura 7: Potência vs Razão entre est_DATAtt e est_DATAtt_min

Os valores de aumento e redução do tamanho da janela também foram objeto de avaliação, a fim de se obter os melhores valores possíveis. A Figura 8 ilustra a relação da potência com o aumento progressivo no tamanho da janela. Constata-se que o melhor valor de potência (37,69) foi obtido quando a janela é aumentada progressivamente de 0,5.

![Figura 8](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura8.png)
Figura 8: Potência vs Acréscimo do Tamanho da Janela

No caso da redução do tamanho da janela em função da relação entre os valores de est_DATAtt e est_DATAtt_min, o melhor valor obtido foi 0,3, quando a potência atingiu seu valor máximo (37,69). A evolução dos valores de potência obtidos pode ser observada na Figura 9.

![Figura 9](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Figures/Figura9.png)
Figura 9: Potência vs Redução do Tamanho da Janela

Após realizados os testes em torno desse mecanismo, o melhor valor de potência obtido foi de 37,69, conforme já comentado anteriormente. O arquivo de log correspondente a esse resultado pode ser baixado [aqui](https://github.com/agnaldosb/INFO7015_TP2/blob/master/Results/). Adicionalmente, o resultado da análise desse trace pode ser observada [aqui](http://cs344g.keithw.org/report/?DriveByWire-1541073241-eanaitha).

**Exercício D [0%]: escolha um nome legal para o seu esquema!**

DriveByWire