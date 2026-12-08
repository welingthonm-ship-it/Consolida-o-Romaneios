# Consolidação de Romaneios — Nexxa

Portal web de uma página só (`index.html`), no layout da Torre de Controle Nexxa. Cruza a **Grade**, a **Programação**, o **Romaneio** e o **Controle de separação** e gera, para cada romaneio, a planilha de conferência com a sequência de entrega, a paletização, o PDF e a saída TP para o sistema de bipagem.

As planilhas são lidas e geradas no navegador de quem usa; nada é enviado a servidor. A página carrega duas bibliotecas da internet: SheetJS (`cdnjs.cloudflare.com`) e pdf-lib (`cdn.jsdelivr.net`).

## Passos
1. **Grades - Rotas>Shopping>Loja** (.xlsx) — ordem de entrega e pontos de parada.
2. **Programação** (.xlsx, opcional com Grade) — peso (PEDIDO), data/hora de carregamento e veículo.
3. **Romaneio** (.xls) — relatório com um ou vários romaneios.
4. **Controle de separação** (.csv, opcional) — status por loja e conferência de volumes.

A **Grade** e a **Programação** ficam travadas: são salvas no navegador (IndexedDB), continuam após recarregar a página ou usar *Zerar e recomeçar*, e só mudam quando outro arquivo é enviado no card.

Clique em **Consolidar**. Depois dá para filtrar por romaneio e rota.

## O que o portal gera
- **Planilha por romaneio** — `Romaneio <número> <HHhMM>.xlsx`, com cabeçalho (romaneio, rota, data/hora de carregamento, volumes, peso), itens com SEQ ENTREGA, H. ENTREGA e SHOPPING / ENDEREÇO, resumo por loja e, quando há paletes, as abas Paletes e Mapa de carregamento.
- **PDF por romaneio** — sequência de entrega, paletização, mapa do baú e itens por loja, com código de barras (Code 128 do código do produto) nos itens resfriados.
- **Saída TP** — `Modelo_Universal_Romaneio_<ROTA>.xlsx`, um arquivo por rota: NOTA FISCAL (prefixo + OC + número da loja na OC), CNPJ, NOME FANTASIA, CODIGO PRODUTO, PRODUTO, QTE, LOTE. Com o relatório de separação por produto, a QTE sai pela quantidade separada.

## Regras da sequência
- **Número** = ordem de entrega da loja na Grade (TRANSIT TIME + HORÁRIO DE ENTREGA), só com as lojas do romaneio.
- **Letra** = ponto de parada. Repete enquanto as paradas seguidas forem no mesmo local; se a sequência quebrar, muda. Ex.: `1 - A`, `2 - A`, `3 - B`.
- **Loja fora da rota da Grade**: o portal busca a loja nas outras rotas da Grade e junta as rotas (seguindo a SEQ da Programação quando ela tem todas as lojas). Loja que não está na Grade usa a SEQ / H. ENTREGA da Programação; se também não estiver na Programação, entra no fim, na ordem do romaneio. Nenhuma loja fica sem sequência, e cada caso é avisado na tela.
- **Mesmo local** = mesma cidade e mesmo número no endereço, ou nome do shopping com 2+ coincidências contando a palavra SHOPPING ("X SH" é comparado à parte de "Shopping X").

## Paletização
- A quantidade de paletes vem do **veículo** da Programação (HR 3, VC 6, TQ 8, TC 12, TR 16, BT 18, SR 28) e pode ser alterada.
- Não mistura temperaturas: **congelados** no fundo (junto da cabine), depois **resfriados** e **secos** até a porta traseira.
- As primeiras entregas de congelados ficam na frente do lado direito, junto da **porta lateral**; nos resfriados e secos, as primeiras entregas ficam mais perto da porta traseira.
- Divide os volumes (QTDE) de cada loja, na ordem de entrega, entre os paletes de cada temperatura.

## Controle de separação
Mostra, por loja, o status no controle (OK, Separado, Pendente, Cancelado) e compara os volumes do romaneio com o Total separado por temperatura (cancelados fora da soma), apontando as diferenças.

## Publicação
Site estático: funciona no GitHub Pages, na Vercel (projeto ligado a este repositório, ou arrastando a pasta em vercel.com/drop) ou em qualquer servidor web.
