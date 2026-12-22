# FinançasPro — Controle de Despesas e Previsão

App de controle financeiro pessoal reconstruído a partir do repositório
[elieldoscorreios-maker/Controle-financeiro](https://github.com/elieldoscorreios-maker/Controle-financeiro).

## Versão 1.1.0 — contas, categorias, recorrentes e parceladas

Nova aba **Contas & Cartões** com quatro funções pedidas pelo Eliel:
- **Saldos por conta:** Carteira, Banco e Cartão de crédito (criáveis/editáveis,
  com saldo inicial e limite opcional no cartão). Cada lançamento tem uma
  conta; no cartão o saldo mostrado é a fatura atual (despesa no cartão
  aumenta, entrada/pagamento diminui). Saldo Atual = carteira + banco − fatura.
- **Categorias personalizadas** de receitas e despesas (criar/apagar na aba
  Contas; aparecem em todos os seletores).
- **Contas recorrentes** mensais ou trimestrais: os lançamentos são gerados
  automaticamente até 3 meses à frente, sem duplicar; dá para pausar/ativar
  e apagar (apaga os futuros não pagos gerados).
- **Contas parceladas:** valor total dividido em N parcelas mensais iguais
  (última acerta cêntimos), com progresso de pagas/restantes e próxima parcela.

**Atualizar da 1.0.1:** a 1.1.0 é assinada com o mesmo keystore da 1.0.1
(certificado SHA-256 idêntico, verificado com `apksigner`), por isso instala
**por cima** sem desinstalar e sem perder dados. Lançamentos antigos sem
conta são migrados automaticamente para a conta Banco, sem alterar valores.

## Versão 1.0.1 — correção: apagar dados de exemplo

Na versão 1.0 não era possível apagar os dados de exemplo (nem apagar
lançamentos, nem apagar todos os dados): os botões usavam o
`window.confirm()` do navegador, que num WebView Android sem
WebChromeClient devolve sempre “não” e os botões não faziam nada.

A 1.0.1 corrige isto em duas camadas:
- **App web (`index.html`):** as confirmações passam a usar um modal
  próprio dentro da página (Confirmar/Cancelar), que funciona no navegador
  e no APK sem depender dos diálogos nativos.
- **App Android (`MainActivity.java`):** foi adicionado um WebChromeClient
  com diálogos nativos para `alert()`/`confirm()`/`prompt()`, um
  DownloadListener e uma ponte (`AndroidFileSaver`) para gravar as
  exportações JSON/CSV na pasta Transferências — os downloads por URL blob
  não chegam ao DownloadManager, por isso a exportação usa esta ponte.

**Atenção ao atualizar da 1.0 para a 1.0.1:** o keystore de depuração
original da 1.0 perdeu-se e a 1.0.1 foi assinada com um novo keystore, por
isso a assinatura é diferente e o Android **não deixa instalar a 1.0.1 por
cima da 1.0**. Passos obrigatórios:
1. Na app 1.0, ir a Relatórios & Dados → **Exportar JSON** (e CSV, se
   quiser) e guardar o ficheiro — a desinstalação apaga os dados do
   telemóvel.
2. **Desinstalar** a app FinançasPro 1.0.
3. Instalar o `financaspro-1.0.1.apk`.
4. Os dados exportados ficam como cópia de segurança. Atenção: o app
   ainda não tem importação de JSON, por isso os lançamentos teriam de ser
   registados de novo manualmente na 1.0.1.


## O que aconteceu com o ficheiro original

O `index.html` guardado no GitHub estava incompleto: começava com uma cerca de
markdown (```html) e terminava a meio de uma tag, sem as secções de Previsão e
Relatórios, sem os modais e sem o script principal. Por isso o app foi
reconstruído por completo, mantendo o aspeto e as funções do original
(`original-truncado.html` é a cópia do ficheiro original, para referência).

## O que foi reconstruído (`index.html`)

- **Cabeçalho:** seletor de mês/ano, seletor de moeda (€ EUR, R$ BRL, $ USD),
  botão “Instalar App” e botão “Novo Lançamento”.
- **Abas:** Visão Geral, Lançamentos, Previsão Futura e Relatórios & Dados
  (abas no computador e barra inferior no telemóvel).
- **Visão Geral:** Saldo Atual, Receitas e Despesas do mês, Saldo Previsto
  (+90 dias), gráfico de Fluxo de Caixa (histórico + previsão), gráfico de
  Despesas por Categoria, Pendentes/Previstos no mês e Top Categorias de Gasto.
- **Lançamentos:** pesquisa e filtros por tipo, categoria e status;
  adicionar, editar e apagar lançamentos (descrição, valor, categoria, tipo,
  data e status pago/pendente/previsto).
- **Previsão Futura:** saldo projetado a 90 dias, mês a mês, com a lista dos
  lançamentos futuros.
- **Relatórios & Dados:** totais por categoria e por mês, exportar JSON/CSV,
  imprimir/PDF, remover lançamentos de exemplo e apagar todos os dados.
- **Dados no telemóvel:** tudo é guardado em `localStorage`, sem conta nem
  servidor. Na primeira abertura vêm alguns lançamentos de exemplo (marcados
  como “exemplo”), que podem ser apagados em Relatórios & Dados.
- **Offline:** não usa CDNs. O original carregava Tailwind, Chart.js,
  Font Awesome e a fonte Inter da internet; a versão reconstruída usa CSS
  próprio e gráficos desenhados em canvas, sem nenhum pedido externo.

## APK (`financaspro.apk`, ~29 KB)

- Pacote: `pt.eliel.financaspro`, versão 1.0, `targetSdkVersion` 35.
- Assinado com chave de depuração (debug) — serve para instalar e usar, mas
  **não** serve para publicar na Google Play (para isso seria preciso assinar
  com uma chave de lançamento).
- Verificado com `apksigner verify` (esquemas v1, v2 e v3) e com
  `aapt2 dump badging` (atividade principal `MainActivity`, ícone incluído).
- O `index.html` dentro do APK é byte a byte igual ao `index.html` desta pasta.

### Como instalar no Android

1. Copie `financaspro.apk` para o telemóvel (por cabo USB, Drive, WhatsApp, etc.).
2. No telemóvel, toque no ficheiro para instalar.
3. Se o Android perguntar, permita “Instalar apps desconhecidas” para a app
   que está a abrir o ficheiro (ex.: o gestor de ficheiros ou o navegador).
4. Abra o **FinançasPro** e comece a usar. Os dados ficam só no telemóvel.

## Ficheiros nesta pasta

- `index.html` — app reconstruído, completo e autónomo.
- `financaspro.apk` — APK pronto a instalar.
- `original-truncado.html` — cópia do ficheiro original do GitHub.
- `www/index.html` — cópia do app usada pelo projeto Capacitor.
- `android/` — projeto Capacitor (Android) gerado; pode ser aberto no Android
  Studio para futuras builds. Nota: neste ambiente o Gradle não conseguiu
  comunicar com o seu daemon (erro “Could not receive a message from the
  daemon” nas versões 8.5 e 8.11.1), por isso o APK final foi gerado
  diretamente com as ferramentas do SDK (`aapt2`, `d8`, `zipalign`,
  `apksigner`), sem Gradle.
- `apk-src/` — fontes da build manual do APK (manifest, `MainActivity.java`
  com WebView, recursos e ícone).
