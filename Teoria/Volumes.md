# Volumes

    Definição: forma de persistir os dados sem depender dos containers.

## Tipos de Volumes:

Anônimos: criados usando a flag -v, não dá pra reaproveitar o volume para outros containers

Nomeados: damos nomes para eles

Bind mounts: não usamos o gerenciamento do Docker, usamos um diretório da nossa própria máquina para isso.

## Volume Anônimo
```bash
docker run -v caminho_diretorio
```

## Volume nomeado
```bash
docker run -v nome_volume:/caminho_diretorio # Criamos um volume nomeado, 
                                             # parece ser a melhor forma de criar volumes
```

## Bind Mount
```bash
docker run caminho_diretorio # Estamos atrelando a persistência à nossa máquina e SO. O que dificulta 
                             # um dos objetivos do Docker, que é rodar em qualquer lugar
```

## Desenvolvimento com Bind Mount

Podemos usar o Bind Mount para atualizar o desenvolvimento em tempo real, sem precisar buildar novamente a imagem.

```bash

docker run diretorio_projeto # Precisa ser o diretório do projeto mesmo

```

## Listando volumes

```bash
docker volume ls # Listamos os volumes presentes
```

## Inspecionando volumes

```bash
docker volume inspect nome_volume ## Fornece muitas informações sobre o volume
```

## Removendo volumes 

```bash
docker volume rm nome_volume # Remove o volume + dados dele
```

## Removendo volumes em massa

```bash
docker volume prune # remove todos os volumes anônimos
                    # se usar -a remove TODOS os volumes
```
## Volumes somente leitura (read-only / :ro)

Não dá pra escrever nesse volume
```bash
docker run -v nome_volume:caminho_diretorio:ro
```

