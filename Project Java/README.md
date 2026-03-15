# Projeto Java: Código Monolítico vs Código Modular

## Introdução

Quando começamos a programar, é comum escrever todo o código em um único lugar, misturando responsabilidades dentro de um único bloco. Isso é chamado de **código monolítico**.

Com o tempo, aprendemos que é melhor dividir o código em partes menores, cada uma com uma responsabilidade específica. Isso é chamado de **código modular**.

Este projeto demonstra, de forma simples, a diferença entre essas duas abordagens usando um exemplo de soma de dois números em Java.

---

## Estrutura do Projeto

```
Projeto-Java
│
├── modular
│   ├── Calculadora.java 
│   └── Modular.java
├── monolitico
│   └── Monolitico.java  
│
└── README.md
```

- A pasta `monolitico` contém o exemplo de código monolítico.
- A pasta `modular` contém o exemplo de código modular, dividido em duas classes.
- O `README.md` contém todas as explicações do projeto.

---

## Código Monolítico

### Arquivo: `monolitico/Monolitico.java`

No código monolítico, tudo está dentro do método `main`. Os valores são declarados, a operação é realizada e o resultado é exibido — tudo no mesmo lugar, sem separação de responsabilidades.

Isso funciona bem para exemplos muito pequenos, mas se o programa crescer, o código fica difícil de entender, manter e reutilizar.

### Como funciona

1. Duas variáveis `a` e `b` são declaradas com os valores `5` e `3`.
2. A soma é feita diretamente e armazenada na variável `resultado`.
3. O resultado é exibido no console com `System.out.println`.

Toda a lógica — os dados, a operação e a exibição — está concentrada em um único método.

---

## Código Modular

### Arquivos: `modular/Calculadora.java` e `modular/Modular.java`

No código modular, as responsabilidades são separadas em classes distintas:

- A classe `Calculadora` cuida da lógica de cálculo.
- A classe `Modular` cuida da execução do programa.

Essa separação torna o código mais organizado, mais fácil de manter e permite que a lógica de cálculo seja reutilizada em outros lugares sem precisar reescrever o código.

### Como funciona

1. A classe `Calculadora` define o método `somar`, que recebe dois números inteiros e retorna a soma deles.
2. Na classe `Modular`, dentro do método `main`, um objeto do tipo `Calculadora` é criado.
3. O método `somar` é chamado através desse objeto, passando os valores `5` e `3`.
4. O resultado retornado é armazenado na variável `resultado` e exibido no console.

---

## Papel de Cada Classe

| Classe          | Responsabilidade                                              |
|-----------------|---------------------------------------------------------------|
| `Monolitico`    | Contém tudo em um só lugar: dados, lógica e exibição          |
| `Calculadora`   | Responsável apenas pela lógica de cálculo (método `somar`)    |
| `Modular`       | Responsável por executar o programa, usando a `Calculadora`   |

---

## Comparação: Monolítico vs Modular

| Critério              | Monolítico                                      | Modular                                              |
|-----------------------|-------------------------------------------------|------------------------------------------------------|
| **Organização**       | Tudo em um único bloco, sem separação clara     | Código dividido em classes com responsabilidades claras |
| **Manutenção**        | Difícil: qualquer mudança afeta todo o código   | Fácil: cada parte pode ser alterada de forma independente |
| **Reutilização**      | Baixa: a lógica está presa dentro do `main`     | Alta: a classe `Calculadora` pode ser usada em outros programas |
| **Escalabilidade**    | Ruim: cresce de forma desorganizada             | Boa: novas funcionalidades podem ser adicionadas em novos módulos |

---

## Conclusão

A modularização é uma prática essencial no desenvolvimento de software. Mesmo que o resultado final dos dois programas seja o mesmo, exibir `Resultado: 8`a forma como o código está organizado faz toda a diferença.

Com o código modular:

- Fica mais fácil encontrar e corrigir erros.
- Novas funcionalidades podem ser adicionadas sem quebrar o que já existe.
- O código pode ser aproveitado em outros projetos.
- O trabalho em equipe se torna mais simples, pois cada pessoa pode trabalhar em um módulo diferente.

Para quem está começando, pode parecer mais trabalhoso separar o código em classes. Mas à medida que os projetos crescem, essa organização se torna indispensável para manter o controle do que foi desenvolvido.
