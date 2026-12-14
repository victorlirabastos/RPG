# Horror List

Solução em Java para [Horror List no Kattis](https://open.kattis.com/problems/horror). A busca em largura parte de vários vértices ao mesmo tempo e calcula a menor distância de cada filme ao conjunto inicial. O desempate usa o menor identificador.

A partir desta pasta, compile e execute com um JDK 8 ou superior.

```sh
javac -d /tmp/horror-list src/Main.java
java -cp /tmp/horror-list Main < entrada.txt
```

Execute `python3 testes/verificar.py` para reproduzir a validação dos [casos documentados](dados/casos-de-teste.txt), dos limites e de 100 grafos comparados com Floyd–Warshall.

A estrutura de busca segue a referência [algs4](https://algs4.cs.princeton.edu/41graph/).
