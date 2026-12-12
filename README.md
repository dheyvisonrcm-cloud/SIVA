# SIVA — Inteligência Empresarial & Gestão Estratégica

MVP visual de uma startup: uma plataforma que reúne painel de desempenho, simuladores, indicadores, projeções e documentos de uma empresa em um só lugar.

> Este é um protótipo para demonstração. Não há backend, login nem inteligência artificial conectada, e todos os dados são ilustrativos.

## Telas

| Tela | Endereço | O que mostra |
|---|---|---|
| Dashboard | `#dashboard` | Vendas, clientes, tarefas e linha do tempo |
| Assistente de IA | `#assistente` | Busca, recomendações e FAQ |
| Simulador financeiro | `#simuladores` | Rendimento bruto e líquido |
| Simulador de vendas | `#vendas` | Preço de venda em tempo real |
| Indicadores financeiros | `#indicadores` | KPIs, DRE e balanço |
| Previsão | `#previsao` | Tributos, câmbio, demanda e riscos |
| Documentos e arquivos | `#documentos` | Pastas, arquivos e upload |

## Como rodar

1. Extraia todos os arquivos na mesma pasta.
2. Abra o `index.html` no navegador.

Não precisa instalar nada.

## Estrutura

```
siva-mvp/
├── index.html   # estrutura base
├── style.css    # visual, responsividade e modo noturno
├── script.js    # telas, dados e interações
├── logo.webp
└── robo.webp
```

Tecnologias: HTML, CSS e JavaScript puro, com gráficos em SVG.

## O que funciona

- Navegação entre as telas
- Modo claro e noturno (a escolha fica salva no navegador)
- Cálculo do simulador de vendas
- Adicionar e excluir tarefas
- Filtro das seções na tabela financeira
- Busca e listagem de arquivos enviados

Tarefas, simulações salvas e arquivos se perdem ao recarregar a página. Vários outros botões são apenas visuais.

## Regra do simulador de vendas

```
preço = custo / (1 - margem - 0,14)
lucro por unidade = preço × margem
volume de equilíbrio = rateio fixo / lucro por unidade
```

Os 14% de impostos e taxas e o rateio padrão de R$ 3.000 são premissas de demonstração.

## Próximos passos

- Conectar um backend com autenticação e banco de dados
- Substituir os dados ilustrativos por dados reais
- Integrar o assistente a um modelo de IA
- Implementar exportação de relatórios e armazenamento de arquivos
- Revisar os textos e trocar o velocímetro de exemplo por um indicador de negócio
