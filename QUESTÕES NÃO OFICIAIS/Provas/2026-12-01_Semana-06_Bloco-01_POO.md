---
tipo: bloco
fonte: autoral
status: pendente
disciplina: ["Algoritmos, POO, SOLID e GoF"]
assunto: "POO: pilares, visibilidade, sobrecarga × sobrescrita, construtores, interface × classe abstrata, final, casting, composição × agregação, coesão e acoplamento (diagnóstico)"
semana: 6
data: 2026-12-01
---

# Bloco · POO · Programação Orientada a Objetos (15 questões · diagnóstico)

> Questões autorais no estilo FGV, elaboradas para treino. Não são questões oficiais.

> Prova diagnóstica, feita sem teoria, para medir o que ficou da faculdade. Assunto único: POO (Java e Python). Marque "?" no que não souber e pontinho nas candidatas. Nos códigos, rastreie linha a linha antes de marcar. Nunca deixe em branco.

## Questão 1

Em reunião de modelagem do sistema e-PERITOS, a analista Camila explicou à equipe duas decisões de projeto:

(1) a classe `Perito` terá apenas nome, CPF, especialidade e conta bancária, pois dados como altura ou time de futebol não interessam ao cadastro de peritos do Tribunal;

(2) o atributo `honorarios` ficará privado e só poderá ser alterado pelo método `registrarPagamento()`, que valida o valor e grava o histórico antes de atualizar o campo.

Os princípios da orientação a objetos aplicados em (1) e (2) são, respectivamente:

(A) encapsulamento e abstração;

(B) abstração e encapsulamento;

\(C) abstração e polimorfismo;

(D) herança e encapsulamento;

(E) polimorfismo e abstração.

---

## Questão 2

Observe a classe Java a seguir, do sistema SIGEP-PB.

```java
package br.jus.tjpb.processo;

public class Processo {
    private   int    nivelSigilo;
              String classe;
    protected String numero;
    public    String vara;
}
```

O analista Rodrigo criou duas classes no pacote `br.jus.tjpb.portal`: `ConsultaPublica`, que não herda de `Processo`, e `ProcessoEletronico`, que estende `Processo`.

Considerando as regras de visibilidade do Java, é correto afirmar que:

(A) `ConsultaPublica` acessa `vara` e `numero`, mas não acessa `classe` nem `nivelSigilo`;

(B) uma classe do pacote `br.jus.tjpb.processo` acessa `vara` e `classe`, mas não acessa `numero` nem `nivelSigilo`;

\(C) `ProcessoEletronico` acessa `vara`, `numero` e `classe` por herança, mas não acessa `nivelSigilo`;

(D) `ProcessoEletronico` acessa `vara` e `numero` por herança, mas não acessa `classe` nem `nivelSigilo`;

(E) `ProcessoEletronico` acessa `nivelSigilo` diretamente, pois atributos `private` são herdados e visíveis nas subclasses.

---

## Questão 3

O analista Fábio escreveu o trecho Python a seguir para o módulo de contas judiciais do sistema e-DEPÓSITO.

```python
class ContaJudicial:
    def __init__(self, valor):
        self.__saldo = valor

    @property
    def saldo(self):
        return self.__saldo

c = ContaJudicial(500)
print(c.saldo)                  # linha 1
print(c._ContaJudicial__saldo)  # linha 2
print(c.__saldo)                # linha 3
```

Ao executar o trecho, as linhas 1, 2 e 3 produzem, respectivamente:

(A) 500, 500 e erro `AttributeError`, pois o Python renomeia internamente `__saldo` para `_ContaJudicial__saldo`;

(B) 500, erro `AttributeError` e 500, pois o nome original continua acessível e o renomeado não existe;

\(C) erro `AttributeError` nas três linhas, pois atributos com dois sublinhados são privados como no Java;

(D) 500, erro `AttributeError` e erro `AttributeError`, pois o Python bloqueia qualquer acesso externo a atributos privados;

(E) 500, 500 e 500, pois os dois sublinhados são só uma convenção, sem efeito sobre o nome do atributo.

---

## Questão 4

