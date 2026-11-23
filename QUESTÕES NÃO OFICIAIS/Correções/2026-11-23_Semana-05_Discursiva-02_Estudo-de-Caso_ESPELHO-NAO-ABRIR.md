---
tipo: correcao
fonte: autoral
disciplina: ["Discursiva", "APF, SAFe e Testes"]
assunto: "Espelho da Discursiva 02 · testes de software (NÃO ABRIR antes de escrever)"
semana: 5
data: 2026-11-23
---

# Espelho · Discursiva 02 · NÃO ABRIR antes de escrever

> ⚠️ **Espelho autoral, fechado antes da prova**, no padrão dos espelhos FGV de estudo de caso. Métrica combinada em 04/11: ~37 pontos de conteúdo + 3 de abordagem geral, com o filtro de nota zero do item 10.7.3. A nota é sempre **estimativa**: o edital não detalha os critérios.

Enunciado: [[2026-11-23_Semana-05_Discursiva-02_Estudo-de-Caso]]

## Quadro de pontos

| Item | Pontos |
|---|---|
| A) Análise crítica e três problemas | 10 |
| B) Partição de equivalência e valor-limite | 9 |
| C) Pirâmide de testes aplicada | 9 |
| D) TDD e integração contínua | 9 |
| Abordagem geral (língua, coesão, uso do caso) | 3 |
| **Total** | **40** (mínimo 24) |

## A) Análise crítica e três problemas (10 pontos)

**Máximo de 3 problemas pontuados, 3 pontos cada** (1,5 pelo problema identificado no caso + 1,5 pelo tipo/nível de teste ligado a ele). Qualquer três destes:

1. **Testes só manuais, pela interface e no fim do ciclo** → faltam **testes unitários** (e o teste acontece tarde, quando o defeito custa mais: *shift-left*).
2. **A falha das suspensões voltou** depois de corrigida → falta **teste de regressão** (automatizado).
3. **Falhas com o serviço de feriados da Corregedoria** percebidas só pelos usuários → falta **teste de integração** (com a interface/serviço externo; pode citar *stubs*/*mocks* ou teste de contrato).
4. **Roteiro só com valores "comuns" (5 e 15 dias)** → faltam **técnicas de projeto de casos de teste** (caixa-preta: valor-limite e partição de equivalência).
5. **"Compila e a tela abre = pronto"** → confunde compilação com **verificação e validação**; falta critério de pronto com testes; teste não é responsabilidade só dos usuários (pode citar **teste de aceitação** feito pelos servidores como etapa própria, não único).

**+1 ponto de análise crítica:** ligar os problemas ao impacto no caso (prazo processual calculado errado = risco para as partes, perda de prazo, reclamações na ouvidoria; defeitos achados em produção pelos usuários finais).

## B) Partição de equivalência e valor-limite (9 pontos)

| Conteúdo esperado | Pontos |
|---|---|
| **Classes:** válida 1 ≤ prazo ≤ 30; inválidas **prazo < 1** (0 ou negativo) e **prazo > 30** | 3 (1 por classe) |
| **Valores-limite:** **0 e 1** (limite inferior) e **30 e 31** (limite superior); aceitar também 2 e 29 | 3 (1,5 por par de fronteira; só "1 e 30" = 1,5) |
| **Relação com a falha:** o prazo de **30 dias recusado** é defeito típico de fronteira (comparação `< 30` no lugar de `<= 30`), que o roteiro com 5 e 15 não pegaria | 2 |
| Ideia de que os defeitos se concentram nas fronteiras e de que um valor por classe representa a classe inteira | 1 |

Também vale (sem somar além de 9): citar como limite o termo final que cai em feriado (prazo de 1 dia), tratando "dia útil × feriado" como outra partição.

## C) Pirâmide de testes aplicada (9 pontos)

| Conteúdo esperado | Pontos |
|---|---|
| **Conceito:** base larga de **unitários** (rápidos, baratos, isolados), meio de **integração**, topo estreito de **ponta a ponta/interface** (lentos, caros, frágeis) | 3 |
| Diagnóstico: o PrazoJud hoje tem a pirâmide **invertida** ("casquinha de sorvete"): tudo manual pela interface | 1 |
| **Unitários** nas regras de cálculo: contagem de dias úteis, feriados, suspensões e limites de 1 a 30 | 2 |
| **Integração** com o serviço de feriados da Corregedoria e com o banco (com *stub*/*mock* ou teste de contrato) | 2 |
| **Poucos ponta a ponta** nos fluxos críticos; servidores da área judiciária na **aceitação**/exploratório | 1 |

## D) TDD e integração contínua (9 pontos)

| Conteúdo esperado | Pontos |
|---|---|
| **Ciclo do TDD:** escrever um teste que **falha** (vermelho) → código **mínimo** para passar (verde) → **refatorar** mantendo os testes verdes | 3 |
| O teste vem **antes** do código; guia o design e deixa a regra documentada em teste | 1 |
| **CI:** a cada *commit*/*merge*, o pipeline compila e roda a suíte automaticamente; teste falhando **quebra o build** e impede a publicação | 2 |
| **Reincidência das suspensões:** o defeito corrigido vira **caso de teste automatizado permanente** (regressão); se a mudança nos feriados quebrar as suspensões, o pipeline acusa **antes da produção** | 2 |
| Rebate o "teste atrasa a entrega": custo menor do defeito encontrado cedo, menos retrabalho | 1 |

## Abordagem geral (3 pontos)

- 1: norma-padrão (concordância, regência, pontuação).
- 1: texto dissertativo coeso, sem tópicos, com introdução e fechamento.
- 1: fala do **caso** (PrazoJud, Corregedoria, ouvidoria, prazos), não só da teoria.

## Nota zero (10.7.3, conferir antes)

As 8 hipóteses da 2ª retificação: sem texto · tema diverso · fora do padrão de estudo de caso (10.7.1) · ilegível, em desenhos, números, versos, espaçamento excessivo, códigos ou outro idioma · caneta que não seja azul ou preta · cópia ou plágio · marca que identifique o candidato · conteúdo técnico plenamente incorreto.

## Termos que a banca procuraria

teste unitário · teste de integração · teste de regressão · teste de aceitação · caixa-preta · partição/classe de equivalência · valor-limite · pirâmide de testes · TDD (vermelho–verde–refatorar) · integração contínua · pipeline · automação · *stub*/*mock* · *shift-left* · verificação × validação.
