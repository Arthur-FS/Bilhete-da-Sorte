# Bilhete da Sorte — Demonstração

Página simples que gera um número da sorte localmente, no navegador.

> ⚠️ **Demonstração — sem pagamento, sem cadastro e sem coleta de dados.** Nenhum dado sai do navegador e nada é salvo em servidor ou banco de dados.

## Como funciona

Abra o arquivo `index.html` no navegador (ou sirva a pasta com qualquer servidor estático) e clique em **"Gerar meu número"**. O número é gerado com `Math.random()` em JavaScript, apenas na página.

## Tecnologias

- HTML, CSS e JavaScript puro
- Sem backend, sem banco de dados, sem bibliotecas externas

## Histórico

A primeira versão deste projeto usava Firebase e pedia CPF — isso foi removido por segurança e privacidade: coletar CPF em uma página pública, sem pagamento real e com chave exposta no código, era um risco para os usuários. Se um dia o projeto voltar a ter backend, a configuração deve vir de variável de ambiente e nunca ser commitada no repositório.

## Autor

Arthur Felipe da Silva Santos — https://github.com/Arthur-FS
