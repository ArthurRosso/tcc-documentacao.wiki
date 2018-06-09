**Resumo:** Este caso de uso tem como objetivo o CRUD de uma medicação.  
**Tipo:** Concreto  
**Ator:**   

* _Primário_: Usuário
* _Secundário_: Não se aplica.

## Fluxo Principal de Eventos:  

P1. O usuário solicita consultar medicação.   
P2. O sistema apresenta a tela de medicação. (IV005) (A1) (A2) (A3)  
P3. O caso de uso se encerra.   

## Fluxos Alternativos:  

### A1. Adicionar medicação 

A1.1. Em P2 o usuário insere as informações de uma medicação e solicita salvá-las.    
A1.2. O sistema salva a medicação.  
A1.3. Retorna ao P2.   

### A2. Deletar medicação 

A1.1. Em P2 o usuário resolve deletar uma medicação.  
A2.2. O sistema apaga a medicação selecionada.  
A2.3. Retorna ao P2.  

### A3. Editar medicação  

A3.1. Em P2 o usuário decide editar uma medicação.
A3.2. O sistema apresenta a tela de editar medicação.
A3.3. O usuário insere as novas informações da medicação.
A3.4. O sistema salva essas informações.
A3.5. Retorna ao P2.