# Trabalho de Mutation Tests com Stryker

**Aluno(a):** Carine Cadorin  
**Disciplina:** Testes de Software

## Descrição

Este projeto utiliza a ferramenta **Stryker Mutator** para realizar testes de mutação sobre os testes unitários desenvolvidos anteriormente.

---

## Pré-requisitos

- Node.js
- NPM

Verificar versões instaladas:

```bash
node --version
npm --version
```

---

## Instalação das Dependências

Instalar as dependências do projeto:

```bash
npm install
```

Instalar o Stryker:

```bash
npm install --save-dev @stryker-mutator/core
npm install --save-dev @stryker-mutator/jest-runner
```

---

## Executar os Testes Unitários

```bash
npm test
```

---

## Executar os Testes de Mutação

```bash
npm run mutation
```

Ou diretamente:

```bash
npx stryker run
```

---

## Verificar a Versão do Stryker

```bash
npx stryker --version
```

---

## Relatório de Resultados

Após a execução dos testes de mutação, o Stryker gera automaticamente um relatório HTML.

Localização:

```text
reports/mutation/html/index.html
```

Abra o arquivo `index.html` em qualquer navegador para visualizar os resultados detalhados.

---

## Resultado Obtido

### Mutation Score Geral

```text
69.03%
```

### Resultado por Arquivo

| Arquivo | Mutation Score |
|----------|----------:|
| calculator.js | 100.00% |
| carro.js | 88.89% |
| cnh.js | 83.33% |
| contaBancaria.js | 86.86% |
| lista.js | 88.89% |
| pessoa.js | 87.50% |
| banco.js | 65.79% |
| userService.js | 57.14% |
| anagram.js | 0.00% |
| utilitarios.js | 0.00% |

---

## Conclusão

Os testes de mutação foram executados com sucesso utilizando o Stryker Mutator. O projeto alcançou uma pontuação geral de **69.03%**, indicando que a maior parte das mutações geradas foi detectada pelos testes unitários existentes.

---