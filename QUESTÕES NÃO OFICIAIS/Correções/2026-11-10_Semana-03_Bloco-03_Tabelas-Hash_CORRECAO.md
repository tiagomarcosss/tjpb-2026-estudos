---
tipo: correcao
fonte: autoral
disciplina: ["Algoritmos, POO, SOLID e GoF"]
assunto: "Estruturas de dados: tabelas hash (encadeamento, sondagem linear, fator de carga, pior caso, equals/hashCode, hash × árvore, chave em Python, remoção) (8 questões)"
semana: 3
data: 2026-11-30
acertos: 6
total: 8
---

# Correção · Algoritmos · Tabelas hash · 8 questões

**Data:** 30/11/2026 (bloco de 10/11, feito depois da teoria de 11/11 e da revisão de hoje) · **Semana 6 (conteúdo da Semana 3)** · **Placar: 6/8 (75%)** · 2 erros · 0 "não sabia"

**Respostas lidas das anotações do PDF (PdfCraft):** 1-E · 2-B · 3-E · 4-A · 5-C · 6-E · 7-C · 8-D

> Questões autorais no estilo FGV, elaboradas para treino. Não são questões oficiais.

> **Como li as marcas:** usei os círculos nas letras (a tabela "Minhas respostas" ficou vazia). Na Q2 há **pontinhos na (B) e na (D)**: acerto **com dúvida**. A Q6 estava sem marca na 1ª leitura; você circulou a (E) depois e salvou. Na Q4, a anotação escrita ("virou uma lista normal que tem que ver um por um") foi usada como raciocínio. Nenhum "?".

| Questão | Assunto | Sua | Gabarito | Resultado |
|---|---|---|---|---|
| 1 | Encadeamento separado (k mod 7, inserção no fim) | E | D | ❌ |
| 2 | Sondagem linear (posição e posições examinadas) | B | B | ✅ (com dúvida) |
| 3 | Fator de carga e rehash | E | E | ✅ |
| 4 | Função de hash constante: pior caso | A | A | ✅ |
| 5 | Java: equals sem hashCode no HashSet | C | C | ✅ |
| 6 | Hash × árvore balanceada (TreeMap) | E | E | ✅ |
| 7 | Python: lista como chave de dicionário | C | B | ❌ |
| 8 | Remoção na sondagem linear (lápide) | D | D | ✅ |

**Por tipo:**

| Tipo | Questões | Placar |
|---|---|---|
| Inserção na mão (mod, encadeamento, sondagem) | 1, 2 | 1/2 |
| Conceitos (fator de carga, pior caso, remoção, hash × árvore) | 3, 4, 6, 8 | **4/4** |
| Código (Java e Python) | 5, 7 | 1/2 |

**Acertos firmes:** 5 de 6 (Q2 com dúvida entre B e D). **Erros convictos:** 2 de 2 (nenhum com "?" ou pontinho).

**Comparação:** na mesma disciplina, Big-O (06/11) 7/12 (58%) → listas, pilhas e filas (11/11) 8/10 (80%) → árvores (11/11) 5/10 e treino 12/15 (80%) → **hash 6/8 (75%)**. No Simulado 02 (16/11) a questão de hash (Q29) já tinha saído certa e firme. Os 4 conceitos saíram todos certos: a parte de "por que" está firme. Os 2 erros foram de **execução**: na Q1 o desenho estava certo e a letra marcada não era a do desenho; na Q7 faltou a regra de chave imutável do Python.

---

## Questão 1 · ❌ Errou

O sistema e-GUIAS usa uma tabela hash com 7 posições (0 a 6), função de hash h(k) = k mod 7 e tratamento de colisões por encadeamento separado, em que cada nova chave é inserida **no fim** da lista da sua posição. O analista Otávio inseriu, nesta ordem, as chaves 17, 8, 10, 14, 24 e 20.

A posição com mais chaves e a sequência da lista nessa posição são:

(A) posição 1, com 8 → 17 → 24;

(B) posição 3, com 24 → 10 → 17;

\(C) posição 4, com 10 → 17 → 24;

✅ **(D) posição 3, com 17 → 10 → 24;**

❌ (E) posição 3, com 10 → 17 → 24. ← sua resposta

**A conta:**

| Chave (na ordem) | 17 | 8 | 10 | 14 | 24 | 20 |
|---|---|---|---|---|---|---|
| k mod 7 | 3 (14 + 3) | 1 | 3 (7 + 3) | 0 | 3 (21 + 3) | 6 |

```
0: 14
1: 8
2:
3: 17 → 10 → 24     ← entra no FIM, na ordem de inserção
4:
5:
6: 20
```

