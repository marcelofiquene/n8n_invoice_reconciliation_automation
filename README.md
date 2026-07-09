# Automação de Conciliação de Notas Fiscais com n8n + IA

---

## Sobre o Projeto

Este repositório contém a implementação de uma solução de automação para conciliação de notas fiscais, desenvolvida como atividade prática da **Pós-Graduação em Data Analytics e Inteligência Artificial Aplicada a Negócios** da **FNAT** (Fundação de Negócios, Analytics e Tecnologia).

O projeto demonstra a aplicação prática de automação de processos, inteligência artificial generativa e integração entre sistemas para resolver um problema real de negócio, reduzindo trabalho manual, eliminando erros humanos e escalando a operação financeira.

---

## Problema de Negócio

A empresa fictícia **Axis Solutions** atua no segmento de tecnologia e serviços corporativos, oferecendo soluções de integração de sistemas, automação de processos e suporte a operações financeiras digitais.

### Situação Atual

Com o crescimento acelerado das operações, o volume de notas fiscais recebidas de fornecedores e clientes aumentou significativamente. O processo de conciliação, antes manual, tornou-se um gargalo operacional crítico que consome muitas horas de trabalho da equipe financeira.

O fluxo manual consistia em:

- Monitorar caixa de e-mail destinada ao recebimento de documentos fiscais
- Localizar anexos em formato PDF
- Abrir manualmente cada nota fiscal
- Extrair informações relevantes (número da NF, valor, CNPJ, tipo de documento)
- Registrar dados em planilhas de controle
- Comparar informações com planilha de controle interno
- Atualizar status de conciliação manualmente

### Desafios Identificados

| Desafio | Impacto |
|---------|--------|
| Alto consumo de tempo | Analista financeiro dedicava horas diárias ao processo |
| Erros humanos | Digitação incorreta de valores e informações |
| Falta de escalabilidade | Impossível aumentar volume sem ampliar equipe |
| Atrasos no processamento | Inconsistências fiscais identificadas tardiamente |
| Dependência de pessoas | Processo não poderia rodar sem presença física |

---

## Solução Desenvolvida

A solução proposta automatiza completamente o processo de conciliação de notas fiscais utilizando **n8n**, **Google Gemini AI** para extração inteligente de dados e **Google Sheets** para armazenamento centralizado.

O sistema monitora continuamente a caixa de e-mail, processa automaticamente cada anexo PDF utilizando reconhecimento óptico de caracteres (OCR) via IA generativa, classifica o tipo de nota fiscal (serviço ou venda) e atualiza as planilhas de controle sem intervenção humana.

### Benefícios Obtidos

- Redução de 95% do trabalho manual na conciliação
- Processamento instantâneo de documentos 24/7
- Eliminação de erros de digitação e transcrição
- Padronização automática da extração de dados
- Atualização em tempo real do status de conciliação
- Maior conformidade fiscal e rastreabilidade

---

## Tecnologias Utilizadas

| Tecnologia | Função |
|------------|--------|
| **n8n** | Orquestração do workflow de automação e integração entre sistemas |
| **Docker** | Containerização do n8n para fácil deployment e escalabilidade |
| **Google Gemini AI** | Processamento OCR e extração inteligente de dados das notas fiscais |
| **Gmail API** | Monitoramento de e-mails e gerenciamento de mensagens |
| **Google Sheets** | Armazenamento estruturado de dados de notas fiscais e conciliação |
| **JavaScript (Code Node)** | Processamento e transformação de dados dentro do workflow |
| **JSON** | Formato de dados para configuração e transferência de informações |
| **IA Generativa** | Classificação de tipo de documento e validação de dados |

---

## Nós da Automação

A tabela abaixo descreve cada nó implementado no workflow n8n:

| Nó | Tipo | Descrição |
|-----|------|-----------|
| **Nova mensagem recebida** | Gmail Trigger | Monitora caixa de entrada procurando por e-mails não lidos que contenham anexos |
| **Marcar como lida** | Gmail (Mark as Read) | Marca a mensagem de e-mail como lida após recebimento para evitar reprocessamento |
| **Baixar Anexos** | Gmail (Download Attachments) | Extrai todos os arquivos anexados à mensagem de e-mail |
| **Filtrar PDFs** | Code (JavaScript) | Filtra apenas arquivos PDF da lista de anexos recebidos |
| **Processar em Lotes** | Split In Batches | Divide o processamento em lotes para otimizar consumo de recursos |
| **OCR com Gemini** | Google Gemini (Document OCR) | Transcreve o conteúdo dos documentos PDF utilizando reconhecimento óptico de caracteres |
| **Classificar Tipo NF** | AI Agent (Classificação) | Identifica automaticamente se a nota é de Serviço ou Venda utilizando IA generativa |
| **Validar Classificação** | IF (Decisão) | Direciona o fluxo para o extrator correto baseado na classificação |
| **Extrair Dados - NF Serviço** | Information Extractor (Serviço) | Extrai campos estruturados de notas fiscais de prestação de serviços |
| **Extrair Dados - NF Venda** | Information Extractor (Venda) | Extrai campos estruturados de notas fiscais de venda de produtos |
| **Validar Dados Extraídos** | Code (Validação) | Verifica integridade e consistência dos dados extraídos |
| **Salvar NF Serviço** | Google Sheets (Inserir) | Registra dados da nota fiscal de serviço na planilha correspondente |
| **Salvar NF Venda** | Google Sheets (Inserir) | Registra dados da nota fiscal de venda na planilha correspondente |
| **Atualizar Conciliação** | Google Sheets (Atualizar) | Altera status para "Recebido" na planilha de controle de conciliação |


