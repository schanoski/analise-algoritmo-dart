# 🧠 Aula: Análise de Algoritmos com Dart/Flutter

## 🎯 Objetivos do estudo
- Entender o que é análise de algoritmos e por que é importante
- Aprender a medir eficiência temporal e espacial
- Compreender a notação Big-O com exemplos em Dart
- Aplicar conceitos de complexidade em algoritmos comuns

## 1. O que é Análise de Algoritmos
A análise de algoritmos estuda o desempenho de um algoritmo conforme o tamanho da entrada aumenta.  
Dois focos principais:  
- **Tempo de execução** — quanto tempo leva  
- **Uso de memória** — quanto espaço consome  

Ajuda a identificar gargalos e escolher soluções mais eficientes.

## 2. Eficiência e Complexidade
Um mesmo problema pode ter soluções muito diferentes em desempenho.  
> Em Flutter, isso influencia a fluidez da interface, o uso de CPU e a duração da bateria  

Exemplo:  
- Um `ListView.builder` (carrega sob demanda) é mais eficiente que um `Column` com milhares de widgets carregados de uma vez

## 3. Tipos de Análise

| Tipo | Descrição |
|------|-----------|
| Pior caso (Worst Case) | Situação mais lenta possível |
| Melhor caso (Best Case) | Situação mais rápida |
| Caso médio (Average Case) | Tempo médio esperado |

Normalmente consideramos o **pior caso** para garantir um limite de desempenho

## 4. Notação Big-O
A notação Big-O mostra como o tempo de execução cresce com o tamanho da entrada `n`

| Notação | Tipo | Exemplo |
|----------|------|---------|
| O(1)     | Constante | Acesso direto a um item |
| O(log n) | Logarítmica | Busca binária |
| O(n)     | Linear | Percorrer lista |
| O(n log n) | Linearítmica | Merge Sort |
| O(n²)    | Quadrática | Duplo loop |

## 5. Exemplos em Dart

```dart
// Exemplo 1 — O(1): Constante
int getFirst(List<int> numbers) {
  return numbers.first;
}

// Exemplo 2 — O(n): Linear
int sum(List<int> numbers) {
  int total = 0;
  for (final n in numbers) {
    total += n;
  }
  return total;
}

// Exemplo 3 — O(n²): Quadrática
void printPairs(List<int> numbers) {
  for (final a in numbers) {
    for (final b in numbers) {
      print('($a, $b)');
    }
  }
}
```

**Explicações:**
- `getFirst` é O(1) — tempo constante, independe do tamanho da lista
- `sum` é O(n) — tempo cresce proporcionalmente ao tamanho da lista
- `printPairs` é O(n²) — crescimento quadrático, lento para listas grandes

## 6. Recursão: Conceito e Cuidado

```dart
// Exemplo de recursão simples
int factorial(int n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}
```

A recursão ocorre quando uma função chama a si mesma para resolver um problema menor.

**Cuidados:**
- Pode desperdiçar processamento (repetição desnecessária)
- Pode consumir muita memória (pilha de chamadas)

### 6.1. Análise Detalhada: Fatorial e Fibonacci

#### 📊 Fatorial

**Implementação Recursiva:**
```dart
int factorial(int n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}
```
- **Complexidade de Tempo: O(n)** - faz `n` chamadas recursivas
- **Complexidade de Espaço: O(n)** - pilha de chamadas com `n` níveis

**Implementação Iterativa:**
```dart
int factorialIterative(int n) {
  int result = 1;
  for (int i = 2; i <= n; i++) {
    result *= i;
  }
  return result;
}
```
- **Complexidade de Tempo: O(n)** - loop de 1 até n
- **Complexidade de Espaço: O(1)** - usa apenas variáveis

#### 📊 Fibonacci

**Implementação Recursiva Ingênua:**
```dart
int fibonacci(int n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}
```
- **Complexidade de Tempo: O(2^n)** - ⚠️ MUITO LENTA! Cada chamada gera 2 novas chamadas
- **Complexidade de Espaço: O(n)** - profundidade da recursão

**Implementação Iterativa:**
```dart
int fibonacciIterative(int n) {
  if (n <= 1) return n;
  int a = 0, b = 1;
  for (int i = 2; i <= n; i++) {
    int temp = a + b;
    a = b;
    b = temp;
  }
  return b;
}
```
- **Complexidade de Tempo: O(n)** - muito melhor!
- **Complexidade de Espaço: O(1)** - usa apenas 3 variáveis

**Implementação com Memoização (Recursão + Cache):**
```dart
Map<int, int> cache = {};

int fibonacciMemo(int n) {
  if (n <= 1) return n;
  if (cache.containsKey(n)) return cache[n]!;
  
  cache[n] = fibonacciMemo(n - 1) + fibonacciMemo(n - 2);
  return cache[n]!;
}
```
- **Complexidade de Tempo: O(n)** - cada valor calculado apenas 1 vez
- **Complexidade de Espaço: O(n)** - armazena n valores no cache

#### 🎯 Comparação de Desempenho

| Algoritmo | Implementação | Tempo | Espaço |
|-----------|---------------|-------|--------|
| **Fatorial** | Recursiva | O(n) | O(n) |
| **Fatorial** | Iterativa | O(n) | O(1) ✅ |
| **Fibonacci** | Recursiva Ingênua | **O(2^n)** ⚠️ | O(n) |
| **Fibonacci** | Iterativa | O(n) ✅ | O(1) |
| **Fibonacci** | Memoização | O(n) ✅ | O(n) |

> **Conclusão:** A Fibonacci recursiva ingênua é um exemplo clássico de algoritmo ineficiente - para `n=40` já demora vários segundos! A versão iterativa ou com memoização é MUITO mais rápida.

