# Regras de Negócio

Esta página documenta as principais regras de negócio aplicadas no sistema de gestão para distribuidora de bebidas.

---

## 1. Movimentação de Estoque

- Toda entrada ou saída de produto deve gerar um registro histórico de movimentação.
- Não é permitido saída de produto com estoque igual ou inferior a zero.
- O sistema emite alerta visual para produtos com estoque abaixo do mínimo configurado.
- Produtos podem ser agrupados por tipo (bebida, embalagem, brinde etc.).

---

## 2. Classificação de Vendas

- Cada venda deve conter:
  - Identificação do cliente (pessoa física ou jurídica)
  - Produtos vendidos e suas quantidades
  - Forma de pagamento
  - Data da transação
- Vendas podem gerar contas a receber, conforme a forma de pagamento.

---

## 3. Regras de Contas a Pagar e a Receber

- Toda nota fiscal emitida gera automaticamente uma **conta a receber**.
- Toda compra registrada no sistema gera uma **conta a pagar**.
- O sistema alerta contas com vencimento próximo ou atrasadas.
- Pagamentos ou recebimentos podem ser baixados manualmente ou integrados com Pix no futuro.

---

## 4. Geração de Nota Fiscal (NF-e e NFC-e)

- A emissão de nota fiscal só é permitida para clientes com CPF/CNPJ válidos.
- A NF-e deve ser registrada via integração com a SEFAZ, com retorno automático de status.
- A nota emitida gera um PDF (DANFE) e é armazenada no histórico da venda.
- Para NFC-e, o processo segue a lógica simplificada de cupom fiscal.

---

## 5. Permissões por Perfil de Usuário

- O sistema possui ao menos 3 perfis padrão:
  - `admin` – acesso total
  - `financeiro` – acesso a contas, caixa e relatórios
  - `operador` – acesso apenas a vendas e estoque
- A criação e edição de perfis está restrita ao usuário `admin`.

---

## 6. Fluxo de Caixa

- Todo recebimento e pagamento afeta o saldo do caixa em tempo real.
- O sistema permite visualizar o saldo por dia, semana, mês ou período personalizado.
- É possível incluir lançamentos manuais (ex: retiradas, ajustes, troco etc.).

---

## 7. Relatórios

- Relatórios disponíveis:
  - Vendas por período, produto ou cliente
  - Fluxo de caixa com totalizações
  - Produtos mais vendidos
  - Relatório de inadimplência
- Relatórios podem ser exportados em PDF ou Excel.

---

> Esta documentação será expandida conforme novas regras forem adicionadas ou modificadas no sistema.
