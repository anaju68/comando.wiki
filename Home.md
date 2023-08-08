# 1 - Comandos básicos para Linux

 
`Comando para arquivos`: Para navegar pelos arquivos e diretórios Linux, use o comando **cd**. Ele requer ou um caminho completo ou o nome de um diretório, dependendo do diretório atual em que você estiver.

Existem alguns atalhos que você pode usar para navegar mais rapidamente.:

Use **cd** .. (com dois pontos seguidos) para subir diretório acima

Use **cd** ~**[username]** para acessar o diretório inicial de outro usuário.

Use **cd** (com um hífen) para mover para os diretórios anteriores

`Comando pera criar pastas`: Use o comando **mkdir** para criar um ou vários diretórios de uma só vez e definir permissões para cada um deles.


Aqui está a sintaxe básica:

**mkdir [opção] nome_do_diretório**

Por exemplo, você deseja criar um diretório chamado Music:

**mkdir Music**

Para criar um novo diretório chamado **Songs** dentro de **Music**, use este comando:

**mkdir Music/Songs**

`**Comando para deletar pastas**`:

Para excluir permanentemente um diretório vazio, use o [comando rmdir](https://www.hostinger.com.br/tutoriais/como-deletar-arquivo-linux/). Lembre-se de que o usuário que executa esse comando deve ter privilégios **sudo** no diretório pai.

Por exemplo, você deseja remover um subdiretório vazio chamado** personal1** e sua pasta principal** mydir**:

**rmdir -p mydir/personal1**


