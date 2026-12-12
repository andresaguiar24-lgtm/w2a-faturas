# W2A Faturas (PWA)
Ficheiros estáticos, sem build. Publicar a pasta tal como está em qualquer alojamento HTTPS gratuito
(GitHub Pages, Cloudflare Pages ou Netlify). O PIN nunca está no código: cada telemóvel pede-o uma vez.
Backend: Supabase Edge Function `upload-fatura` (CORS aberto, autenticação por PIN).

v2: recorte automático do papel (editável) e verificação de legibilidade (nitidez, luz, contraste, resolução),
tudo no telemóvel. PDF seguem sem recorte.

v3: fornecedor, valor (> 0), categoria e notas passam a ser obrigatórios (na app e no backend), além de ficheiro, ilha, colaborador e data.

v4: novo separador Calendário (Seg-Dom): modo «Faturas / dia» (nº de faturas e total por dia, totais do mês) e modo «Valor / categoria»
(filtros por categoria e ilha e resumo por categoria). Tocar num dia mostra as faturas, com a data de registo (hora dos Açores) comparada com a data da fatura.
Backend: `GET /upload-fatura?month=YYYY-MM` devolve as faturas do mês (até 500); sem `month` mantém as últimas 15.
Service worker: cache `w2a-faturas-v4`.

v5: contas individuais por PIN (cada colaborador tem o seu PIN de 4 dígitos, validado no servidor por hash SHA-256 na tabela `colaboradores_pins`).
O cabeçalho mostra «Nome · Estação» e o botão «Terminar sessão»; o campo Colaborador e a Ilha (São Miguel/Madeira/Terceira) vêm preenchidos pela conta
(só o admin pode alterar o nome). O backend carimba `colaborador_id` em cada fatura e devolve `user` em `GET` (`?whoami=1` devolve só o utilizador).
Service worker: cache `w2a-faturas-v5`.
v6: avisos de valor/data suspeitos que nunca bloqueiam (valor < 0,50 EUR; tetos por categoria; data futura ou com mais de 13 meses; divergência face ao total do QR fiscal AT)
com caixa de confirmação antes de gravar, e leitura do QR fiscal AT no telemóvel (BarcodeDetector nativo, sem custos; sem suporte o campo é simplesmente ignorado).
Service worker: cache `w2a-faturas-v6`.
v7: novos separadores Dashboard (KPIs do mês/ano, gastos por colaborador e por ilha, top 5 dias), Faturas (lista completa com filtros por data, mês, ano,
ilha, colaborador, categoria, fornecedor, descrição e valor mín./máx.; ordenação; exportar CSV com BOM UTF-8 e separador `;`; Ver detalhe; Editar e Eliminar só admin)
e Utilizadores (só admin: criar, editar, ativar/desativar e gerar novo PIN de 6 dígitos, mostrado uma única vez). Formulário com 3 botões de anexo
(Tirar fotografia, Galeria, Ficheiro / PDF) e exceção de administrador «Guardar sem comprovativo».
Backend (Edge Function v6 da API): `GET ?view=list&month=|year=|all=1`, `POST` com `sem_comprovativo` (admin), ações admin `update_fatura`, `delete_fatura`,
`list_users`, `create_user`, `update_user`, `rotate_pin` (também `PATCH`/`DELETE`). Service worker: cache `w2a-faturas-v7`.
v8: estado de pagamento por fatura: Paga (defeito) ou Por liquidar (a crédito). No formulário, secção «4. Pagamento» com forma de pagamento
(Paga) ou data de vencimento, referência MB / entidade e forma prevista (Por liquidar). Dashboard com KPIs Total pago, Por liquidar, Vencidas e Próximo vencimento,
e lista de faturas por liquidar (vencidas primeiro). Faturas e Calendário: filtro Estado (Todos, Paga, Por liquidar, Vencidas), etiquetas Paga (verde),
Por liquidar (âmbar) e Vencida (vermelho), botão «Marcar como paga» num toque (admin em todas; colaborador nas que registou), edição do pagamento
no Editar (admin) e colunas de pagamento no CSV.
Backend (Edge Function v7 da API; migração `005_estado_pagamento.sql`): colunas `estado_pagamento`, `data_pagamento`, `forma_pagamento`, `referencia_mb`,
`data_vencimento`, `pago_por`; campos opcionais no `POST` e no `update_fatura`; nova ação `mark_paid`. Service worker: cache `w2a-faturas-v8`.
