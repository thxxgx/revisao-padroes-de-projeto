HERANÇA (Inheritance)
1. Conceito

Mecanismo onde uma classe (subclasse/filha) herda atributos e métodos de outra classe (superclasse/pai).

Usado para reutilização de código e organização hierárquica.

2. Sintaxe
class Animal { ... }

class Cachorro extends Animal { ... }

3. Tipos de membros

Herdados: public, protected

Não herdados diretamente: private (acessível só via métodos públicos)

Construtores não são herdados, mas podem ser chamados:

super();

4. Palavras-chave importantes

extends → cria herança

super → acessa membros da superclasse (métodos, construtores)

this → referencia a própria classe

5. Sobrescrita (Override)

Subclasse redefine um método da superclasse.

Usa @Override:

@Override
public void fazerSom() { ... }

6. Regras da sobrescrita

Mesma assinatura (nome + parâmetros)

Mesmo tipo de retorno (ou covariante)

Não pode reduzir visibilidade (ex: de public para private)

 POLIMORFISMO
1. Conceito

A capacidade de um objeto assumir diferentes formas, dependendo do contexto.

2. Tipos
✔ Polimorfismo de sobrescrita (dinâmico)

O mais cobrado em Java.

Animal a = new Cachorro();
a.fazerSom(); // chama método de Cachorro

✔ Polimorfismo de sobrecarga (overload / estático)

Vários métodos com mesmo nome, mas assinaturas diferentes:

void soma(int a, int b);
void soma(double a, double b);

3. Ligação dinâmica (dynamic dispatch)

Java escolhe em tempo de execução qual método chamar.

Baseado no tipo real do objeto (não no tipo da referência).

 CLASSES ABSTRATAS E INTERFACES (parte comum de herança/polimorfismo)
1. Classe abstrata

Pode ter métodos normais e abstratos.

Não pode ser instanciada.

abstract class Animal {
    abstract void fazerSom();
}

2. Interface

Define contrato.

Métodos são públicos e abstratos por padrão (em versões modernas podem ter default e static).

interface Som {
    void fazerSom();
}

 CASTING E instanceof
Upcasting (automático)

Subclasse → Superclasse

Animal a = new Gato(); // ok

Downcasting (explícito)

Superclasse → Subclasse
Requer verificação:

if(a instanceof Gato) {
    Gato g = (Gato) a;
}

 Vantagens da Herança e Polimorfismo

Reutilização de código

Extensibilidade

Permite generalização (ex.: lista de Animal conter Cachorro, Gato, etc.)

Torna código mais flexível e modular

 Resumo final para decorar

Herança: extends; subclasses herdam atributos/métodos; construtores não são herdados.

Polimorfismo: comportamento diferente para mesma chamada; decidido em runtime.

Override: redefinir método; usa @Override.

Overload: mesmo nome, parâmetros diferentes.

Upcasting é seguro; downcasting exige cuidado e instanceof.