A analista Letícia revisa o trecho Java a seguir, do sistema SISCUSTAS-PB.

```java
class Calculadora {
    int custas(int dias) { return dias * 10; }
    int custas(int dias, int partes) { return dias * 10 + partes * 5; }
}

class CalculadoraRecursal extends Calculadora {
    @Override
    int custas(int dias) { return dias * 20; }
}

// no método main:
Calculadora c = new CalculadoraRecursal();
System.out.println(c.custas(3) + c.custas(3, 2));
```

O valor impresso e o mecanismo que decide qual versão de `custas(3)` é executada são:

(A) 70, pois a chamada é resolvida em tempo de compilação, pelo tipo declarado `Calculadora`;

(B) 130, pois a sobrescrita de `custas(int)` também altera o cálculo feito pela versão com dois parâmetros;

\(C) 100, pois a sobrescrita é resolvida em tempo de execução, pelo tipo do objeto criado;

(D) 100, pois a sobrecarga é resolvida em tempo de execução, pelo tipo do objeto criado;

(E) o código não compila, pois `CalculadoraRecursal` não define `custas(int, int)`.

---

## Questão 5

O analista Marcos encontrou o trecho Java a seguir no módulo de cargos do sistema JUSTIÇAPB+.

```java
class Servidor {
    static String tipo() { return "S"; }
    String cargo() { return "servidor"; }
}

class Analista extends Servidor {
    static String tipo() { return "A"; }
    String cargo() { return "analista"; }
}

// no método main:
Servidor s = new Analista();
System.out.println(s.tipo() + "-" + s.cargo());
```

Ao executar o trecho, será impresso:

(A) `A-analista`, pois os dois métodos são resolvidos pelo tipo do objeto criado;

(B) `S-servidor`, pois os dois métodos são resolvidos pelo tipo declarado da variável;

\(C) `A-servidor`, pois métodos estáticos usam o objeto e métodos de instância usam a variável;

(D) nada, pois o código não compila: métodos `static` não podem ser redeclarados na subclasse;

(E) `S-analista`, pois o método `static` é ocultado, e não sobrescrito, sendo escolhido pelo tipo declarado.

---

## Questão 6

Considere o código Java a seguir, do gerador de relatórios do sistema e-RELATA.

```java
class Relatorio {
    String titulo() { return "Geral"; }
    String gerar()  { return "[" + titulo() + "]"; }
}

class RelatorioVara extends Relatorio {
    String titulo() { return "Vara"; }
    String gerar()  { return super.gerar() + "*"; }
}

// no método main:
Relatorio r = new RelatorioVara();
System.out.println(r.gerar());
```

Ao executar o trecho, será impresso:

(A) `[Geral]*`, pois, dentro de `super.gerar()`, a chamada `titulo()` usa a versão da superclasse;

(B) `[Geral]`, pois a variável `r` foi declarada com o tipo `Relatorio`;

\(C) `[Vara]`, pois `r.gerar()` executa a versão de `Relatorio`, que usa `titulo()` da subclasse;

(D) `[Vara]*[Geral]`, pois `super.gerar()` executa as duas versões de `titulo()`;

(E) `[Vara]*`, pois `titulo()` é resolvido pelo tipo do objeto, mesmo quando chamado dentro de `super.gerar()`.

---

## Questão 7

A analista Beatriz montou a hierarquia de classes a seguir para o módulo de peças processuais do sistema e-PROTOCOLO.

```java
class Documento {
    Documento() { System.out.print("D"); }
}

class Peticao extends Documento {
    Peticao() { System.out.print("P"); }
    Peticao(String tipo) { this(); System.out.print(tipo); }
}

class PeticaoInicial extends Peticao {
    PeticaoInicial() { super("X"); System.out.print("I"); }
}

// no método main:
new PeticaoInicial();
```

Ao executar a instrução `new PeticaoInicial()`, será impresso:

(A) `DPXI`;

(B) `DXI`;

\(C) `IXPD`;

(D) `PXI`;

(E) `DXPI`.

---

## Questão 8

