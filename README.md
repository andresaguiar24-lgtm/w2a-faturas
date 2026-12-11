# W2A Faturas (PWA)
Ficheiros estáticos, sem build. Publicar a pasta tal como está em qualquer alojamento HTTPS gratuito
(GitHub Pages, Cloudflare Pages ou Netlify). O PIN nunca está no código: cada telemóvel pede-o uma vez.
Backend: Supabase Edge Function `upload-fatura` (CORS aberto, autenticação por PIN).

v2: recorte automático do papel (editável) e verificação de legibilidade (nitidez, luz, contraste, resolução),
tudo no telemóvel. PDF seguem sem recorte.

v3: fornecedor, valor (> 0), categoria e notas passam a ser obrigatórios (na app e no backend), além de ficheiro, ilha, colaborador e data.
Service worker: cache `w2a-faturas-v3`.
