# 📚 Caderno Temático: Programação Orientada a Objetos em Java

## Sumário
- Contexto
- Objetivos Gerais
- Objetivos Específicos
- Justificativa
- Curadoria de Fontes
- Engenharia de Prompts e Cicatrizes
- Miniguia de Estudos
  - Resumos Estruturados
  - Glossário
  - Prompts Reutilizáveis



# 📚 Caderno Temático: Programação Orientada a Objetos em Java

## Contexto

A Programação Orientada a Objetos (POO) é um dos paradigmas mais utilizados no desenvolvimento de software moderno.
Seu principal objetivo é organizar os programas em objetos que representam entidades do mundo real, tornando o código
mais modular, reutilizável e de fácil manutenção.

A linguagem Java foi escolhida para este estudo por ser uma das principais linguagens que implementam os conceitos de 
Programação Orientada a Objetos de forma robusta e amplamente utilizada no mercado de trabalho e no meio acadêmico. 
O domínio desse paradigma é fundamental para o desenvolvimento de sistemas de médio e grande porte, além de servir 
como base para o aprendizado de diversos frameworks e tecnologias.

Este caderno temático reúne materiais de apoio, referências bibliográficas e experimentos realizados com ferramentas
de Inteligência Artificial para aprofundar o estudo dos principais conceitos de POO em Java.

## Objetivos Gerais

* Compreender os fundamentos da Programação Orientada a Objetos;
* Estudar a aplicação dos conceitos de POO utilizando a linguagem Java;
* Desenvolver a capacidade de modelar problemas utilizando classes e objetos;
* Aplicar os princípios de encapsulamento, herança, polimorfismo e abstração;
* Aprender boas práticas de desenvolvimento orientado a objetos;
* Construir uma base sólida para o desenvolvimento de projetos maiores em Java.

## Objetivos Específicos

* Identificar a diferença entre classes e objetos;
* Criar e utilizar métodos e atributos em Java;
* Implementar construtores e modificadores de acesso;
* Desenvolver hierarquias de classes utilizando herança;
* Utilizar polimorfismo para tornar o código mais flexível;
* Compreender o uso de classes abstratas e interfaces;
* Aplicar os conceitos estudados em pequenos exemplos práticos e exercícios de programação.

## Justificativa

O estudo da Programação Orientada a Objetos em Java é importante porque esse paradigma está presente na maioria dos 
sistemas desenvolvidos atualmente. Além disso, o conhecimento em POO é um dos requisitos fundamentais para profissionais
da área de desenvolvimento de software, sendo amplamente exigido em projetos acadêmicos e no mercado de trabalho.


# Curadoria de Fontes

| Fonte                                               | Tipo         | Objetivo                 | Justificativa                    |  
| ----------------------------------------------------| ------------ | ------------------------ | -------------------------------- |
| Apostila Caelum                                     | PDF          | Introdução à POO em Java | Material didático e prático      | 
| Oracle Java Tutorials                               | Documentação | Referência oficial       | Conteúdo técnico e atualizado    |
| Desbravando Java e Orientação a Objetos             | Livro        | Aprofundamento em POO    | Abordagem prática                |
| Programação Java com Ênfase em Orientação a Objetos | Livro        | Estudo completo de Java  | Material abrangente              |


| Links
| -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| https://www.kufunda.net/publicdocs/Java%20e%20Orienta%C3%A7%C3%A3o%20a%20Objetos-Caelum.pdf                                                                                  |
| https://docs.oracle.com/javase/tutorial/?utm_source=chatgpt.com                                                                                                              |
| https://www.kufunda.net/publicdocs/Desbravando%20Java%20e%20Orienta%C3%A7%C3%A3o%20a%20Objetos%20Um%20guia%20para%20o%20iniciante%20da%20linguagem%20(Rodrigo%20Turini).pdf  |
| https://www.google.com/url?sa=E&q=https%3A%2F%2Fbooks.google.com.br%2Fbooks%3Fid%3DtNw9J-UwtvsC                                                                              |




## Engenharia de Prompts e Cicatrizes