**Onde você se confundiu:** o seu desenho estava **certo**: na coluna da posição 3 você escreveu **17, 10, 24**, de cima para baixo, exatamente a lista da (D). Mas circulou a (E), que tem os mesmos três números em **outra ordem** (10 → 17 → 24, que é a ordem crescente). Provavelmente conferiu "posição 3 + os três números certos" e parou, sem comparar a ordem elemento por elemento. Detalhe menor no rascunho: o 14 ficou na coluna 2, mas 14 mod 7 = **0** (14 é múltiplo de 7); não mudou a resposta.

**Por que as outras erram:** (A) põe tudo na posição 1 (só o 8 vai para lá) · (B) inverte a ordem, como se a inserção fosse no **início** · \(C) erra a posição (o resto é 3, não 4) · (E) ordena os valores, mas lista encadeada **não ordena**: guarda na ordem em que chegaram.

📌 **Encadeamento com inserção no fim = ordem de chegada, não ordem crescente.** Quando duas alternativas têm os mesmos elementos, compare **posição a posição** com o seu rascunho antes de circular.

---

## Questão 2 · ✅ Acertou (com dúvida)

A analista Isabela implementou, no sistema e-PAUTA, uma tabela hash com 10 posições (0 a 9), função de hash h(k) = k mod 10 e endereçamento aberto com sondagem linear (em caso de colisão, tenta-se a posição seguinte, voltando ao 0 após o 9). A tabela estava vazia, e foram inseridas, nesta ordem, as chaves 31, 41, 52, 11 e 60.

A posição ocupada pela chave 11 e o número de posições examinadas para inseri-la, contando a posição inicial, são, respectivamente:

(A) posição 1 e 1 posição examinada;

✅ **(B) posição 4 e 4 posições examinadas;** ← sua resposta

\(C) posição 2 e 2 posições examinadas;

(D) posição 4 e 3 posições examinadas;

(E) posição 5 e 5 posições examinadas.

**A conta:** 31 → 1 · 41 → 1 ocupada → **2** · 52 → 2 ocupada → **3** · 11 → 1, 2, 3 ocupadas → **4** livre. Examinou 1, 2, 3 e 4 = **4 posições**. O 60 vai para a posição 0 e não interfere.

**Por quê:** você escreveu as posições em cima das chaves (31 · 41 · 52 · 11 → 1 · 2 · 3 · 4) e acertou a posição. A dúvida (pontinhos na B e na D) era só a contagem: 4 ou 3? O enunciado resolve: **"contando a posição inicial"**. A posição 1, onde o 11 começa, também foi examinada (estava ocupada). A (D) é a contagem só das colisões, sem a inicial.

📌 **Posições examinadas = todas as casas olhadas, incluindo a inicial e a que estava livre.** Se o enunciado disser "colisões", aí não conta a casa livre.

---

## Questão 3 · ✅ Acertou

O cache de consultas do sistema e-CONSULTA é uma tabela hash com 2.000 posições e tratamento de colisões por encadeamento separado. Em determinado momento, a tabela armazena 1.500 chaves, distribuídas de modo uniforme pela função de hash. O analista Hugo precisa informar o fator de carga da tabela à equipe.

O fator de carga e a sua interpretação correta são:

(A) 1,33, e, acima de 1, a tabela com encadeamento deixa de aceitar novas chaves;

(B) 0,75, e, com encadeamento, o fator de carga nunca pode passar de 1;

\(C) 0,75, e o tempo médio de busca passa a ser O(n), o que exige trocar a tabela por uma árvore;

(D) 0,25, que é a fração de posições ainda livres na tabela;

✅ **(E) 0,75, que é o número médio de chaves por posição, e o redimensionamento (rehash) mantém a busca média em O(1).** ← sua resposta

**Por quê:** α = 1.500 ÷ 2.000 = 0,75. Você sublinhou "2.000 posições" e "encadeamento separado" e riscou o 1,33 (divisão invertida) e o 0,25 (o que falta para 1). (B) erra porque com encadeamento α **pode** passar de 1 · \(C) erra porque 0,75 é o limite usual do rehash, e a busca média continua O(1).

Um ajuste de leitura: você anotou "75%". Pense em **0,75 chave por posição**, não em "75% cheia". Com encadeamento, α pode ser 1,5 ou 3, e "300% cheia" não faz sentido.

📌 **α = chaves ÷ posições = média de chaves por posição.** Não é porcentagem de ocupação nem fração livre.

---

## Questão 4 · ✅ Acertou

A equipe da analista Mirela desenvolveu uma tabela hash própria para o sistema e-CUSTAS, com tratamento de colisões por encadeamento em listas encadeadas simples, não ordenadas. Por erro de implementação, a função de hash da classe Processo devolve sempre o valor 42, qualquer que seja o processo. A tabela armazena n processos.

