# O que é docker?

É uma plataforma de código aberto que permite que software seja envelopado e executado de forma isolada, independente e estável independente do ambiente usado. 

## Matrix from Hell

Pela natureza do desenvolvimento de softwre, um mesmo software pode estar sendo construído usando diferentes versões e tecnologias, o que dificulta a compatibilidade entre toda a equipe de devs e entre as máquinas. O docker, pelo uso de contêiners, consegue resolver isso. Todos estarão tendo acesso ao mesmo ambiente, pela imagem. 

## Imagem

É o conjunto de instruções para a execução de um software. 

## Containers - Contêiners

Pacote de código que pode executar uma ação, como rodar uma aplicação. Ele é o que está de fato executando o código.

O conteiner meramente executa instruções, instruções essas que estão presentes em uma imagem.

Container nada mais é do que o docker executando as instruções de uma imagem. 

## Diferenças entre docker e virtual machine

Container
- Uso específico
- Menor
- Só usa o que precisa
- Modular
- Não possui SO próprio

Virtual Machine
- Uso generalizado
- Pesado, alguns GB
- Pode executar várias funções ao mesmo tempo
- Possui SO próprio