Nesta etapa, foram registrados os prompts utilizados para estudar Programação Orientada a Objetos em Java, os resultados obtidos e as dificuldades encontradas durante
a interação com a Inteligência Artificial. O objetivo é demonstrar o processo de aprendizado, a evolução das perguntas realizadas e a capacidade de refinar consultas 
para obter respostas mais completas e precisas.

## Exemplo 1 – Conceito de Encapsulamento

### Prompt Inicial

    "O que é encapsulamento em Java?"

### Resultado Obtido

"O encapsulamento é um dos conceitos fundamentais da Orientação a Objetos e pode ser resumido pela regra de "não mostrar as cartas do seu baralho"
 Em vez de enxergar um programa como um bloco monolítico, o encapsulamento permite dividi-lo em partes menores, ocultando os detalhes internos de como cada objeto realiza seu 
trabalho (a implementação) e expondo apenas o que é estritamente necessário para o mundo exterior (a interface)

O encapsulamento efetivo é construído sobre três pilares essenciais:

    Abstração: simplificar um problema focando apenas nos detalhes pertinentes.

    Ocultação da implementação: proteger o objeto de interações externas inadequadas e vice-versa.

    Divisão de responsabilidades: garantir que cada objeto cuide de sua própria lógica e regras de negócio, gerando um baixo acoplamento.

Por que encapsular?

 Se deixarmos os dados e variáveis de um objeto expostos publicamente, qualquer código externo poderá alterar o estado interno do objeto de forma direta
Isso abre espaço para que o objeto fique em um estado inconsistente ou inválido.

 Ao encapsular, protegemos os atributos com modificadores de acesso (como o private) e centralizamos a responsabilidade de alteração e validação de regras dentro do próprio objeto, facilitando 
também futuras alterações de lógica sem impactar quem utiliza a classe.

Exemplo Prático: 
O problema de não encapsular. Imagine que temos uma classe que representa um item de compra e queremos aplicar um desconto que não pode ser maior que 100% (ou seja, deve estar entre 0 e 1 no código):

// CLASSE SEM ENCAPSULAMENTO (Ruim)
public class ItemIncorreto {
    public double precoUnitario;
    public double desconto; // Valor público! Pode ser alterado diretamente de fora.
    public int quantidade;

    public ItemIncorreto(double preco, int quantidade) {
        this.precoUnitario = preco;
        this.quantidade = quantidade;
    }

    public double getTotalAjustado() {
        double total = precoUnitario * quantidade;
        double totalDesconto = total * desconto;
        return total - totalDesconto;
    }
}

Se um usuário utilizar essa classe incorreta, ele poderá modificar o atributo diretamente e colocar o objeto em um estado inválido:

 public class Executor {
    public static void main(String[] args) {
        ItemIncorreto monitor = new ItemIncorreto(600.0, 1);
        
        // Atribuição direta inválida: o desconto deveria ser de no máximo 1.0 (100%)
        monitor.desconto = 1.25; 
        
        // Isso resultará em um total negativo absurdo!
        System.out.println("Total incorreto: $" + monitor.getTotalAjustado()); 
    }
} 

Resolvendo o problema com Encapsulamento em Java. Para aplicar o encapsulamento, devemos:
Alterar a visibilidade das variáveis para private, impedindo o acesso direto de fora da classe. Criar métodos públicos de acesso controlados (Getters e Setters) apenas se houver real 
necessidade, incluindo validações

// CLASSE ENCAPSULADA (Correto)

public class ItemEncapsulado {
    private double precoUnitario; // Atributos protegidos (private)
    private double desconto;      
    private int quantidade;

    public ItemEncapsulado(double preco, int quantidade) {
        this.precoUnitario = preco;
        this.quantidade = quantidade;
    }

    // Método que encapsula a regra de cálculo do desconto
    public void setDesconto(double valor) {
        if (valor >= 0 && valor <= 1) {
            this.desconto = valor; // Só aceita o desconto se ele for viável
        } else {
            this.desconto = 0; // Caso contrário, força o desconto para zero
        }
    }

    public double getDesconto() {
        return this.desconto;
    }

    public double getTotalAjustado() {
        double total = precoUnitario * quantidade;
        double totalDesconto = total * desconto;
        return total - totalDesconto;
    }
}

