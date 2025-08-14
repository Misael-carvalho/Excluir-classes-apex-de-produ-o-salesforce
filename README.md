# Excluir-classes-apex-de-produ-o-salesforce

Passo a passo

Criar uma pasta local pode colocar o nome de 'apexDelete'

adicionar 2 arquivos .xml

No bloco de nota criar um arquivo com o nome de 'destructiveChanges'
e adicionar este código

<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>nome classes</members>
        <name>ApexClass</name>
    </types>
    <version>64.0</version> // sua versão
</Package>

depois salvar na pasta como .xml

No bloco de nota criar um arquivo com o nome de 'package'
e adicionar este código

<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
   <version>64.0</version>
</Package>

depois salvar na pasta como .xml 

depois dentro da pasta 'apexDelete' selecione os dois arquivo e criar um pasta zip com o nome 'packge'

Depois logar no workbench de produção
Ir em migration > deploy > 
    adiciona o arquivo zip
    marcar as opções
        Rollback On Error	
        Single Package
    selecionar uma opção de test
        RunSpecifiedTests (colocar um nome de classe test que exista em prod)

 clicar em next > deploy > acompanhar o status (pode ser acompanhado por dentro do salesforce tambem)