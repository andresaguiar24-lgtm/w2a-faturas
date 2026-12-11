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
