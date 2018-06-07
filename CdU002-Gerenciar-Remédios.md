**Resumo:** Este caso de uso tem como objetivo a criação de um remédio.  
**Tipo:** Concreto  
**Ator:**  Usuário

* _Primário_: Usuário
* _Secundário_: Não se aplica.

## Fluxo Principal de Eventos:  

P1. O usuário solicita consultar os remédios.  
P2. O sistema apresenta a tela de remédios. (A1)(A2)  
P3. O usuário solicita ver um remédio em específico.  
P4. O sistema apresenta a tela de perfil do remédio.  
P5. O caso de uso se encerra.  

## Fluxos Alternativos:  

### A1. Adicionar remédio 

A1.1. Em P2 o usuário insere as informações de um remédio no formulário e solicita salvá-las.  
A1.2. O sistema salva o remédio.  
A1.3. Retorna ao P2.   

### A2. Deletar remédio 

A2.1. Em P2 o usuário resolve deletar um remédio.  
A2.2. O sistema apaga o remédio selecionado.  
A2.3. Retorna ao P2.  

### A3. Editar remédio  

A3.1. Em P4 o usuário clica no FAB e clica no icone de editar remédio.  
A3.2. O sistema apresenta a tela de editar remédio.  
A3.3. O usuário insere as novas informações do remédio.  
A3.4. O sistema salva essas informações.  
A3.5. Retorna ao P4.  