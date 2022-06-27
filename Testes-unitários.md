## O que são testes unitários?
Os testes unitários visam conferir se as pequenas partes de códigos em um projeto estão funcionando da maneira esperada, como os métodos presentes nas classes, lembrando que deve ser testados os métodos de forma individual, sem fazer a integração entre eles. 

## Qual o objetivo dos testes? 
Automatizar a verificação da consistência de um programa, que muitas vezes pode ser demorado e bastante custoso para um projeto, além de possibilitar a diminuição de ocorrências de erros em um sistema.

## Ferramentas a serem utilizadas
Frameworks **Mockito** e **JUnit**.

## O que é o Mockito?  
Um framework Java que ajuda na realização de testes. Ele é muito importante pois simula os métodos e as instâncias das classes. Essa simulação é chamada de mock, que pode ser traduzido como "zombaria", é um nome interessante, pois é realmente o que acontece, quando se utiliza o mock para instanciar uma classe, ela pensa que seus métodos realmente foram chamados, o que na realidade não acontece. 


### Principais funcionalidades
- **Mock:** cria uma instancia da classe de forma "mockada", como foi dito acima, será possível chamar os métodos, mas eles não serão invocados de maneira real.
    <p>Exemplo: 
    na classe CampusServiceImpl há uma dependência da classe CampusRepository, portanto na classe de testes do service, será necessário usar a anotação @Mock, para simular a instância da classe</p> 

    >@Mock
    >
    >private CampusRepository campusRepository;


- **InjectMocks:** muitas vezes as classes terão dependências, para sinaliza-las é necessário usar a anotação @injectMocks, dessa forma na classe que utilizar essa anotação será injetada as dependências anotadas com o @Mock. 
   <p>Exemplo:</p>

    >@Mock
    >private CampusRepository campusRepository;
    >
    >@InjectMocks
    >private CampusServiceImpl campusService;



- **Verify:** verifica se teve ou não alguma interação com os métodos implementados, além disso é possível verificar quantas vezes a operação ocorreu. 
   <p>Exemplo:</p>

   >verify(campusRepository, times(1)).save(any(Campus.class)); 

   Verifica se o método save foi chamado pelo menos uma vez com qualquer objeto da classe Campus.


- **When:** utilizado para configurar o que acontece na chamada de um método, como o seu retorno.
  <p>Exemplo:</p>

   >when(campusRepository.existsByAbbreviation(any(String.class))).thenReturn(true);

   "Força" que o método existsByAbbreviation da classe CampusRepository, passando qualquer tipo de string retornará o valor true

## O que é o JUnit?  
Um framework Java, assim como o Mockito, visa contribuir para a execução de testes unitários. Com ele é possível automatizar os processos de testagem de todos os testes quando uma nova versão estável do sistema for lançada, ou até mesmo a cada commit realizado, garantindo assim, a estabilidade e integridade do sistema após novas mudanças. 

### Principais funcionalidades 

- **assertTrue([mensagem], condição booleana)**:
   <p>Exemplo:</p>

- **assertFalse([mensagem], condição booleana)**:
   <p>Exemplo:</p>

- **assertEquals([mensagem], condição esperada, condição atual)**:
   <p>Exemplo:</p>

- **assertNull ([mensagem], objeto)**:
    <p>Exemplo:</p>

- **assertNotNull([mensagem], objeto)**:
    <p>Exemplo:</p>

- **assertSame([mensagem], condição esperada, condição atual)**:
    <p>Exemplo:</p>

- **assertNotSame([mensagem], condição esperada, condição atual)**:
   <p>Exemplo:</p> 
## Quais testes devem ser feitos?
## Como fazer os testes
### Exemplos
### Boas práticas 

## Referências
- https://inside.contabilizei.com.br/conceitos-basicos-sobre-mockito-73b931ce0c2c
- https://dev.to/daienelima/mockito-como-utilizar-de-maneira-simples-4h86
- https://medium.com/cwi-software/testando-seu-c%C3%B3digo-java-com-o-mockito-framework-8bea7287460a
- https://www.devmedia.com.br/junit-tutorial/1432
- https://mari-azevedo.medium.com/qualidade-e-junit-introduzindo-automatiza%C3%A7%C3%A3o-de-testes-unit%C3%A1rios-do-seu-software-java-no-dia-a-dia-849611de5574
