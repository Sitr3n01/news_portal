# Checklist de Go-live — news_portal

Use este checklist antes de publicar uma mudança em produção ou reconfigurar a VPS. O caminho canônico é `/opt/kelly_sys`, o Compose project é `kellysys`, e o deploy aprovado passa pela tag `production-approved`.

## 1. Estado do Repositório

- [ ] Branch local da VPS está sem alterações rastreadas ou staged.
- [ ] A mudança foi revisada em PR ou aprovada manualmente antes do workflow `Deploy Production`.
- [ ] `ruff check .`, `pytest` e `collectstatic` passam no CI.
- [ ] Documentação relevante foi atualizada junto com a mudança.

## 2. Segredos e Ambiente

- [ ] `.env.prod` existe em `/opt/kelly_sys` e não está versionado.
- [ ] `SECRET_KEY` é forte e exclusivo do ambiente.
- [ ] `DEBUG=False`.
- [ ] `ALLOWED_HOSTS` inclui `komuniki.com.br`, `www.komuniki.com.br`, `kellyfarias.com.br`, `www.kellyfarias.com.br`.
- [ ] `CSRF_TRUSTED_ORIGINS` usa `https://` para os quatro domínios públicos.
- [ ] `POSTGRES_DB`, `POSTGRES_USER` e `POSTGRES_PASSWORD` coincidem com `DB_NAME`, `DB_USER` e `DB_PASSWORD`.
- [ ] `DB_HOST=db`.
- [ ] `SECURE_SSL_REDIRECT=True` depois que TLS estiver ativo.

## 3. DNS, TLS e Nginx

- [ ] Os quatro domínios resolvem para a VPS ou para o proxy Cloudflare esperado.
- [ ] Certificado Let's Encrypt cobre `komuniki.com.br`, `www.komuniki.com.br`, `kellyfarias.com.br`, `www.kellyfarias.com.br`.
- [ ] `docker compose -p kellysys -f docker/docker-compose.prod.yml exec -T nginx nginx -t` passa.
- [ ] `kellysys-cert-renew.timer` está ativo e `sudo /usr/local/sbin/kellysys-cert-renew` termina sem erro.
- [ ] `docker compose -p kellysys -f docker/docker-compose.prod.yml --profile tools run --rm certbot renew --webroot --webroot-path=/var/www/certbot --dry-run` passa.
- [ ] HTTP redireciona para HTTPS, exceto challenge ACME.
- [ ] `kellyfarias.com.br/` redireciona para `/news/`.

## 4. Banco e Dados Iniciais

- [ ] `python manage.py migrate --noinput` roda sem pendências.
- [ ] `python manage.py collectstatic --clear --noinput` roda sem erro.
- [ ] Existe superusuário ativo.
- [ ] O registro `Site` principal tem domínio correto, via admin ou `python manage.py set_site_domain`.
- [ ] `SiteExtension` contém contatos públicos e remetente da newsletter.
- [ ] Depois do `migrate`, **Configurações do Site** mostra os contatos e as redes reais da escola. Desde 14/09/2026 o rodapé da Komuniki usa o Instagram e o YouTube desses campos. A migração `school.0010` troca os valores de exemplo semeados, mas não mexe no que foi editado no admin.
- [ ] A Home Komuniki tem os textos que o site editorial exibe (hero, bloco Komuniki, chamada da seção de cursos, depoimentos e chamadas finais), há blocos ativos na barra de confiança e a página Cursos está publicada. Veja [Troca do site](komuniki-troca-do-site.md#implantação).

## 5. E-mail e Newsletter

- [ ] SMTP real configurado em `.env.prod`.
- [ ] `DEFAULT_FROM_EMAIL` usa domínio controlado.
- [ ] Remetente público da newsletter está em **Sistema → Configurações dos sites**.
- [ ] Envio pendente roda por cron/systemd ou ação do admin: `python manage.py send_pending_newsletters --batch-size 100`.
- [ ] Preview `/news/newsletter/preview/<id>/` funciona para staff.

## 6. Anti-bot e Borda

- [ ] Turnstile configurado no Cloudflare e chaves em `.env.prod`.
- [ ] Formulários públicos funcionam com `DEBUG=False`.
- [ ] Cloudflare usa SSL/TLS Full (strict).
- [ ] Real IP aparece nos logs por `CF-Connecting-IP`.
- [ ] Firewall só é fechado para Cloudflare depois de validar DNS, HTTPS e acesso SSH.
- [ ] Runbook completo: [cloudflare-bots.md](cloudflare-bots.md).

## 7. Backups e Manutenção

- [ ] `kellysys-deploy` cria backup gzipado em `/var/backups/kellysys/` antes de alterar containers.
- [ ] `kellysys-maintenance.timer` está ativo.
- [ ] Backups antigos são podados com retenção de 30 dias.
- [ ] Nunca foi executado `docker volume prune` no ambiente de produção.

## 8. Smoke Tests

- [ ] `https://komuniki.com.br/healthz/` retorna 200.
- [ ] `https://www.komuniki.com.br/healthz/` retorna 200.
- [ ] `https://komuniki.com.br/` carrega a home.
- [ ] `https://komuniki.com.br/cursos/` carrega, e `https://komuniki.com.br/contact/?curso=jornalismo-cultural` mostra a etiqueta do curso.
- [ ] `https://komuniki.com.br/hiring/` responde 404: as vagas saíram do site em 14/09/2026.
- [ ] `https://kellyfarias.com.br/news/` carrega o portal de notícias.
- [ ] `https://kellyfarias.com.br/` redireciona para `/news/`.
- [ ] `/admin/` abre com HTTPS e login válido.
- [ ] Criar/editar rascunho de artigo não envia newsletter automaticamente.
- [ ] Ação manual de newsletter mostra resumo de entregas.
- [ ] Currículos de candidaturas não abrem por URL pública direta.

## 9. Rollback

- [ ] Commit anterior aprovado está identificado.
- [ ] Backups recentes existem antes do deploy.
- [ ] Para emergência de borda, é possível desligar proxy Cloudflare e reabrir firewall conforme [cloudflare-bots.md](cloudflare-bots.md).
- [ ] Para emergência de app, executar novo deploy apontando `production-approved` para o commit anterior validado.
