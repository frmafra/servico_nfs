# Padronização de Pastas e Banco de Dados — Projeto Fiscal/Financeiro

## Estrutura obrigatória de diretórios

/var/www/servico_nfs/
  compras_xml/         # XML de notas fiscais de compras (produtos)
  folha_dpf/           # Arquivos DPF e PDFs resumo de folha de pagamento
  nfs_terceiros/       # Notas fiscais de serviços de terceiros
  outras_despesas/     # Lançamentos e documentos de despesas gerais
  leasing/             # Documentação e contratos de leasing
  emprestimos/         # Documentação de empréstimos
  financiamentos/      # Documentação de financiamentos
  uploads/xml/         # Upload manual de arquivos XML
  uploads/pdf/         # Upload manual de PDFs e documentos gerais
  danfe/               # (Módulo separado) arquivos XML processados no contexto DANFE
  docs/                # Documentação e regras do projeto (este arquivo)

## Banco de dados oficial para DEVs/IA

Banco PostgreSQL obrigatório para integração, testes e desenvolvimento:  
**ccskf**

## REGRAS GERAIS

Jamais misture arquivos entre diretórios diferentes.  
Scripts, pipelines, ETLs, aplicações, IA e desenvolvedores devem atuar estritamente nos diretórios e banco acima.  
O módulo DANFE é isolado dos demais, siga seu fluxo próprio.  
Novos módulos devem adotar padrão igual e suas pastas devem ser documentadas neste diretório docs/.

Leitura obrigatória para qualquer DEV, consultor ou IA que utilizar este sistema.


## Padrões de Formatação de Dados

- **Datas:** Sempre utilize o formato DD/MM/AAAA  
  Exemplo: 31/12/2025
- **Valores monetários:** Utilize o formato brasileiro com símbolo do real e separadores:  
  R$ 999.999.999,99
- **CNPJ:** 00.000.000/0000-00
- **CPF:** 000.000.000-00
- **Telefone:** (99) 99999-9999
- **Quantidade (decimais):** 999.999.999,999

Não utilize outros formatos para integração, entrada, exibição, relatórios ou exportação.

