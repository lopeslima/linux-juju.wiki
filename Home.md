# 1 - Comandos básicos para Linux

### Comando para arquivos:

Para navegar pelos arquivos e diretórios Linux, use o comando cd. Ele requer ou um caminho completo ou o nome de um diretório, dependendo do diretório atual em que você estiver.

Existem alguns atalhos que você pode usar para navegar mais rapidamente.:

Use cd .. (com dois pontos seguidos) para subir diretório acima

Use cd ~[username] para acessar o diretório inicial de outro usuário.

Use cd (com um hífen) para mover para os diretórios anteriores

### Comando para criar pastas:
Use o comando mkdir para criar um ou vários diretórios de uma só vez e definir permissões para cada um deles.

Aqui está a sintaxe básica:

mkdir [opção] nome_do_diretório

Por exemplo, você deseja criar um diretório chamado Music:

mkdir Music

Para criar um novo diretório chamado Songs dentro de Music, use este comando:

mkdir Music/Songs

### Comando para deletar pastas:

Para excluir permanentemente um diretório vazio, use o [comando rmdir](https://www.hostinger.com.br/tutoriais/como-deletar-arquivo-linux/). Lembre-se de que o usuário que executa esse comando deve ter privilégios sudo no diretório pai.

Por exemplo, você deseja remover um subdiretório vazio chamado** personal1** e sua pasta principal** mydir**:

rmdir -p mydir/personal1

### Comando para exibir arquivos:

O comando ls é usado para visualizar conteúdos em um diretório. Por padrão, esse comando vai mostrar os conteúdos apenas do diretório atual em que você estiver.

Se você quiser ver o conteúdo de outros diretórios, digite ls e, então, o caminho do diretório. Por exemplo, digite ls /home/username/Documents para ver os conteúdos de Documents.

Existem variações que você pode usar com o comando** Is**:

ls -R vai listar todos os arquivos nos subdiretórios.

ls -a vai mostrar todos os arquivos ocultos.

ls -lh vai listar todos os tamanhos de arquivos em formatos fáceis, como MB, GB ou TB.

### Comando para copiar arquivos:

Use o comando cp para copiar arquivos ou diretórios e seu conteúdo. Abaixo, listamos alguns exemplos.

Para copiar um arquivo do diretório atual para outro, digite cp seguido do nome do arquivo e do diretório de destino. Por exemplo:

cp nomedoarquivo.txt /home/username/Documents

Para copiar arquivos para um diretório, digite os nomes dos arquivos seguidos do diretório de destino:

cp nomedoarquivo1.txt nomedoarquivo2.txt nomedoarquivo3.txt /home/username/Documents

### Comando para mover arquivos:

O uso mais comum do comando mv é mover arquivos, mas ele também pode ser usado para renomear arquivos.

Basta digitar mv seguido do nome do arquivo e do diretório de destino. Por exemplo, você deseja mover o arquivo nomedoarquivo.txt para o diretório /home/username/Documents:

mv nomedoarquivo.txt /home/username/Documents.

Você também pode usar o [comando mv](https://www.hostinger.com.br/tutoriais/como-renomear-arquivo-linux/) para renomear um arquivo:

mv nomedoarquivo_antigo.txt nome_novo.txt
