<div align="center">

# MedicAê

Roteiro para a especificação dos requesitos do sistema MedicAê.

<br>
<br>
<br>
<br>

## Autores


[@Luiz-Felipe-Trindade(desenvolvedor)](https://github.com/Luiz-Felipe-Trindade)

[@Vitor-Squina(Desenvolvedor)](https://github.com/VitorSquina)

[@Hatsune Miku(JuliaC261)(desenvolvedora)](https://github.com/JuliaC261)

[@AmandaCMLFerrazz(desenvolvedora)](https://github.com/AmandaCMLFerraz)

[@Youzan-LoL(Vinicius Trevizan)(desenvolvedor)](https://github.com/Youzan-LoL?tab=overview&from=2023-09-01&to=2023-09-30)


</div>

# 1. INTRODUÇÃO
## 1.1 Resumo do Projeto

O MedicAê é um aplicativo projetado para ajudar os usuários a gerenciar seus tratamentos médicos. Os principais recursos incluem:

- Download do aplicativo
- Criação de conta
- Login
- Aceitação dos termos de uso
- Cadastro de medicamentos, horários e notificações
- Gerenciamento de tratamentos para dependentes
- Configuração de notificações personalizadas
- Acompanhamento da ingestão de medicamentos
- Opções de resposta "SIM" ou "NÃO"
- Desativação de alarmes

O usuário faz o download do aplicativo no seu dispositivo. O usuário cria uma conta no aplicativo. O usuário retorna a tela de login e efetua o login. O usuário concorda com nosso termos de uso. Se o usuário for utilizar o aplicativo para controle do seu próprio tratamento, ele realizará o cadastro dos medicamentos, horários e notificações. Caso o usuário seja responsável pelo gerenciamento do tratamento de outra pessoa, o mesmo realizará o cadastramento do perfil do dependente, e somente após, o usuário irá cadastrar o tratamento do mesmo, no tratamento o usuário cadastrará o tipo do medicamento, o tempo de espera entre cada dose, a quantia da dose, a duração do tratamento e o horário de uso da primeira dose. Logo após, o usuário irá cadastrar as configurações das notificações para cada medicamento, sendo estas, toques personalizados ou predefinidos, cores correspondentes a cada medicamento, formatos de notificações(área de notificações/pop-up) e o tempo para a resposta do usuário. Após finalizar todo o cadastramento o usuário fecha o aplicativo e aguarda o toque dos alarmes para a ingestão dos medicamentos. Quando o alarme tocar, o usuário terá duas opções de resposta, "SIM" ou "NÃO", que correspondem a ingestão do medicamento. Caso ingerido o usuário clica em "SIM", senão, o usuário clica em "NÃO". Caso o usuário tome o medicamento antes do alarme disparar, o mesmo terá a opção de desativar o toque do alarme previamente. E assim o ciclo continua até o final do tratamento do usuário.

## 1.2 Plataforma de Desenvolvimento
### Equipamento dos Desenvolvedores
- Processador: i5 10ª geração
- Memória RAM: 8 GB
- Armazenamento: 240 GB

### Ferramentas de Software
- Visual Studio Code (Front-end e Back-end)
- Android Studio (Desenvolvimento Mobile)
- MySQL (Banco de Dados)

## 1.3 Plataforma de Operação
- Dispositivos móveis Android ou iOS
- Requisitos do Dispositivo:
  - 2 GB de memória RAM
  - 8 GB de memória ROM
  - MediaTek MT6739

# 2. Definições e Siglas
A definir...

# 3. Perspectiva do Produto
## 3.1 Modos de Operação
O MedicAê suporta múltiplos modos de operação, incluindo back-end, front-end, mobile e stand-alone.

## 3.2 Requisitos de Adaptação ao Ambiente
O aplicativo deve cumprir as regulamentações legais e atender a requisitos específicos de ambientes críticos.

# 4. Funções do Produto
O MedicAê oferece as seguintes funções:

### PARA O ADMINISTRADOR
- Acesso ao dispositivo com login
- Criação de usuários dependentes (se necessário)
- Cadastro de medicamentos, horários e notificações para dependentes
- Acompanhamento em tempo real da ingestão de medicamentos
- Modificação e exclusão de medicamentos

### PARA O USUÁRIO
- Acesso ao aplicativo
- Acompanhamento de medicamentos e horários no calendário
- Recebimento de alertas sonoros e pop-ups nos horários dos medicamentos
- Registro da ingestão de medicamentos



## Características dos usuários
Usuarios de todas as idades, desde adultos ou adolecentes que querem ter um controle maior sobre os medicamentos dos filhos ou irmãos até idosos e pessoas dependentes de cuidados medicos.

*O UNICO CRITERIO DE USO SERIA O CONHECIMENTO MINIMO SOBRE CELULARES COMO SABER CLICAR EM UMA TELA
*
## Restrições
A DEFINIR

## Hipóteses de trabalho
Sistema operacional Windows ou Linuz<br>
Ferramentas utilizadas:<br>
Visual estudio code <br>
Compilador de banco de dados generico<br>
Android Estudio<br>

"Diferencial"<br>
Linceça a programas de acesso remoto<br>
ANYDESK<br>
TEAM VIEWER<br>

# Requisitos específicos

## Interfaces externas
### Visão geral
Iterface intuitiva e direta para o usuario, tendo a principal
tela do aviso o mais simples e compacta possivel<br>

As entradas serão resumidas pelos dados de do usuario sobre a ingestão ou não do medicamento<br>

As saidas serão relatorio e planilhas contendo os horarios e dados informados pelo usuario;<br>
### Requisitos para interfaces gráficas de usuário
Mockups e wireframes.
Sugere-se, no caso de interfaces gráficas, a inclusão dos seguintes elementos:
a. Um esboço do layout gráfico sugerido para a interface.
b. Uma descrição dos relacionamentos com outras interfaces.
c. Um diagrama de estados/atividades, caso necessário para melhor entender-se o
comportamento requerido da interface.
d. Uma lista dos campos de dados da interface.
e. Uma lista dos comandos da interface.
f. BPM.

## Requisitos funcionais
### Diagramas de casos de uso
Modelo UML de Casos de Uso.
Incluir todos os casos de uso que se pretende implementar em uma liberação. Pode-se incluir
ainda um certo caso de uso e seus relacionamentos, todos os casos de uso para um certo ator.

### Fluxos dos casos de uso
Casos de Uso Expandidos e Diagramas de Atividades.
a. Pré-condições para a realização do caso de uso.
b. Fluxo principal do caso de uso (sucesso), descrito na forma de uma sequência de
passos.
c. Fluxos alternativos do caso de uso.
d. Descrições mais formais, como diagramas de estado ou de atividade, se a
complexidade do caso de uso exigir.
e. Observações.

## Requisitos não-funcionais
### Requisitos de desempenho
Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios.
Requisitos de desempenho devem ser especificados de forma quantitativa e mensurável.

### Requisitos de dados persistentes
Sistemas de gerenciamento de banco de dados e modelo de persistência.
Descrevem-se aqui estruturas lógicas de dados persistentes, que mantém seu valor após a
execução do programa e que sejam usadas pelo produto. Cada estrutura de dados pode ser,
por exemplo, um arquivo convencional ou uma tabela em um banco de dados.
Obs.: Incluir aqui o modelo de banco de dados.

### Restrições ao desenho
Restrições de projeto impostas por padrões externos, com influência da legislação, tipo
legislação fiscal municipal, estadual e federal.

### Atributos de Qualidade
Indica os atributos de qualidade, seguindo as características e sub características
recomendadas pela norma [ISO-9126](https://drive.google.com/open?id=14-
OfxrvT5pD4sblFt234r8NPBNwt2HmG) ou mais atual.

## Objetos/Classes
### Modelo Conceitual
Ou Classes de Análise, ou Modelo de Domínio. São sinônimos para: Classes, Associações,
nomes das associações, Multiplicidades e Atributos, mas sem métodos.

### DSS – Diagramas de Sequência do Sistema
Eventos e Operações de Casos de Uso, denotando as mensagens entre os objetos do domínio
para atender ao Caso de Uso).

### Contratos (das Operações do DSS)

### Classes de Implementação

Ou comumente denominado genericamente de Diagrama de Classes, com: Classes,
Associações, nomes das associações, Multiplicidades, Atributos e com Métodos. Atribuição de
responsabilidades com GRASP (General Responsibility Assignment Software Patterns) que são
um conjunto de princípios e diretrizes para atribuição de responsabilidades em projetos de
software orientados a objetos.

# Análise de UCP
As tabelas de escopo de valor do produto e tempo de desenvolvimento com Use Case Points -
UCP.

### Anexos

![Screenshot 2023-10-19 204909](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/fde3d248-ff50-4f71-8e34-e2b0b995b047)
<br>
![BPMN](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/139b2301-ee03-40cb-bd3f-c155b79f6da8)
![Trello png](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/54385fb3-eb11-4ec1-a32b-b425846451d2)


# Referências

IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes
— Requirements engineering.