A complexidade de tempo da busca de um processo nessa tabela, no pior caso, é:

✅ **(A) O(n), pois todas as chaves caem na mesma posição, e a busca percorre uma única lista com n elementos;** ← sua resposta

(B) O(1), pois a tabela hash garante acesso constante, independentemente da função de hash;

\(C) O(log n), pois a tabela mantém ordenada a lista de chaves que colidem;

(D) O(1), pois o método equals() compara os objetos diretamente, sem percorrer a lista;

(E) O(n²), pois cada busca recalcula o hash de todos os elementos armazenados.

**Por quê:** a sua anotação está perfeita: "virou uma lista normal que tem que ver um por um". Você sublinhou as três pistas: "listas encadeadas simples", "não ordenadas" (derruba a C) e "no pior caso". (B) é a pegadinha do "garante O(1)" · (D) o equals compara, mas um por um, dentro da lista · (E) o hash é calculado uma vez por busca.

📌 **Hash constante (ou ruim) = todas as chaves na mesma posição = lista única = O(n).** O O(1) da tabela hash depende de uma boa função de hash.

---

## Questão 5 · ✅ Acertou

O analista Leandro escreveu a classe a seguir, em Java, para o sistema e-PROCESSO, e testou o seu uso em um HashSet:

```java
class Processo {
    String numero;

    Processo(String numero) { this.numero = numero; }

    @Override
    public boolean equals(Object o) {
        return o instanceof Processo p && numero.equals(p.numero);
    }
    // hashCode() não foi sobrescrito
}

Set<Processo> s = new HashSet<>();
s.add(new Processo("0801234-56.2026.8.15.2001"));
s.add(new Processo("0801234-56.2026.8.15.2001"));
System.out.println(s.size());
```

O valor impresso e a sua causa são:

(A) 1, pois equals() foi sobrescrito, e o HashSet usa apenas equals() para detectar elementos repetidos;

(B) 1, pois o HashSet compara os números de processo diretamente como String;

✅ **\(C) 2, pois objetos iguais pelo equals() precisam ter o mesmo hashCode(), e, sem sobrescrevê-lo, os dois objetos tendem a cair em posições diferentes e não são comparados;** ← sua resposta

(D) 2, pois o HashSet sempre permite elementos repetidos quando eles são objetos, e não tipos primitivos;

(E) 0, pois o código lança exceção ao inserir um objeto cuja classe não sobrescreve hashCode().

**Por quê:** o HashSet usa o **hashCode() primeiro** (escolhe a posição) e só depois o equals() (dentro da posição). Sem hashCode() sobrescrito, cada objeto tem o hash da sua identidade, e os dois "iguais" caem em posições diferentes. (A) é a pegadinha clássica ("basta o equals") · (D) HashSet não aceita repetido quando o contrato é cumprido · (E) não há exceção: o código compila e roda.

📌 **Sobrescreveu equals(), sobrescreva hashCode() com os mesmos campos.** Objetos iguais pelo equals() precisam ter o mesmo hashCode().

---

## Questão 6 · ✅ Acertou

A analista Natália precisa atender a duas demandas do sistema e-DISTRIBUI, escrito em Java:

1. localizar um processo pelo número exato, com milhões de consultas por dia;
2. listar, em ordem, os processos distribuídos entre duas datas informadas pelo usuário.

As estruturas mais adequadas para as demandas 1 e 2 são, respectivamente:

(A) árvore de busca balanceada e tabela hash;

(B) tabela hash e tabela hash, pois as duas consultas são O(1);

\(C) lista encadeada e tabela hash;

(D) pilha e árvore de busca balanceada;

✅ **(E) tabela hash e árvore de busca balanceada, como a TreeMap.** ← sua resposta

**Por quê:** chave exata, muitas vezes → hash (O(1) médio). "Em ordem" e "entre duas datas" (faixa) → árvore balanceada (O(log n), chaves ordenadas). (A) inverte as duas · (B) hash não tem ordem nem busca por faixa · \(C) e (D) lista e pilha buscam em O(n).

📌 **Chave exata = hash. Ordem ou faixa ("entre X e Y") = árvore balanceada (TreeMap).**

---

## Questão 7 · ❌ Errou

O analista Wagner escreveu o trecho a seguir, em Python, para guardar em cache a situação de um processo, usando como chave o número e o ano:

```python
cache = {}
chave = ["0801234", 2026]
cache[chave] = "concluso"
```

Ao executar o trecho, o interpretador:

(A) armazena o valor normalmente, pois qualquer objeto Python pode ser usado como chave de dicionário;

