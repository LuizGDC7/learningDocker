# Comandos de imagens

```bash
FROM # imagem base
WORKDIR # a pasta da aplicação
EXPOSE # porta da aplicação 
COPY # quais arquivos precisam ser copiados
```

Podemos usar docker pull nome_imagem para baixar ela no nosso pc, isso acelera o build de um container que use essa imagem.

Uma mesma porta do PC não pode ouvir mais de uma porta de aplicação, mas uma mesma porta de aplicação pode ouvir várias portas do PC, ou melhor dizendo, podemos ter várias aplicações rodando ao mesmo tempo, ex:

3000:3000
4000:3000
5000:3000 Podemos em todas rodando diferentes versões da aplicação.

```bash
docker rmi nome_imagem  # ou id imagem
                        # remove a imagem
```

## Enviando imagens ao Docker Hub

Primeiro precisamos criar essa imagem no próprio DockerHub, e ela precisa ter nosso nome seguido do nome do projeto de forma perfeita, exemplo:

luizgdc/projeto1

Depois, precisamos estar logados no nosso terminal

Por fim, executamos:

```bash
docker push usuario/nome_projeto
```
# Fluxo de trabalho com imagens:

## Atualizando imagens no DockerHub

Precisamos mudar a tag da imagem, então fazemos:

docker build -t luizgdc/nome_projeto:versao .

Por fim, executamos

```bash
docker push luizgdc/nome_projeto:versao
```

## Baixar imagens:

```bash
docker pull usuario/projeto:versao
```

```bash

```