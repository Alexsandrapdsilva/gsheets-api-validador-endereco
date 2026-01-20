# gsheets-api-validador-endereco
Validação automática de endereços no Google Sheets via BrasilAPI. Simples, funcional e sem custo com integradores

🤖 Validador de Endereços Inteligente (GSheets + BrasilAPI)

Este repositório contém o script funcional apresentado no canal Pesvil para validar e auditar endereços diretamente no Google Sheets, sem depender de plataformas de automação pagas ou ferramentas complexas.

🎯 Por que usar este script?
A maioria das automações falha por ser complexa demais. Este script segue o princípio da automação funcional:

Custo Zero: Usa a BrasilAPI (gratuita e estável).

Sem Firulas: Conecta seu Sheets direto à fonte dos dados.

À prova de erros humanos: Remove acentos, corrige espaços e ignora maiúsculas/minúsculas.

🛠️ Funcionalidades
[x] Tratamento de CEP: Adiciona zeros à esquerda e remove hífens automaticamente.

[x] Validação Cruzada: Compara Rua, Bairro, Cidade e Estado e aponta onde está a divergência.

[x] Normalização Inteligente: "São Paulo" e "sao paulo" são lidos como iguais para evitar alertas falsos.

[x] Feedback Visual: Retorna ✅ para sucesso ou ⚠️ com a lista de erros.

🚀 Como Instalar
Abra sua planilha do Google Sheets.

Vá em Extensões > Apps Script.

Apague qualquer código existente e cole o conteúdo do arquivo codigo.gs deste repositório.

Na sua planilha, use a fórmula:

Excel

=validarEnderecoCompleto(A2; B2; C2; D2; E2)
(Onde as colunas sejam: Rua, Bairro, Cidade, Estado e CEP)
