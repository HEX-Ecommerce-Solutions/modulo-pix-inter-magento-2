# Changelog — HEX_InterPix

## [1.2.4] — 2026-12-13

- Publicação da versão em produção no Magento 2.4.9 com PHP 8.3: a conciliação do Pix é feita pela tarefa de cron `interpix_status_update`, que consulta a cobrança no banco e emite a invoice.
- Versão alinhada em `etc/module.xml` e `composer.json`.
- Documentação reescrita: fluxo de confirmação, compatibilidade, configuração campo a campo e mensagens de erro.

## [1.2.3] — versão anterior

- Conciliação por fila (`hex.interpix.pix_status.check`), dependente de consumer rodando continuamente.
