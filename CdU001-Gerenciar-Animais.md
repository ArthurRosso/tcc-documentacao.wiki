**Resumo:** Este caso de uso tem como objetivo a criação de um animal.  
**Tipo:** Concreto  
**Ator:**  Usuário

* _Primário_: Usuário
* _Secundário_: Não se aplica.

## Fluxo Principal de Eventos:  

P1. O usuário solicita consultar os animais.  
P2. O sistema apresenta a !(tela de animais)[https://arthurrosso.github.io/tcc-prototipos/animal.html]. (A1) (A2)  
P3. O usuário solicita ver um animal em específico.  
P4. O sistema apresenta a !(tela de perfil do animal)[https://arthurrosso.github.io/tcc-prototipos/animal%20-%20José.html]. (A3) (A4)  
P5. O caso de uso se encerra.  

## Fluxos Alternativos:  

### A1. Adicionar animal   

A1.1. Em P2 o usuário insere as informações de um animal no formulário e solicita salvá-las.  
A1.2. O sistema salva o animal.  
A1.3. Retorna ao P2.  

### A2. Deletar animal  

A2.1. Em P2 o usuário tem a intenção de deletar um animal.  
A2.2. O sistema apaga o animal selecionado.  
A2.3. Retorna ao P2.   
  
### A3. Editar animal   
  
A3.1. Em P4 o usuário decide editar animal.  
A3.2. O sistema apresenta a !(tela de editar animal)[https://arthurrosso.github.io/tcc-prototipos/animalEditar%20-%20José.html].  
A3.3. O usuário insere as novas informações do animal.  
A3.4. O sistema salva essas informações.  
A3.5. Retorna ao P4.  
  
### A4. Adicionar peso  
  
A4.1. Em P4 o decide adicionar uma nova pesagem do animal.  
A4.2. O sistema apresenta a !(tela de adicionar pesagem)[https://arthurrosso.github.io/tcc-prototipos/peso%20-%20José.html].  
A4.3. O usuário insere as novas informações de peso do animal.  
A4.4. O sistema salva essas informações.  
A4.5. Retorna ao P4.  
  
### A5. Consultar Detalhes  
  
A5.1. Em P4 o usuário decide consultar detalhes do animal.  
A5.2. O sistema apresenta a tela de detalhes do animal.  
A5.3. Retorna ao P4.  
  