✅ **(B) lança TypeError, pois a lista é mutável e não pode ser chave de dicionário, e uma tupla resolveria o problema;**

❌ \(C) lança KeyError, pois a chave ainda não existia no dicionário no momento da atribuição; ← sua resposta

(D) armazena o valor, mas converte automaticamente a lista em string para usá-la como chave;

(E) lança TypeError, pois as chaves de dicionário precisam ser strings, e uma tupla também falharia.

**Onde você se confundiu:** dois pontos.
1. **KeyError só acontece na leitura** de uma chave que não existe (`cache["x"]` com o dicionário vazio). Na **atribuição** (`cache[chave] = ...`), a chave nova é criada: é assim que todo dicionário é preenchido.
2. O problema real é o **tipo da chave**: lista é mutável, não tem hash estável, e o Python recusa com `TypeError: unhashable type: 'list'`. A correção é `chave = ("0801234", 2026)` (tupla).

Vindo do JavaScript, a intuição engana: lá `obj[["0801234", 2026]] = ...` funciona porque o objeto **converte a chave em string** ("0801234,2026"). A alternativa (D) descreve justamente o comportamento do JS, não o do Python.

**Por que as outras erram:** (A) só objetos imutáveis (hashable) servem de chave · (D) Python não converte, recusa · (E) chave pode ser int, tupla, frozenset etc., não só string; e a tupla funciona.

📌 **Python: chave de dict/set precisa ser imutável.** Lista, dict e set → `TypeError: unhashable type`. Chave composta = **tupla**. **KeyError = ler chave que não existe**; atribuir nunca dá KeyError.

---

## Questão 8 · ✅ Acertou

O sistema e-INTIMA usa uma tabela hash com endereçamento aberto e sondagem linear. Para remover uma chave, o analista Diego simplesmente marcou a posição como vazia. A partir daí, buscas por algumas chaves que continuavam na tabela passaram a informar que elas não existiam.

A explicação correta para o problema é que:

(A) a sondagem linear não permite remoção, e a tabela precisa ser recriada a cada exclusão;

(B) a função de hash mudou após a remoção, pois depende da quantidade de chaves armazenadas;

\(C) com a posição esvaziada, o fator de carga ficou acima de 1, e a tabela deixou de funcionar;

✅ **(D) a busca para ao encontrar uma posição vazia, e, ao esvaziar a posição, chaves deslocadas para depois dela ficam inalcançáveis, por isso se usa uma marca de "removido";** ← sua resposta

(E) a tabela passou a usar encadeamento separado após a remoção, e as listas das posições ficaram vazias.

**Por quê:** na sondagem, a busca anda casa por casa e **para na primeira vazia**. Esvaziar uma casa no meio de uma sequência "corta o caminho" até as chaves que foram empurradas para depois dela. (A) remoção é possível, com lápide · (B) a função de hash não depende da quantidade de chaves · \(C) remover **diminui** o α · (E) o tratamento de colisão não muda sozinho.

📌 **Endereçamento aberto: remover = marcar "removido" (lápide), nunca esvaziar.**

---

## Para o caderno de erros

| Assunto | Por que errei | Regra certa |
|---|---|---|
| Encadeamento (Q1) | Desenhei a lista certa (17 → 10 → 24), mas circulei a alternativa com os mesmos números em ordem crescente | Inserção no fim = ordem de chegada. Com os mesmos elementos em duas alternativas, comparar posição a posição com o rascunho |
| Python, chave de dict (Q7) | Achei que atribuir chave nova dava KeyError; não lembrei que lista não pode ser chave | Lista é mutável → `TypeError: unhashable type`; usar tupla. KeyError só na leitura de chave ausente |
| Sondagem (Q2, dúvida) | Fiquei entre 4 e 3 posições examinadas | "Contando a posição inicial" = conta a casa de partida, as ocupadas e a livre onde a chave ficou |

---

## O que estudar agora

- **Hash sai da fila** (teoria de 11/11 + revisão de hoje + bloco corrigido, 6/8). Fica como ponto fraco só: **chave mutável no Python (TypeError × KeyError)** e **conferir a ordem da lista** contra o rascunho.
- **Bloco 2 · 20h (hoje):** 🔴 teoria do H, parte 1 (já enviada no chat) + as 3 questões de fixação.
- **Revisão · 22:40:** refazer a Q1 e a Q7 sem olhar (desenhar a tabela da Q1 de novo e escrever a linha que dá TypeError) + regras 📌 de hoje + Anki.
- **Próximo de Específicas pela fila:** 🔴 **POO** → SOLID → GoF (Semana 3), depois a Semana 4 (relacional e SQL).
- **Nesta semana:** Simulado 03 + Discursiva 02 (já montados, gabarito fechado).
