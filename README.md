# Magento 2 — Pix pelo Banco Inter com baixa automática do pedido

> Este repositório é documentação do módulo comercial `HEX_InterPix`, versão 1.2.4, revisada em 13/12/2026. O código do módulo não é publicado aqui.

**Versão 1.2.4** · **Magento 2.4.x** · **PHP 7.4+** · **Licença proprietária**

## O problema

O cliente escolhe Pix, recebe o código, paga — e o pedido continua parado em "aguardando pagamento". Alguém precisa abrir o extrato do banco, achar o recebimento, comparar com o pedido, emitir a nota e dar baixa à mão. Quando o volume cresce, o pedido pago fica horas sem faturar e o estoque não se move.

## O que o módulo faz

- Cria a cobrança Pix no Banco Inter no momento em que o pedido é fechado.
- Exibe o QR Code e o código copia e cola na página de sucesso e no detalhe do pedido.
- Consulta a cobrança no banco a cada minuto, pelo cron do Magento.
- Emite a nota e marca o pedido como pago quando o banco confirma o recebimento.
- Cancela o pedido quando a cobrança expira sem pagamento.

## Como a confirmação acontece

A confirmação é por consulta periódica, não por aviso do banco:

1. O cron `interpix_status_update` roda a cada minuto (`etc/crontab.xml:4`).
2. `Cron/Cronjob.php:86` chama `PixStatusProcessor::processOrder()`.
3. `Model/PixStatusProcessor.php:46` consulta a cobrança no banco (`:189`).
4. Com o status concluído, a invoice é criada (`:205` prepare, `:206` register, `:223` pay) e o e-mail de fatura é enviado (`:231`).

O módulo não recebe webhook. Também não depende de fila: os arquivos `etc/queue.xml`, `etc/queue_consumer.xml` e `etc/communication.xml` existem no pacote, mas não são usados pela conciliação — quem consulta o banco é o cron.

Se a tarefa agendada do Magento não estiver ativa no servidor, nada é confirmado sozinho: o pedido permanece em aberto até a consulta rodar. Este é o primeiro item a conferir quando um Pix pago não aparece como pago na loja.

## Compatibilidade

| Item | Situação |
| --- | --- |
| Magento Open Source / Adobe Commerce 2.4.x | instalação de origem em 2.4.9 |
| PHP | 7.4 ou superior, conforme `composer.json`; validado em 8.3.36 |
| Banco Inter — API de Cobrança Pix | certificado e chave próprios da conta, cadastrados no admin |
| Cron do Magento | obrigatório; sem ele não há conciliação |
| Fila (RabbitMQ / `Magento_MessageQueue`) | não é usada pela conciliação; os módulos ainda constam da `sequence` por herança de versão anterior |
| Hyvä | não verificado |
| Multi-store | não verificado |
| Pedido com mais de uma forma de pagamento | fora do escopo |

## Instalação

Copie a pasta `app/code/HEX/InterPix` do pacote para a raiz do Magento e rode:

```bash
php bin/magento module:enable HEX_InterPix
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f
php bin/magento cache:flush
```

Depois de instalar, conferir que a tarefa `interpix_status_update` aparece em `bin/magento cron:run` e que o cron do sistema executa `bin/magento cron:run` a cada minuto.

## Configuração

Lojas → Configuração → Vendas → Métodos de pagamento → **Banco Inter PIX - HEX Ecommerce**.

| Campo | O que preencher |
| --- | --- |
| Enabled | Sim para ativar o método no checkout |
| Title | Nome que o cliente vê no checkout |
| client_id | Client ID da aplicação criada no portal do Banco Inter |
| client_secret | Client Secret da mesma aplicação |
| Chave PIX | Chave cadastrada na conta que vai receber |
| Arquivo KEY | Chave privada do certificado, enviada pelo admin |
| Arquivo CRT | Certificado público correspondente |
| Identificação da loja | Texto que aparece na fatura do cliente, até 200 caracteres |
| Deadline for payment | Prazo de vencimento da cobrança |
| Debug logs | Deixe em "No" em produção |
| Payment from Applicable Countries | Restrição por país |
| Sort Order | Ordem do método no checkout |

O certificado e a chave são gravados fora da pasta pública, em `var/secure/interpix`. Os campos `client_id` e `client_secret` são gravados em campo de texto comum no admin — quem tem acesso ao painel consegue lê-los.

## Erros e mensagens

Log em `var/log/interpix.log`.

| Mensagem | Significado | O que fazer |
| --- | --- | --- |
| `Não foi possível gerar o PIX no momento. Tente novamente.` | Falha ao criar a cobrança no banco | Conferir credenciais e certificado; ver o detalhe no log |
| `Verifique o CPF/CNPJ do cadastro para gerar o PIX.` | O cadastro do cliente não tem documento válido | Corrigir o cadastro ou exigir o campo no checkout |
| `Interpix: não foi possível identificar o txid para registrar a transação.` | A cobrança foi criada sem identificador | Repetir o pedido; se persistir, ver o retorno do banco no log |
| `Falha ao Criar Cobranca imediata (txid):` | O banco recusou a criação | Conferir chave Pix, certificado e permissões da aplicação |
| `Falha ao Consultar Cobranca imediata:` | A consulta periódica falhou | Conferir conectividade com o banco e validade do certificado |
| `Cron:: erro ao processar pedido Pix` | Exceção durante a conciliação de um pedido | Ver o pedido citado na linha seguinte do log |
| `Interpix: estorno offline não permitido. Use Credit Memo com Refund Online.` | Tentativa de estorno sem envio ao banco | Refazer o credit memo com "Refund Online" |
| `Não foi possível estornar via Interpix (txid/e2eid ausentes).` | O pedido não tem os identificadores da transação | Estornar pelo portal do banco |

## Estorno

O estorno é feito pelo credit memo com reembolso online: o módulo envia a devolução ao banco e registra o identificador da devolução na transação (`Model/Payment/Pix.php:80`). Estorno offline é bloqueado de propósito. Não existe rotina manual de cancelamento de cobrança no admin.

## Perguntas frequentes

**O Pix foi pago e o pedido continua em "aguardando pagamento". O que conferir?**
Primeiro se o cron do Magento está rodando; depois o log em `var/log/interpix.log` e o campo `txid` na transação do pedido.

**Preciso de RabbitMQ ou de um consumer rodando?**
Não. A conciliação é feita pela tarefa `interpix_status_update`. Os arquivos de fila que acompanham o pacote não são usados por ela.

**A cobrança venceu e o cliente pagou depois. E agora?**
O pedido é cancelado no vencimento. O recebimento fora do prazo precisa ser tratado pelo portal do banco e o pedido refeito.

**Funciona com mais de uma loja no mesmo Magento?**
Não verificado nesta versão.

**O certificado expira?**
Sim. A renovação é feita no portal do Banco Inter e o novo par KEY/CRT é enviado no admin.

## Licença, suporte e onde comprar

Licença proprietária, por loja, com 12 meses de suporte e atualizações a partir da data de compra. O código não pode ser redistribuído nem revendido. Aquisição e suporte: contato@hexcommerce.com.br.

## Arquivos deste repositório

- `README.md` — esta documentação
- `CHANGELOG.md` — histórico de versões
- `SECURITY.md` — canal para relatar falha de segurança
- `LICENSE.txt` — termos de licença