Agora, ao tentar inserir um valor inválido de fora, o erro é capturado pela validação interna e o estado do objeto permanece protegido e consistente:

public class Executor {
    public static void main(String[] args) {
        ItemEncapsulado monitor = new ItemEncapsulado(600.0, 1);
        
        // monitor.desconto = 1.25; <-- ISSO NÃO COMPILA MAIS! O atributo é privado.
        
        monitor.setDesconto(1.25); // O método filtra o valor inválido e o define como 0
        System.out.println("Total protegido: $" + monitor.getTotalAjustado()); // Retornará o valor correto sem desconto negativo
    }
}"

A IA forneceu uma resposta bastante completa, apresentando a definição de encapsulamento, seus principais objetivos, os pilares relacionados ao conceito 
(abstração, ocultação da implementação e divisão de responsabilidades) e exemplos práticos em Java utilizando modificadores de acesso e validações de atributos.


# Resumos Estruturados

## Classes e Objetos

Uma classe é um modelo que define atributos e comportamentos de um determinado tipo de objeto. Um objeto é uma instância dessa classe, ou seja, uma entidade criada a 
partir do modelo definido.

Exemplo:

public class Pessoa {
    String nome;
    int idade;
}
Pessoa p = new Pessoa();
p.nome = "Lucas";
p.idade = 21;


## Encapsulamento

O encapsulamento consiste em ocultar os detalhes internos de implementação de um objeto e permitir o acesso aos seus dados de forma controlada, geralmente por meio de 
métodos públicos. 

Principais benefícios:

Proteção dos dados;
Maior segurança e consistência;
Facilidade de manutenção;
Menor acoplamento entre classes.


## Herança

A herança permite que uma classe reutilize atributos e métodos de outra classe.

Exemplo:

class Animal {
    void emitirSom() {
        System.out.println("Som");
    }
}

class Cachorro extends Animal {
}


## Polimorfismo

O polimorfismo permite que um mesmo método tenha comportamentos diferentes dependendo do objeto que o executa.

Exemplo:

Animal a = new Cachorro();
a.emitirSom();


## Abstração

A abstração consiste em representar apenas as características essenciais de um objeto, escondendo detalhes desnecessários.

Pode ser implementada através de:

Classes abstratas;
Interfaces.


## Interfaces

As interfaces definem contratos que outras classes devem implementar.

Exemplo:

interface Pagamento {
    void pagar();
}


## Construtores

São métodos especiais utilizados para inicializar objetos.

Exemplo:

public Pessoa(String nome) {
    this.nome = nome;
}


dit

| Termo          | Definição                                        |
| -------------- | ------------------------------------------------ |
| Classe         | Modelo utilizado para criar objetos.             |
| Objeto         | Instância de uma classe.                         |
| Atributo       | Característica de um objeto.                     |
| Método         | Ação executada pelo objeto.                      |
| Construtor     | Método responsável pela inicialização do objeto. |
| Encapsulamento | Proteção dos dados internos do objeto.           |
| Herança        | Reutilização de código entre classes.            |
| Polimorfismo   | Capacidade de assumir diferentes comportamentos. |
| Abstração      | Representação das características essenciais.    |
| Interface      | Contrato que define comportamentos.              |
| Instância      | Objeto criado a partir de uma classe.            |
| Pacote         | Agrupamento de classes relacionadas.             |





# Prompts Reutilizáveis

# Para aprender um conceito

    "Explique [conceito] em Java de forma didática, com exemplos e aplicações práticas."

# Para revisar conteúdo

    "Resuma o conceito de [conceito] em Java em tópicos."

# Para praticar

    "Crie três exercícios sobre [conceito] em Java, com respostas comentadas."

# Para comparar conceitos

    "Compare [conceito A] e [conceito B] em Java, apresentando vantagens, desvantagens e exemplos."

# Para desenvolver projetos

    "Crie um pequeno projeto em Java que utilize [conceito] e explique a implementação passo a passo."

# Para identificar erros

    "Quais são os erros mais comuns que iniciantes cometem em [conceito] em Java?"