No sistema e-COMUNICA, a analista Renata precisa definir um tipo comum para as classes `Citacao`, `Intimacao` e `Notificacao`, todas com o método `enviar()`. Uma restrição decisiva: as três classes **já estendem** a classe `DocumentoAssinado`, que não pode ser alterada, e o tipo comum deve oferecer uma implementação padrão do método `registrarEnvio()`.

Considerando o Java 8 ou superior, é correto afirmar que:

(A) a classe abstrata é a única opção, pois interfaces não podem ter métodos com implementação;

(B) a interface é a opção adequada, pois uma classe estende só uma classe, mas implementa várias interfaces, e a interface pode ter métodos `default` com corpo;

\(C) a classe abstrata é adequada, pois o Java permite estender várias classes, desde que todas sejam abstratas;

(D) a interface é adequada, pois permite declarar atributos de instância privados, herdados com estado próprio por cada classe;

(E) a classe abstrata é adequada e ainda pode ser instanciada com `new`, desde que não tenha nenhum método abstrato.

---

## Questão 9

O analista Henrique tentou compilar o código Java a seguir, do sistema e-MANDADOS, e o compilador acusou erro.

```java
abstract class AtoComunicacao {
    abstract void enviar();

    void registrar() {
        System.out.println("registrado");
    }
}

class MandadoCitacao extends AtoComunicacao {
    void registrar() {
        System.out.println("mandado registrado");
    }
}
```

O código possui um erro, pois a classe:

(A) `AtoComunicacao` não pode ter método concreto, por ter sido declarada `abstract`;

(B) `MandadoCitacao` não pode sobrescrever `registrar()`, que já tem implementação na superclasse;

\(C) `MandadoCitacao`, que é concreta, não implementa o método abstrato `enviar()`, devendo implementá-lo ou ser declarada `abstract`;

(D) `AtoComunicacao` precisa declarar um construtor, pois classes abstratas não recebem construtor padrão;

(E) `MandadoCitacao` deveria usar `implements`, e não `extends`, para herdar de uma classe abstrata.

---

## Questão 10

A analista Paula analisa o uso da palavra-chave `final` no módulo de prazos do sistema e-ATOS e anotou as afirmativas a seguir.

I\. A declaração `public final class CalculoPrazo` impede que outra classe estenda `CalculoPrazo`.

II\. Um método `final` da classe `Prazo` não pode ser sobrescrito na subclasse `PrazoRecursal`, mas pode ser sobrecarregado nela, com outra lista de parâmetros.

III\. Com a declaração `private final List<String> feriados = new ArrayList<>();`, a chamada `feriados.add("24/06")` não compila, pois a lista é `final`.

Está correto o que se afirma em:

(A) I, apenas;

(B) II, apenas;

\(C) III, apenas;

(D) I e II, apenas;

(E) I, II e III.

---

## Questão 11

Observe o trecho Java a seguir, do módulo de atos judiciais do sistema e-JURIS.

```java
class Ato {}
class Despacho extends Ato {}
class Sentenca extends Ato {}

// no método main:
Ato a1 = new Despacho();       // linha 1
Despacho d = (Despacho) a1;    // linha 2
Ato a2 = new Sentenca();       // linha 3
Despacho d2 = (Despacho) a2;   // linha 4
Sentenca s = new Ato();        // linha 5
```

Sobre as linhas numeradas, é correto afirmar que:

(A) a linha 1 não compila, pois o upcasting precisa ser explícito;

(B) a linha 2 não compila, pois o downcasting exige um teste com `instanceof` antes;

\(C) a linha 4 não compila, pois `Despacho` e `Sentenca` são classes irmãs, e a linha 5 compila;

(D) a linha 4 compila, mas lança `ClassCastException` na execução, e a linha 5 não compila;

(E) as linhas 4 e 5 compilam e só falham na execução, com `ClassCastException`.

---

## Questão 12

O analista Gustavo modela em UML duas relações do sistema e-SESSÕES:

- cada `Movimentacao` pertence a um único `Processo`, só existe vinculada a ele e é apagada junto com ele;
- uma `SessaoJulgamento` reúne vários `Desembargador`, que continuam existindo e participam de outras sessões depois que a sessão é encerrada.

