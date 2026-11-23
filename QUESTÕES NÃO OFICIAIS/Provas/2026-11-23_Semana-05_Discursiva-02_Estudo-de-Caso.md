---
tipo: bloco
fonte: autoral
disciplina: ["Discursiva", "APF, SAFe e Testes"]
assunto: "Discursiva 02 · estudo de caso sobre testes de software (abrir só na hora do simulado)"
semana: 5
data: 2026-11-23
status: pendente
---

# Discursiva 02 · Estudo de caso

> ⚠️ **Questão autoral no estilo FGV, não oficial.** Formato do TJPB 2026 (2ª retificação, itens 10.7 a 10.7.3): 1 estudo de caso, até 30 linhas, 40 pontos, mínimo de 24.
>
> **Abrir só na hora da discursiva do Simulado 03.** Responder à mão, com caneta azul ou preta, em texto corrido, sem assinar. Tempo sugerido: 1h a 1h15 (lista de entregas por item + rascunho + texto definitivo).

---

## Questão discursiva

O Tribunal de Justiça de um estado brasileiro mantém o **PrazoJud**, sistema que calcula automaticamente o termo final dos prazos processuais a partir da data da intimação, contando apenas dias úteis e desconsiderando os feriados e os períodos de suspensão cadastrados pela Corregedoria. A regra de negócio vigente admite prazos **de 1 a 30 dias úteis**; valores fora dessa faixa devem ser rejeitados pelo sistema.

A equipe de desenvolvimento, formada por cinco programadores, publica uma nova versão a cada duas semanas. Os testes são feitos apenas por dois servidores da área judiciária, de forma manual e pela interface gráfica, nos dois últimos dias antes de cada publicação, seguindo um roteiro que verifica principalmente prazos "comuns", como 5 e 15 dias. Não há testes automatizados no projeto: os programadores afirmam que "escrever teste atrasa a entrega" e que "se o sistema compila e a tela abre, está pronto".

Nos últimos três meses, foram registradas ocorrências graves em produção: um prazo de 30 dias foi recusado como inválido; um prazo de 1 dia cujo termo coincidia com um feriado estadual foi calculado para o próprio feriado; e a correção de um defeito no cadastro de feriados fez voltar a falhar o cálculo das suspensões, que já havia sido corrigido em uma versão anterior. Além disso, falhas na comunicação com o serviço de feriados mantido pela Corregedoria só foram percebidas quando advogados reclamaram na ouvidoria.

Com base no cenário apresentado e nos conhecimentos de qualidade e testes de software, elabore um texto dissertativo abordando os itens a seguir.

A) Analise criticamente o contexto e identifique **três** problemas na estratégia de testes adotada, relacionando cada um a um tipo ou nível de teste que deixou de ser realizado.

B) Aplique as técnicas de **particionamento de equivalência** e de **análise de valor-limite** à regra "prazo de 1 a 30 dias úteis", indicando as classes válidas e inválidas e os valores que deveriam ser testados, e relacione essas técnicas a uma das falhas relatadas.

C) Explique o conceito de **pirâmide de testes** e proponha, para o PrazoJud, a distribuição dos testes entre os níveis unitário, de integração e ponta a ponta, justificando a proposta.

D) Proponha a adoção do **TDD** e da execução automática dos testes no pipeline de **integração contínua**, descrevendo o ciclo do TDD e explicando como essas práticas evitariam a reincidência da falha no cálculo das suspensões.

---

## Minhas respostas

| Item | Entregue? |
|---|---|
| Foto do texto definitivo salva em `discursivas/` | |
| Horário de início e fim | |
| Linhas usadas (máx. 30) | |
