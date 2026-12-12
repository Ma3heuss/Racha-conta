# Racha-Conta

Projeto desenvolvido em JavaScript para dividir a conta de um restaurante entre as pessoas da mesa, incluindo o cálculo da gorjeta e a distribuição dos valores sem perder nenhum centavo.

## Como rodar

Instale as dependências:

```bash
npm install
```

Execute o projeto:

```bash
npm run racha
```

## Como rodar na web

Execute o comando:

```bash
npx serve .
```

Depois, acesse no navegador:

http://localhost:3000/web/

## O que o projeto faz

- Calcula o subtotal da conta.
- Calcula a gorjeta de acordo com a porcentagem escolhida.
- Divide o valor total entre as pessoas.
- Distribui os centavos restantes sem perder nenhum valor.
- Gera um recibo com os valores da conta.
- Exibe os itens consumidos no restaurante.

## Testes

Para executar os testes automatizados, utilize:

```bash
npm test
```

Os testes verificam o funcionamento dos cálculos, da divisão da conta e da geração do recibo.

## Interface do projeto

![Interface do Racha-Conta](docs/interface.png)