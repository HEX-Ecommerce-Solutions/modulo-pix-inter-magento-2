# HEX_InterPix — PIX do Banco Inter para Magento 2

| | |
| --- | --- |
| Módulo | `HEX_InterPix` |
| Versão | 1.2.3 |
| Compatibilidade | Magento Open Source / Adobe Commerce 2.4.x |
| PHP | 7.4 ou superior |
| Licença | Comercial, proprietária |

Método de pagamento PIX para o checkout do Magento 2 usando o SDK oficial do Banco Inter. O QR Code e o código copia-e-cola são gerados na criação do pedido, a consulta de status roda por fila e o estorno é feito pela nota de crédito.

## O que o módulo faz

- Adiciona o método `interpix` ao checkout, com o título padrão "Pagar com PIX - Banco Inter".
- Cria a cobrança com `txid` idempotente: repetir a requisição não gera cobrança duplicada.
- Gera o QR Code e o código copia-e-cola no ato da criação do pedido.
- Exibe o QR Code na página de sucesso do checkout, na visualização do pedido e no painel.
- Consulta o status por fila de mensagens, com consumidor próprio, e fatura o pedido automaticamente ao confirmar o pagamento.
- Estorna pela nota de crédito, com identificador de devolução determinístico.
- Guarda os certificados em diretório fora da raiz pública, com permissão restrita.
- Respeita o escopo de loja: cada loja usa a sua própria configuração e os seus próprios certificados.

## Como o pagamento é confirmado

A confirmação é feita por fila, não por webhook. O cron do Magento apenas enfileira a verificação das cobranças pendentes, com controle de volume e deduplicação; quem consulta o banco é o consumidor da fila.

Requisito de operação: o consumidor `pixStatusConsumer` precisa estar rodando. Sem ele, nenhum pedido é faturado automaticamente, por mais que o PIX tenha sido pago.

```
bin/magento queue:consumers:start pixStatusConsumer
```

Em produção, esse consumidor deve rodar como serviço supervisionado, com reinício automático.

## Requisitos

- Magento Open Source ou Adobe Commerce 2.4.x
- PHP 7.4 ou superior, com a extensão OpenSSL habilitada
- Credenciais de API do Banco Inter: Client ID e Client Secret
- Chave PIX cadastrada na conta
- Certificado e chave do banco, nos formatos CRT e KEY
- Cron do Magento em execução
- Consumidor de fila em execução

## Instalação

O módulo é distribuído como pacote fechado, em ZIP, e inclui o SDK do banco na pasta `lib/web/inter-sdk-php`.

1. Descompacte o conteúdo em `app/code/HEX/InterPix/`.
2. Copie a pasta `lib/web/inter-sdk-php` para `lib/web/` na raiz da instalação, se ela ainda não existir.
3. Execute, na raiz da instalação:

```
php bin/magento module:enable HEX_InterPix
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f
php bin/magento cache:flush
```

4. Suba o consumidor da fila e configure a supervisão dele.

## Configuração

Painel em Lojas → Configuração → Vendas → Métodos de pagamento → Banco Inter PIX - HEX Ecommerce.

| Campo | O que é |
| --- | --- |
| Enabled | Liga ou desliga o método; avisa no painel se o consumidor da fila não estiver ativo |
| Title | Nome exibido ao cliente no checkout |
| Client ID | Identificador da aplicação no Banco Inter |
| Client Secret | Segredo da aplicação no Banco Inter |
| Chave PIX | Chave PIX que recebe os pagamentos |
| Arquivo KEY | Chave privada do certificado, em formato PEM |
| Arquivo CRT | Certificado público, em formato PEM |
| Identificação da loja | Texto que aparece na cobrança |
| Deadline for payment | Validade da cobrança PIX |
| Debug logs | Grava requisições e respostas no log do módulo |
| Specific Country | Restringe o método aos países selecionados |
| Sort Order | Posição do método entre os demais |

Os certificados são gravados em `var/secure/interpix`, com permissão 0600, fora da raiz pública.

## Estorno

O estorno é feito pela nota de crédito do pedido. O módulo envia a devolução ao banco com identificador determinístico, o que impede devolução duplicada em caso de reenvio. Devolução parcial é suportada até o valor total pago.

## Solução de problemas

| Sintoma | Causa provável | Correção |
| --- | --- | --- |
| QR Code não é gerado no checkout | Credenciais ou certificado inválidos | Conferir Client ID, Client Secret, CRT e KEY |
| Pedido não fatura depois do pagamento | Consumidor da fila parado | Subir `pixStatusConsumer` e conferir a supervisão |
| Fila crescendo sem processar | Consumidor não configurado como serviço | Reiniciar o consumidor e verificar o log |
| Erro de certificado na chamada ao banco | Arquivo em formato errado ou sem permissão | Reenviar os arquivos e conferir a permissão em `var/secure/interpix` |
| Cobrança duplicada | Uso de instalação antiga, sem `txid` idempotente | Atualizar para a versão 1.2.x |

## Licença e suporte

Módulo proprietário, distribuído sob licença comercial. O código não é público e não pode ser redistribuído. Suporte e atualizações por 12 meses a contar da compra, salvo condição diversa em contrato.

Contato: contato@hexcommerce.com.br
