# Comandos de containers

## Docker ps ou docker container ls

```bash
docker ps # docker container ls
docker ps -a # Mostra todos os containers que já foram executados na máquina
```

Exibem os containers em execução na máquina. 

## Executar no modo iterativo

```bash
docker run nome_imagem -it # Faz com que o container permaneça executando
```

## Executar em modo detached

```bash
docker run -d nome_container # Faz com que o container rode em segundo plano, podemos nos comunicar por ele através das portas
```

## Expor portas

```bash
docker run -p -d 3000:80 nome_container # Executa o container e expõe a porta 80 DO CONTAINER na porta 3000 DO PC 
```
## Parando o container

```bash
docker stop id # ou nome do container
               # Para o container e libera seus recursos
```

## Iniciando containers 

```bash
docker start nome_container # Faz o container voltar a funcionar
                            # Não é necessário configurar o container novamente
                            # Todas as alterações são salvas
                            # Ou seja, partimos de um container já criado, não de um novo
```

## Nomeando containers

```bash
docker run nome_container --name nome_especifico_que_queira_dar # Damos um nome ao container
```
## Acessando logs de um container
```bash
docker logs nome_container -f # logs nos exibe os logs, 
                              # o -f persiste a checagem por logs novos
```

## Removendo / deletando containers

```bash
docker rm id # ou nome do container
             # Excluímos definitivamente um container
             # -f força a remoção de um container
```

## Removendo containers de forma automática

```bash
docker run --rm nome_container # Após execução, o container é deletado
```

## Copiando arquivos do container

É possível copiar arquivos de um container para uma pasta do computador, seja qual for seu interesse
```bash
docker cp nome_container:path_arquivo_no_container ./path_cola_do_arquivo_no_pc
```

## Informações de processamento

### Docker top

Mostra alguns dados do container

```bash
docker top nome_container
```

### Docker inspect

Podemos obter alguns dados como id, data de criação, imagem e muito mais, são muitas informações mesmo

```bash
docker inspect nome_container
```
### Docker stats

Com isso possuimos um panorama geral de consumo de recursos por parte dos containers na nossa máquina

```bash
docker stats
```

```bash
```