# TP2

Este conteúdo refere-se ao Trabalho Prático 2 da disciplina de Gestão de Redes (INFO 7015) do Programa de Pós-Graduação em Informática da UFPR.

A seguir, instruções para reprodução e respostas para os três exercícios propostos.

## Instruções de uso

O repositório está divido em 3 partes distintas, uma para cada exercício proposto. Dentro do diretório "datagrump" de cada exercício encontra-se o arquivo _controller.cc_, que foi o único arquivo modificado durante os testes. 

**Exercício de aquecimento A [10%]**: Varie o tamanho da janela fixa editando _controller.cc_ para ver o que acontece. Faça um gráfico 2D de taxa de transferência versus um atraso no sinal com percentil de 95 à medida que você altera esse valor. Qual é o melhor tamanho de janela única que você pode encontrar para maximizar a potência (taxa de transferência/atraso)? Quão repetíveis são as medições feitas com o mesmo tamanho de janela em várias execuções?

**Exercício de aquecimento B [40%]**: Implemente um esquema AIMD simples, semelhante à fase de prevenção de congestionamento do TCP. Quão bem isso funciona? Quais constantes você escolheu?

**Exercício C [50%]**: Tente diferentes abordagens e trabalhe para maximizar a potência (compare com os resultados dos demais colegas da sala e tente melhorar). Em seu relatório, explique sua abordagem, incluindo as decisões importantes que você teve que tomar e como você as fez. Inclua gráficos ilustrativos com os resultados.

**Exercício E [0%]**: escolha um nome legal para o seu esquema!