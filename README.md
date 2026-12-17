# Desafio 03 · O Mistério do Festival Ilha do Som

O festival esgotou os ingressos, mas a operação dos bares e da praça de alimentação teve um prejuízo de cerca de 25%. Cruzamos as vendas por horário com os relatos do público para descobrir onde, quando e por que isso aconteceu, e propor um plano de ação para a diretoria.

## Squad

| Integrante | Trilha |
|---|---|
| Antônio José Lobato Nogueira | [Ciência de Dados ou Automação] |
| Lysia Catarina Silva Cunha | [Ciência de Dados ou Automação] |
| Carla Helaine Monteiro Vieira | [Ciência de Dados ou Automação] |
| Eduarda da Silva Serejo | [Ciência de Dados ou Automação] |
| Rita de Cássia de Jesus Pinheiro | [Ciência de Dados ou Automação] |

## Ferramenta usada

Python (pandas, matplotlib e seaborn).

**Planilha do squad:** [COLAR O LINK AQUI] (qualquer pessoa com o link: leitor)

## Estrutura do repositório

```
README.md
dados/
  vendas_original.csv     base de vendas como veio da produtora
  relatos.csv             aba Relatos exportada depois da automação
  vendas_tratada.csv      base de vendas depois da limpeza
analise/
  analise.ipynb           notebook executado, nas etapas do Passo 3
  requirements.txt        pandas, matplotlib e seaborn
imagens/
  mapa_vendas.png
  mapa_relatos.png
  bonus_correlacao.png
  bonus_relatos_categoria_x_faixa.png
  bonus_relatos_categoria_x_local.png
```

## Como fizemos

**1. Tratamento das vendas.** A base veio com 134 linhas e nomes escritos de formas diferentes. Padronizamos o setor (`bar central`, `Bar Principal` e `Praca de Alimentacao` viraram os nomes oficiais), a faixa horária (`20:00-22:00` virou `20h - 22h`) e o `estoque_zerado` (`SIM`/`NÃO` viraram `Sim`/`Não`). Só depois removemos as linhas repetidas, porque só então elas ficam idênticas: saíram 6, sobrando 128. O valor `R$ 1.239,64` virou o número `1239.64`. Os totais bateram com os números de conferência da planilha (R$ 225.993,47 e 339 transações recusadas).

**2. Preparação dos relatos.** Os 49 relatos do site, coletados na aba Relatos, ganharam a hora e a faixa horária a partir de `data_hora`. Separamos os relatos de problema (Fila, Estoque e Pagamento) dos 4 pontos de venda: são 39. Os relatos de Elogio e Outro, e os de locais sem venda (Entrada, Saída, palcos e Área Kids), ficam de fora da contagem de problemas.

**3. Cruzamento.** Uma tabela com uma linha por setor e faixa horária (16 linhas), com valor vendido, transações recusadas, relatos de problema, relatos de estoque, média de estrelas, venda da faixa anterior e variação.

**4. Mapas de calor.** Setor nas linhas e faixa horária nas colunas, um para vendas e outro para relatos de problema. O ponto crítico saiu de juntar os dois: entre as faixas em que a venda caiu, a que tem mais relatos de problema.

## Mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

## Respostas às 3 perguntas

**1. Em qual horário e setor houve mais reclamação?**
Entre as 20h e as 22h, e na Praça de Alimentação nessa faixa. A faixa das 20h às 22h concentra 22 dos 39 relatos de problema (7 entre 18h e 20h e 10 entre 22h e 00h). Por setor, o Bar Central tem o maior total (12 relatos), seguido da Praça de Alimentação (11), mas a combinação mais crítica é Praça de Alimentação às 20h-22h, com **10 relatos**, o dobro de qualquer outra combinação (a segunda tem 5).

**2. Qual foi o principal motivo das reclamações em cada local?**

| Local | Estoque | Fila | Pagamento | Principal motivo |
|---|---|---|---|---|
| Bar Central | 4 | 5 | 3 | Fila |
| Bar Lagoa | 1 | 3 | 3 | Fila (empate com Pagamento) |
| Bar Palco Principal | 2 | 3 | 4 | Pagamento |
| Praça de Alimentação | 5 | 3 | 3 | Estoque |

**3. Onde e quando as reclamações coincidem com a queda nas vendas?**
Na **Praça de Alimentação, das 20h às 22h**: 10 relatos de problema e queda de **-18,5%** nas vendas em relação à faixa anterior (de R$ 33.803,26 para R$ 27.538,66). Nesse mesmo horário todos os outros setores cresceram (de 67% a 92%), e as 8 medições da Praça nessa faixa registraram estoque zerado, com 58 transações recusadas (contra 9 na faixa anterior). O segundo caso é o Bar Central às 22h-00h (5 relatos, -33,9%).

A reclamação que mais aparece no festival inteiro é **Fila** (14 relatos, contra 13 de Pagamento e 12 de Estoque), mas o problema que mais coincide com a perda de dinheiro é o **Estoque** na Praça de Alimentação, que é o motivo principal do ponto crítico.

## Resumo

Os mesmos 5 campos da aba Resumo da planilha do squad.

| Campo | Valor |
|---|---|
| `ponto_critico` | Praça de Alimentação, 20h - 22h |
| `principal_motivo` | Estoque |
| `qtd_relatos_ponto_critico` | 10 |
| `variacao_vendas` | -18,5% |
| `recomendacoes` | 1) Reforçar o estoque e a reposição antes das 20h na Praça de Alimentação para evitar que os itens acabem no horário de pico. 2) Revisar a estabilidade dos meios de pagamento e o atendimento entre 20h e 22h para reduzir transações recusadas e a queda nas vendas. 3) Ampliar o apoio operacional e a equipe no pico para agilizar o serviço e melhorar a avaliação do público. |

## Recomendações para a diretoria

1. Reforçar o estoque e a reposição antes das 20h na Praça de Alimentação para evitar que os itens acabem no horário de pico.
2. Revisar a estabilidade dos meios de pagamento e o atendimento entre 20h e 22h para reduzir transações recusadas e a queda nas vendas.
3. Ampliar o apoio operacional e a equipe no pico para agilizar o serviço e melhorar a avaliação do público.

## Bônus

- **Média de estrelas por local e horário:** na tabela do cruzamento e no final do `analise.ipynb`. As menores notas estão no Bar Palco Principal às 22h-00h (1,33) e no Bar Lagoa às 20h-22h (1,5); no ponto crítico, a Praça de Alimentação às 20h-22h, a média é 1,6.
- **Autores:** os 39 relatos de problema vêm de 39 autores diferentes, então nenhuma pessoa concentra as reclamações.
- **Gráficos:** correlação entre as variáveis (`imagens/bonus_correlacao.png`) e relatos por categoria, por faixa e por local (`imagens/bonus_relatos_categoria_x_faixa.png` e `imagens/bonus_relatos_categoria_x_local.png`).

## Como rodar

```
pip install -r analise/requirements.txt
jupyter notebook analise/analise.ipynb
```