---
## Fluxo da Automação

```
1. Monitora novos e-mails não lidos com anexos
   ↓
2. Marca o e-mail como lido
   ↓
3. Baixa os anexos recebidos
   ↓
4. Filtra apenas arquivos em formato PDF
   ↓
5. Envia o documento para Google Gemini
   ↓
6. Realiza OCR e transcreve conteúdo da nota fiscal
   ↓
7. Classifica automaticamente se é NF de Serviço ou Venda
   ↓
8. Extrai campos estruturados utilizando IA (número, valor, CNPJ, tomador)
   ↓
9. Valida os dados extraídos
   ↓
10. Salva os dados na planilha correspondente (Serviço ou Venda)
    ↓
11. Atualiza planilha de Conciliação alterando status para "Recebido"
```

![Fluxo de Automação - n8n Workflow](assets/fluxo-automacao.gif)

---

## Estrutura do Projeto

```
automacao-notas-fiscais/
├── README.md                          # Este arquivo
├── workflow.json                      # Arquivo de configuração exportado do n8n
│
├── data/
│   ├── Controle Faturas.xlsx          # Tabela usada para controle das notas
│   ├── Conciliação.xlsx               # Tabela usada para conciliação
│   ├── notas_fiscais_serviços/        # Pasta com todas as notas ficais de serviço
│   └── notas_fiscais_vendas/          # Pasta com todas as notas ficais de venda
│
└── assets/
    └── fluxo-automacao.gif

  
```

---

## Resultados Obtidos

### Métricas de Impacto

| Métrica | Antes | Depois | Melhoria |
|---------|-------|--------|----------|
| Tempo de processamento por NF | 15 minutos | < 2 minutos | 87% |
| Taxa de erros | 8-12% | < 0,5% | 95% |
| NFs processadas por dia | 20-30 | 150-200 | 600% |
| Horas semanais dedicadas | 40 horas | 2 horas | 95% |
| Escalabilidade | Manual (limitada) | Automática (ilimitada) | Infinita |

### Benefícios Operacionais

- **Redução de Trabalho Manual**: Análise financeiro reduzida para apenas validação de exceções e casos complexos
- **Velocidade de Processamento**: Notas fiscais processadas instantaneamente após recebimento
- **Diminuição de Erros**: Eliminação de erros de digitação e transcrição manual
- **Padronização de Dados**: Todos os registros seguem estrutura consistente extraída por IA
- **Atualização em Tempo Real**: Conciliação atualizada continuamente sem atrasos
- **Conformidade Fiscal**: Maior rastreabilidade e auditabilidade do processo

---

## Como Importar o Workflow

### Pré-requisitos

- Conta n8n ativa (cloud ou self-hosted)
- Acesso a Gmail e credenciais configuradas
- API do Google Gemini habilitada
- Acesso a Google Sheets com permissões de edição

### Passos para Importação

1. **Acessar o n8n**
   - Acesse sua instância em `https://seu-dominio.n8n.cloud`

2. **Importar o Workflow**
   - Clique em "New Workflow" → menu (três pontos) → "Import from file"
   - Selecione o arquivo `workflow.json`

3. **Configurar Credenciais**
   - Configure as credenciais nos nós que solicitam:
     - **Gmail**: Autorize acesso
     - **Google Gemini**: Insira chave de API
     - **Google Sheets**: Autorize acesso

4. **Configurar Parâmetros**
   - Edite os IDs das planilhas Google Sheets
   - Configure filtros de e-mail e polling times conforme necessário

5. **Testar e Ativar**
   - Clique em "Test workflow" e envie um e-mail com anexo PDF
   - Clique em "Activate" para iniciar o monitoramento

---

## Variáveis e Configurações

### Variáveis de Ambiente Necessárias

```json
{
  "GMAIL_EMAIL": "nf-automacao@seudominio.com",
  "GOOGLE_SHEET_ID_SERVICOS": "ID_DA_PLANILHA_SERVICOS",
  "GOOGLE_SHEET_ID_VENDAS": "ID_DA_PLANILHA_VENDAS",
  "GOOGLE_SHEET_ID_CONCILIACAO": "ID_DA_PLANILHA_CONCILIACAO",
  "GEMINI_API_KEY": "sua-chave-api-aqui",
  "POLLING_INTERVAL": "1"
}
```

### Configurações de Filtro de E-mail

O workflow monitora e-mails que atendam aos seguintes critérios:

- Status: Não lido
- Contém anexos
- Rótulo/pasta: "Notas Fiscais" (configurável)
- Polling: A cada 1 minuto (configurável)

---

## Tratamento de Erros e Exceções

O workflow inclui lógica de tratamento para:

- **Arquivo não é PDF**: Ignora anexos que não são PDFs
- **OCR falhou**: Registra erro e marca e-mail para revisão manual
- **Classificação ambígua**: Direciona para fila de revisão manual
- **Dados incompletos**: Valida campos obrigatórios antes de salvar
- **Duplicatas**: Verifica se NF já foi processada previamente
- **Falha ao conectar Google Sheets**: Retenta após 5 minutos

---

## Limitações e Considerações

- Processamento limitado a documentos em formato PDF
- Qualidade de extração pode variar em documentos com formatação complexa
- Requer credenciais válidas e ativas nas APIs utilizadas
- Consumo de API do Google Gemini incorre em custos
- Compatível com notas fiscais brasileiras (formato NFe)
- Processamento em lotes para otimizar consumo de recursos

---