As relações Processo–Movimentacao e SessaoJulgamento–Desembargador são, respectivamente:

(A) composição e agregação, com losango cheio junto a `Processo` e losango vazado junto a `SessaoJulgamento`;

(B) agregação e composição, com losango vazado junto a `Processo` e losango cheio junto a `SessaoJulgamento`;

\(C) composição e agregação, com losango cheio junto a `Movimentacao` e losango vazado junto a `Desembargador`;

(D) composição nos dois casos, com losango cheio junto a `Processo` e junto a `SessaoJulgamento`;

(E) associação simples e agregação, com seta aberta de `Processo` para `Movimentacao` e losango vazado junto a `SessaoJulgamento`.

---

## Questão 13

No sistema e-INTIMA+, a classe `Intimacao` foi declarada como `class Intimacao extends EmailService` só para reaproveitar o método `enviar()`. Agora o Tribunal exige que o canal de envio (e-mail, SMS ou Diário de Justiça eletrônico) possa ser **trocado em tempo de execução**, conforme o cadastro da parte. O analista Diogo foi chamado para corrigir o projeto.

Segundo os princípios da orientação a objetos, a melhor solução é:

(A) manter a herança, pois ela é a forma mais indicada de reutilizar código entre classes;

(B) tornar `EmailService` abstrata, para obrigar `Intimacao` a sobrescrever todos os métodos herdados;

\(C) fazer `Intimacao` estender também `SmsService` e `DjeService`, combinando os canais por herança múltipla;

(D) declarar públicos os atributos de `EmailService`, para que `Intimacao` os use sem herança;

(E) substituir a herança por composição, com `Intimacao` tendo um atributo do tipo de um canal de envio, pois intimação não "é um" serviço de e-mail.

---

## Questão 14

A analista Sônia escreveu o trecho Python a seguir para montar as pautas do sistema e-PAUTA+.

```python
class Pauta:
    processos = []

    def __init__(self, camara):
        self.camara = camara

    def incluir(self, numero):
        self.processos.append(numero)

p1 = Pauta("1ª Câmara Cível")
p2 = Pauta("2ª Câmara Cível")
p1.incluir("0801")
p2.incluir("0802")
print(len(p1.processos), len(p2.processos))
```

Ao executar o trecho, será impresso:

(A) `1 1`, pois cada objeto recebe a sua própria lista ao ser criado;

(B) `1 2`, pois a segunda instância recebe a lista da primeira com o item já incluído;

\(C) `2 2`, pois `processos` é atributo de classe, e a mesma lista é compartilhada pelos dois objetos;

(D) `0 0`, pois `append()` em `self.processos` cria uma cópia local que é descartada;

(E) erro `AttributeError`, pois `processos` não foi definido no `__init__`.

---

## Questão 15

No sistema e-PROTOCOLO, a classe `GerenciadorProcesso` cadastra processos, gera o PDF da capa, envia e-mails às partes e calcula custas. Para isso, ela lê e altera diretamente os atributos públicos das classes `Parte`, `Advogado` e `ContaBancaria`, e qualquer mudança interna nessas classes quebra a gerenciadora. A analista Mirela foi chamada para avaliar o projeto.

O diagnóstico correto e o objetivo da refatoração são:

(A) alta coesão e alto acoplamento; o objetivo é reduzir a coesão, separando dados de comportamento;

(B) baixa coesão e alto acoplamento; o objetivo é alta coesão e baixo acoplamento;

\(C) baixa coesão e baixo acoplamento; o objetivo é alta coesão e alto acoplamento, concentrando as dependências;

(D) alta coesão e baixo acoplamento; a classe já segue o padrão desejado e não precisa mudar;

(E) baixa coesão e alto acoplamento; o objetivo é baixa coesão e baixo acoplamento, com menos classes no sistema.

---

## Minhas respostas

| Questão | Resposta |
|---|---|
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |
| 6 | |
| 7 | |
| 8 | |
| 9 | |
| 10 | |
| 11 | |
| 12 | |
| 13 | |
| 14 | |
| 15 | |
