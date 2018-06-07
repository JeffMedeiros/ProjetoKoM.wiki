## Bugs que estão sendo encontrados no jogo:

* Dependendo da velocidade que o usuário clicar nas peças ele pode selecionar até 3 delas, sendo que se o programa verificar que houve alguma combinação correta as 3 peças somem quebrando assim a funcionalidade do jogo. O código já foi revisado e este bug só pode estar acontecendo devido alguma falha do próprio Scratch, então foi implantada uma forma de ao menos minimizá-lo com uma abordagem que usa do recurso de tempo de espera do Scratch e que a menos que o usuário corra clicando de forma muito rápida o bug provavelmente não vai aparecer.

* Às vezes também ocorre de quando acontece o bug mencionado acima, uma das peças não some mas vai pra outro local fora do espaço de ajuste da interface do Scratch (o que caracteriza ainda mais que deve ser algo do próprio ambiente). 

* Em uma das vezes que o projeto foi importado para o github, todas as imagens de pano de fundo e imagens do jogo sumiram. E também ocorreu de todos os arquivos de som não funcionarem mais, mesmo estando presentes em cada ator e nos seus devidos scripts. Já vimos que se apagar o arquivo de som e colocar novamente, funciona, no entanto, para evitar uma nova ocorrência do tipo, só colocaremos quando já tiverem sido implementadas todas as funcionalidades que esperamos.

* Quando a pontuação do jogo principal foi implantada, não pôde haver uma forma de retirar pontos após cada erro de memória devido a algum problema que sempre incrementava a quantidade a ser retirada de pontos, inviabilizando a funcionalidade. Acreditamos ser algo relacionado ao uso de clones no Scratch.
