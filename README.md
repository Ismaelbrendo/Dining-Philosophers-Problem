# Dining Philosophers Problem

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

Um projeto educacional implementando diferentes soluções para o clássico problema de sincronização e concorrência conhecido como **Problema dos Filósofos Jantando** (Dining Philosophers Problem).

## 📖 Sobre o Problema

O Problema dos Filósofos Jantando é um problema clássico de ciência da computação proposto por Edsger Dijkstra em 1965, usado para ilustrar desafios de sincronização em sistemas concorrentes e técnicas para resolvê-los.

### O Cenário

Cinco filósofos estão sentados ao redor de uma mesa circular. Entre cada par de filósofos há um garfo (totalizando 5 garfos). Cada filósofo alterna entre dois estados:
- **Pensando**: não precisa de garfos
- **Comendo**: precisa de DOIS garfos (o da esquerda e o da direita)

### O Problema

Os filósofos precisam de dois garfos para comer, mas há apenas um garfo entre cada par de filósofos. Se todos pegarem o garfo à sua direita simultaneamente, ninguém conseguirá pegar o segundo garfo, resultando em um **deadlock** (impasse).

### Desafios de Sincronização

1. **Deadlock**: Todos os filósofos pegam um garfo e ficam esperando indefinidamente pelo segundo
2. **Starvation**: Um filósofo nunca consegue pegar ambos os garfos
3. **Concorrência**: Garantir acesso seguro aos recursos compartilhados (garfos)
4. **Eficiência**: Maximizar o número de filósofos que podem comer simultaneamente

## 🛠️ Soluções Implementadas

Este projeto implementa diversas abordagens para resolver o problema:

### 1. Garçom (Arbitrator/Mutex)

**Conceito**: Um garçom (arbitrator) controla o acesso aos garfos, garantindo que apenas 4 filósofos possam tentar pegar garfos simultaneamente.

**Como funciona**:
- Um semáforo global limita quantos filósofos podem tentar pegar garfos ao mesmo tempo
- Antes de tentar pegar os garfos, o filósofo deve "pedir permissão" ao garçom
- Isso garante que pelo menos um filósofo sempre poderá comer

**Vantagens**:
- Previne deadlock completamente
- Implementação simples e intuitiva
- Fácil de entender e manter

**Desvantagens**:
- Pode reduzir o paralelismo (apenas 4 filósofos competem por recursos)
- Introduz um ponto central de sincronização

### 2. Hierarquia de Recursos (Resource Ordering)

**Conceito**: Numera-se os garfos de 0 a 4 e cada filósofo sempre pega o garfo de menor número primeiro.

**Como funciona**:
- Cada garfo recebe um número único
- Filósofos sempre pegam o garfo com número menor primeiro, depois o de número maior
- Isso quebra a simetria circular que causa o deadlock

**Exemplo**:
```
Filósofo 0: pega garfo 0, depois garfo 1
Filósofo 1: pega garfo 1, depois garfo 2
Filósofo 2: pega garfo 2, depois garfo 3
Filósofo 3: pega garfo 3, depois garfo 4
Filósofo 4: pega garfo 0, depois garfo 4 (ordem diferente!)
```

**Vantagens**:
- Previne deadlock matematicamente
- Não requer arbitrator central
- Máximo paralelismo possível

**Desvantagens**:
- Assimetria na lógica (um filósofo pega em ordem diferente)
- Requer conhecimento global da numeração

### 3. Chandy/Misra Solution (em desenvolvimento)

**Conceito**: Usa garfos "sujos" e "limpos" com um sistema de requisição por mensagens.

**Como funciona**:
- Garfos iniciam como "sujos"
- Filósofos com garfos sujos devem enviá-los quando requisitados
- Ao usar um garfo, ele se torna sujo
- Ao enviar um garfo, ele é limpo

**Vantagens**:
- Totalmente distribuído
- Sem deadlock ou starvation
- Aplicável a grafos arbitrários (não apenas circular)

## 🚀 Como Executar

### Pré-requisitos

- Java JDK 11 ou superior
- Maven (opcional, para gerenciamento de dependências)

### Compilação

```bash
javac -d bin src/**/*.java
```

### Execução

```bash
# Solução com Garçom
java -cp bin DiningPhilosophersWaiter

# Solução com Hierarquia de Recursos
java -cp bin DiningPhilosophersOrdering

# Outras soluções...
```

## 📁 Estrutura do Projeto

```
dining-philosophers/
├── src/
│   ├── waiter/              # Implementação com Garçom
│   ├── ordering/            # Implementação com Hierarquia
│   ├── chandy_misra/        # Implementação Chandy-Misra
│   └── common/              # Classes compartilhadas
├── README.md
└── LICENSE
```

## 📊 Análise de Desempenho

Cada solução será testada considerando:
- Taxa de throughput (quantas refeições por segundo)
- Tempo médio de espera por filósofo
- Equidade (distribuição de refeições entre filósofos)
- Uso de recursos (CPU, memória)

## 🎓 Conceitos Aprendidos

- Sincronização de threads
- Deadlock e suas prevenções
- Semáforos e Mutex
- Problemas de concorrência
- Algoritmos distribuídos
- Resource ordering

## 📚 Referências

- Dijkstra, E. W. (1965). "Cooperating Sequential Processes"
- Chandy, K. M., & Misra, J. (1984). "The Drinking Philosophers Problem"
- Tanenbaum, A. S. "Modern Operating Systems"

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

Projeto educacional desenvolvido para estudo de sistemas concorrentes e sincronização de processos.

---

⭐ Se este projeto foi útil para seus estudos, considere dar uma estrela!
