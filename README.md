# FinançasPro — Controle de Despesas e Previsão

App pessoal de controle financeiro familiar, em HTML, CSS e JavaScript, com gráficos e previsão de saldo. Funciona no navegador e no Android.

## Descarregar o APK

Vai a **[Releases](https://github.com/elieldoscorreios-maker/Controle-financeiro/releases)** e descarrega o `financaspro.apk` da versão mais recente.

Para instalar no Android:
1. Copia o APK para o telemóvel ou descarrega-o diretamente no telemóvel.
2. Toca no ficheiro para instalar.
3. Se o Android perguntar, permite “Instalar apps desconhecidas” para a app que está a abrir o ficheiro.
4. Abre o **FinançasPro** e começa a usar. Os dados ficam só no telemóvel.

O APK tem assinatura de depuração (debug): serve para instalar e usar, mas **não** serve para publicar na Google Play.

## Usar no navegador

Abre o ficheiro `index.html` no navegador. O app é um único ficheiro autónomo e funciona offline, sem servidor nem conta.

## O que o app faz

- **Visão Geral:** saldo atual, receitas e despesas do mês, saldo previsto (+90 dias), gráfico de fluxo de caixa (histórico + previsão), despesas por categoria, pendentes/previstos no mês e top categorias de gasto.
- **Lançamentos:** pesquisa e filtros por tipo, categoria e status; adicionar, editar e apagar lançamentos (descrição, valor, categoria, tipo receita/despesa, data e status pago/pendente/previsto).
- **Previsão Futura:** saldo projetado a 90 dias, mês a mês.
- **Relatórios & Dados:** totais por categoria e por mês, exportar JSON/CSV, imprimir/PDF.
- **Moedas:** EUR, BRL e USD (conversão com taxas fixas aproximadas; os valores são guardados em euros).
- **Dados no telemóvel:** tudo é guardado em `localStorage`, sem conta nem servidor. Na primeira abertura vêm alguns lançamentos de exemplo, que podem ser apagados em Relatórios & Dados.
