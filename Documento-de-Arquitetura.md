# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![Aula1 1 drawio (1)](https://github.com/ailtongomes4010/controle-chave-2024-1/assets/147217878/07cf6adc-a429-4043-a134-6a36b9810124)

Ator | Descrição
-- | --
Usuário | É o perfil comum de acesso ao sistema: alunos e terceirizados.
Servidor | Docente e Técnicos Administrativos.
Vigilante | Perfil responsável por gerenciar posse das chaves.
# 2.2 Descrições de Casos de Uso

Caso de Uso | Descrição
-- | --
Solicitar autorização | Solicitar autorização ao responsável da chave.
Consultar posse da chave | O usuário pode visualizar o histórico de uso das chaves. 
Cadastrar posse da chave | Cadastrar quem pegou a chave.
Transferir posse da chave | Transferia a posse da chave para outro usuário.
Autorizar posse da chave | Autorizar uma solicitação de pose de chave. 
Retirar posse da chave | Cadastrar a devolução da chave.
Manter chave | Criar, alterar ou deletar chaves.

# 3 Visão Lógica
## 3.1 Classes 
![Diagrama de Classe - versao2 drawio](https://github.com/user-attachments/assets/cdcbbba6-3a42-47a2-b46b-4c59bb1be8c5)

### 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para  executar suas funções dentro do sistema.

### 3.2.1 Cartão CRC
![CRC posse](https://github.com/user-attachments/assets/a6e2a231-719a-4567-af09-c3e3443e41af)

### 3.2.2 Lógica das Responsabilidades
**Classe**: Posse

**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário(matrícula) existe. 
- Criar objeto usuário.
- Verificar se a chave (código) existe.
- Criar objeto chave.
- Verificar se a chave esta disponível.
- Verificar se o usuário tem autorização.
- Add data de entrega da chave.
- Mudar a chave para indisponível. 

**Responsabilidade**: devolver() - Retirar a posse da chave de um usuário.
- Pesquisar chave informada.
- Cadastrar a data de devolução da chave.
- Mudar chave para disponível.

