# Revisão do T1 a partir do feedback

## Fontes e preservação


Bases comparadas:



## Diagnóstico e plano executado

| Item | Comparação e correção |
|---|---|
| Representação | Na dupla, Marco 2 descreve ArrayList, mas a Main usa Bag/Graph. No RPG isso já estava alinhado; acrescentamos leitura vinculada ao código, seis passos de construção e validação. |
| DFS | O RPG já tinha árvore, tempos e predecessores na ordem real da Bag. Acrescentamos todos os estados branco/cinza/preto, pilha, retornos, pseudocódigo e conferência dos intervalos. |
| BFS | Na dupla, Marco 4 usa a ligação 2–6 e classes externas, divergindo da instância original e da Main. O RPG já preserva 3–6, pred[6]=3 e classes internas. Mantivemos e completamos a ligação com o código, desempates, infinito, testes e submissão. |
| Caminhos | A dupla contém `scr`; o RPG já contém `src`. O README do RPG ainda chamava a pasta de T1-RPG e dizia apenas “a partir da raiz”. Corrigimos para clone do RPG, `cd RPG/T1`, comandos e estrutura atuais. |
| Reprodutibilidade | Os dez casos são idênticos nos dois repositórios. Preservamos o arquivo e acrescentamos executor dos 10 casos, 3 limites e 100 grafos diferenciais conforme a geração já documentada. |
| Referência e adaptações | Mantidas Graph/Bag/Queue e BFS multi-origem do algs4, com as justificativas de integração, infinito, omissão de caminhos e desempate. |

O feedback registra ausência de apresentação dos Marcos 2 e 4. Documentar agora atende à orientação de registro; não comprova apresentação passada nem altera automaticamente a avaliação.

## Identidade das implementações e das evidências

Nas duas bases, Main.java tem o mesmo objeto Git `1b1c7ff71497a0caff3f88c26189b3540e0d5bcc`: as estruturas Bag/Graph/Queue são internas e a leitura usa BufferedReader/StringTokenizer. A captura 20374292 mostra esses mesmos imports, mas não todo o código.



## Validação reproduzível

Dentro de `RPG/T1`, executar:

```sh
python3 testes/verificar.py
```

Requisitos: Python 3 e JDK 8 ou superior. O executor não usa pacotes Python externos. A Main é compilada com alvo Java 8 em pasta temporária, removida automaticamente. O resultado desta revisão está em [resultado.txt](../testes/resultado.txt). São 113 casos: 10 entradas preservadas, 3 limites determinísticos e 100 grafos com semente 20260908 comparados com Floyd–Warshall. Isso não é uma nova submissão ao Kattis e não substitui a prova de correção do Marco 4.

A conferência dos rastreamentos verificou as adjacências, predecessores, tempos da DFS e níveis da BFS na instância original com aresta 3–6. A solução Java não registra esses rastreamentos; eles são instrumentos didáticos separados.


1. **Problema e modelo (45 s):** diferenciar a menor distância de cada filme até S da escolha do maior HI; mostrar 3–6 e as origens 0 e 5.
2. **Representação (50 s):** abrir Graph.addEdge e Bag.add; explicar duas entradas por relação, ordem inversa de inserção e soma dos graus 12.
3. **DFS (60 s):** mostrar a pilha chegando a 6, o retorno a 3 e a descoberta de 4; explicar d[6]=5, f[6]=6 e por que profundidade não é HI.
4. **BFS e adaptação (80 s):** começar com fila [0,5], retirar 4 e descobrir 3; mostrar que a Main omite edgeTo e por que basta distTo para selecionar o ID.
5. **Validação e conclusão (55 s):** demonstrar empate e infinito, justificar O(V+E), executar os testes e distinguir as duas submissões.

Total previsto: 4min50s. É um roteiro para ensaio, não comprovação de ensaio realizado.

Perguntas para praticar: por que marcar antes de enfileirar? Por que o laço aninhado não custa O(VE)? O que acontece com um isolado? Por que `>` e não `>=`? Qual adaptação é do grupo e qual já existe no algs4? As respostas estão nos Marcos 2–4 e devem ser demonstradas na Main.

## Itens que dependem de ação humana

- Ensaiar e explicar os marcos, especialmente os procedimentos de DFS e BFS solicitados pelo professor.
- Encaminhar ao professor o link do T1 corrigido e solicitar a análise conforme as regras da disciplina.
- O PDF da apresentação foi preservado; sua referência à 20374292 permanece como registro anterior. Na reapresentação, explicitar a distinção documentada ou atualizar os slides a partir do arquivo editável.
