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