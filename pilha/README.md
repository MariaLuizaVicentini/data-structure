# Estrutura de Dados - Pilha (Stack)

## 1. O que é uma pilha?

Uma **pilha (Stack)** é uma estrutura de dados que organiza elementos de maneira que a inserção e a remoção aconteçam sempre pelo mesmo lado: o **topo**.

Podemos imaginar uma pilha de pratos:

- Colocamos um prato em cima dos outros.
- Para retirar um prato, começamos pelo que está no topo.
- Não retiramos diretamente um prato que está no meio da pilha.

Exemplo:

```text
       TOPO
     ┌───────┐
     │   C   │ ← Último a entrar
     ├───────┤
     │   B   │
     ├───────┤
     │   A   │ ← Primeiro a entrar
     └───────┘
```

Se removermos um elemento, será sempre o C.

## 2. Como funciona o LIFO?

LIFO significa:

- **L** - Last (último)
- **I** - In (a entrar)
- **F** - First (primeiro)
- **O** - Out (a sair)

Em português:

**Último a entrar, primeiro a sair.**

Imagine que inserimos três elementos:

```text
push(A)
push(B)
push(C)
```

Nossa pilha ficará assim:

```text
    ┌───┐
    │ C │
    ├───┤
    │ B │
    ├───┤
    │ A │
    └───┘
```

Se começarmos a remover:

```text
pop() → C
pop() → B
pop() → A
```

A ordem de saída é inversa à ordem de entrada.

### LIFO x FIFO

Também existe o conceito FIFO (First In, First Out), que representa outra estrutura de dados: a fila.

| Estrutura | Funcionamento |
|---|---|
| Pilha (LIFO) | Último a entrar, primeiro a sair. |
| Fila (FIFO) | Primeiro a entrar, primeiro a sair. |

## 3. Operações principais de uma pilha

| Operação | O que faz |
|---|---|
| Push | Insere um elemento no topo. |
| Pop | Remove o elemento do topo. |
| Peek / Top | Consulta o elemento do topo sem removê-lo. |
| IsEmpty | Verifica se a pilha está vazia. |
| IsFull | Verifica se a pilha está cheia. |

### Sobre a capacidade da pilha

Uma pilha não precisa necessariamente ter uma capacidade fixa.

Isso depende de como ela foi implementada:

- **Array de tamanho fixo:** possui um limite de elementos. Precisamos verificar se está cheia antes de inserir.
- **Array dinâmico:** pode aumentar sua capacidade conforme necessário, respeitando os limites de memória.

Portanto, verificar se a pilha está cheia é uma preocupação principalmente das implementações com capacidade limitada.

## 4. Exemplo prático: histórico do navegador

O histórico de navegação é um exemplo de aplicação do conceito de pilha.

Imagine que acessamos os seguintes sites:

```text
Site Portifólio → Canal YT → Instagram → Twitter → Facebook
```

Cada URL acessada pode ser considerado uma nova posição no histórico de navegação que por sua vez é uma pilha.

Agora imagine que estamos no Facebook e clicamos em voltar.

O navegador precisa:

1. Retirar o Facebook da navegação atual e colocá-lo na pilha de avançar.
2. Voltar para o Twitter.

Visualmente, temos duas pilhas:

### Histórico de voltar

```text
    ┌───────────┐
    │ Instagram │
    ├───────────┤
    │ Canal     │
    ├───────────┤
    │ Site      │
    └───────────┘
```

### Histórico de avançar

```text
    ┌───────────┐
    │ Facebook  │
    └───────────┘
```

### Página atual

```text
    ┌───────────┐
    │ Twitter   │
    └───────────┘
```

Se clicarmos em voltar novamente, o Twitter também irá para a pilha de avançar.

Se clicarmos em avançar, o Facebook será recuperado.

**Observação:** se voltarmos no histórico e acessarmos um site completamente novo, o navegador normalmente limpa o histórico de avançar, pois um novo caminho de navegação foi criado.

---

## 5. Resumo para revisão rápida

- Pilha é uma estrutura de dados.
- A inserção acontece sempre no topo.
- A remoção acontece sempre no topo.
- LIFO significa último a entrar, primeiro a sair.
- Push insere um elemento.
- Pop remove um elemento.
- Peek consulta o topo sem remover.
- Uma pilha pode ter capacidade fixa ou dinâmica.
- O histórico de navegação é um exemplo prático de utilização desse conceito.