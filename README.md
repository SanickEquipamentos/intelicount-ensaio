# Sanick InteliCount — Ensaio de intervalo entre sementes

Página web da Sanick Equipamentos de Precisão para ensaios de contagem e de intervalo entre sementes com o sensor **InteliCount IS56** (furo Ø56 mm) e o módulo **MP2026**.

> **Situação atual: prévia com simulador.** Os dados são gerados no próprio navegador. Ainda não há leitura do equipamento.

## O que a página faz

- Contagem em tempo real e estatística do intervalo entre sementes: média, desvio padrão, CV, mínimo e máximo
- Índices de distribuição da **ISO 7256-1**, calculados sobre o intervalo de referência X_ref = 1 / taxa:
  - **Múltiplos:** intervalo ≤ 0,5 · X_ref
  - **Falhas:** intervalo > 1,5 · X_ref
  - **Aceitáveis:** o que fica entre os dois limites
  - **Precisão:** CV dos intervalos aceitáveis
- Histograma com eixo em × X_ref ou em ms, sequência dos últimos 300 intervalos e tabela de ensaios concluídos
- Identificação de cada ensaio (semente, lote, dosador, operador, observações)
- Ensaios salvos no próprio computador (armazenamento do navegador), com download de cada um em **CSV** (separador `;`, pronto para o Excel; cabeçalho com a identificação e o resumo)

## Como usar

Abra a página no computador pelo **Chrome, Edge ou Opera** (o Firefox 151+ também tem a interface serial, ainda não testada). A versão atual fica em [`v1/`](v1/).

## Arquitetura prevista

```
IS56 (dsPIC) --UART, Sensor2026 ASCII--> MP2026 (StampS3) <--RS485 / COM2026--> adaptador RS485-USB --> navegador (Web Serial)
```

- O sensor marca o tempo de cada semente. O MP2026 guarda os intervalos num buffer circular, e a página consulta esse buffer periodicamente (polling).
- Toda a estatística é calculada no navegador. Nenhum dado do cliente é enviado a servidores.
- Cada versão do protocolo tem um caminho próprio (`v1/`, `v2/`…), para que uma atualização não quebre os equipamentos em uso.

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Redireciona para a versão atual |
| `v1/index.html` | Página: HTML, CSS e JavaScript em um único arquivo, sem dependências além das fontes |
| `.nojekyll` | Faz o GitHub Pages servir os arquivos como estão |

---
Sanick Equipamentos de Precisão · Chapecó (SC) · www.sanick.com.br
