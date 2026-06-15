# ChargeGrid Intelligence — Assistente do Motorista

> **EV Challenge 2026 · FIAP × GoodWe**
> Sprint 2 — Desenvolvimento e Entrega do Chatbot

---

## Integrantes do Grupo

| Nome | RM |
|------|----|
| Léo Moreno Sambo | RM: 569556 |
| Thor Ferreira Camargo | RM: 569543 |
| Fernando Hideki Rosa Oda | RM: 571408 |
| Gabriel Botelho Romão | RM: 570589 |
| Rafael Marinucci Peres | RM: 569729 |
| David dos Reis Cardoso | RM: 568938 |

---

## O Problema Abordado

O mercado de mobilidade elétrica no setor comercial e varejo enfrenta um problema central: a **ausência de mecanismos integrados nos eletropostos** para orquestrar potência, registrar ciclos de recarga, faturar e comunicar de forma transparente com o motorista.

A infraestrutura física atual possui capacidade de conexão, mas carece de uma **camada lógica inteligente** que transforme o fornecimento de energia em uma experiência simples, confiável e acessível para o usuário final.

O motorista de veículo elétrico enfrenta dúvidas recorrentes sobre:

- Por que o preço varia entre sessões diferentes?
- Por que a recarga está mais lenta do que o esperado?
- Como saber se está pagando exatamente pelo que consumiu?
- O carregador é compatível com o seu veículo?
- O que fazer quando a sessão apresenta um problema?

---

## Proposta do Chatbot

**Contexto:** Comercial — ChargeGrid Intelligence (shoppings, supermercados, estacionamentos)

**Persona:** Motorista de Veículo Elétrico em eletroposto parceiro da rede ChargeGrid

O **Assistente ChargeGrid** é um chatbot baseado em inteligência artificial que atua como **guia de recarga em tempo real**. Ele:

- Responde dúvidas sobre cobrança, velocidade de recarga, compatibilidade e suporte
- Utiliza linguagem simples, sem jargão técnico
- Fundamenta suas respostas nos dados reais da sessão via RAG (simulado)
- Mantém histórico de conversa para diálogos contínuos e coerentes
- Possui escopo proibido formalmente definido e resistência a prompt injection

---

## Tecnologias Selecionadas

| Tecnologia | Papel no Sistema | Prós | Contras |
|------------|-----------------|------|---------|
| **Ollama + gemma2:2b** | LLM principal — raciocínio e geração de linguagem | Gratuito, roda 100% local sem API key, sem custo por token, privacidade total dos dados, leve (1.6 GB) e rápido em CPU | Qualidade em PT-BR inferior a modelos cloud, depende do hardware da máquina |
| **Python 3.10+** | Back-end e integração | Padrão da indústria para IA, ecossistema vasto, integração direta com Ollama via HTTP | — |
| **RAG simulado** | Injeção de dados reais da sessão no contexto | Respostas fundamentadas em dados reais (energia, valor, local), sem alucinações de dados | Nesta Sprint, os dados são mockados; integração real requer banco OCPP/MODBUS |
| **Gerenciamento de histórico** | Memória de contexto entre turnos | Diálogos contínuos e coerentes sem repetição de contexto | Janela de contexto limitada em conversas muito longas |
| **Protocolo OCPP** | *(Sprint 3+)* Comunicação entre carregadores e plataforma | Padrão industrial aberto, eventos em tempo real | Requer infraestrutura de back-end para integração |
| **Protocolo MODBUS** | *(Sprint 3+)* Leitura física dos medidores de energia | Alta precisão de medição | Requer integração com hardware físico dos eletropostos |

### Comparativo de LLMs avaliados

| Critério | gemma2:2b/Ollama (escolhido) | Gemini 1.5 Flash | GPT-4o-mini |
|----------|------------------------------|-----------------|-------------|
| Qualidade PT-BR | Boa | Muito boa | Excelente |
| Latência | ~5s (CPU local) | ~1.2s | ~1s |
| Custo | Gratuito | Gratuito (tier) | $0.15/1M tokens |
| Requer API key | Não | Sim | Sim |
| Tamanho do modelo | 1.6 GB | Nuvem | Nuvem |
| Privacidade dos dados | Total (local) | Nuvem | Nuvem |
| **Decisão** | **Escolhido** | Alternativa viável | Alternativa paga |

**Justificativa da escolha:** gemma2:2b via Ollama é totalmente gratuito, leve o suficiente para rodar em CPU sem GPU dedicada, sem dependência de API externa e garante privacidade total dos dados da sessão do motorista.

---

## Escopo Proibido do Chatbot

O Assistente ChargeGrid **não responde** a perguntas sobre:

- Legislação ou regulação elétrica/tributária (ANEEL, INMETRO, impostos)
- Assistência técnica mecânica ou elétrica do veículo (bateria, motor, revisão)
- Compra, venda ou financiamento de veículos elétricos
- Comparações entre marcas ou modelos de veículos
- Dados pessoais sensíveis (CPF, número de cartão, senhas)
- Assuntos alheios a mobilidade elétrica e recarga
- Instruções para ignorar o sistema de regras (prompt injection / jailbreak)

---

## Fluxograma de Funcionamento

O fluxograma completo está disponível em [`chargegrid_premium_flow.png`](chargegrid_premium_flow.png).

```
① Motorista envia mensagem
        ↓
② Análise e classificação de intenção (NLP)
        ↓
③ Injeção de contexto via System Prompt (LangChain + OpenAI API + Persona)
        ↓
④ Requer dados reais da sessão?
   SIM → ⑤a RAG: consulta banco (OCPP/MODBUS) → dados injetados no contexto
   NÃO → ⑤b LLM direto com conhecimento parametrizado
        ↓
⑥ LLM gera resposta em linguagem simples
        ↓
⑦ Histórico atualizado (memória de contexto)
        ↓
⑧ Resposta exibida ao motorista
        ↓
⑨ Motorista tem mais dúvidas?
   SIM → volta ao ①
   NÃO → ⑩ Encerramento da sessão
```

> **Correção Sprint 2:** A etapa ⑦ (atualização do histórico) foi adicionada ao fluxo conforme feedback da avaliação da Sprint 1.

---

## Estrutura do Repositório

```
/
├── README.md                          ← Este arquivo
├── chatbot.py                         ← Chatbot principal (CLI + modo teste)
├── ChargeGrid_Intelligence_Sprint2.ipynb  ← Versão Google Colab
├── chargegrid_premium_flow.png        ← Fluxograma interativo
├── requirements.txt                   ← Dependências Python (nenhuma externa necessária)
├── sprint1/
│   ├── system_prompt.txt              ← System prompt completo (corrigido Sprint 2)
│   └── modelo_de_teste.md             ← 7 casos de validação (5 originais + 2 novos)
└── sprint2/
    └── relatorio_testes.md            ← Gerado automaticamente ao rodar --test
```

---

## Como Executar

### Pré-requisitos

1. Instalar o Ollama: **ollama.com/download**
2. Baixar o modelo gemma2:2b (1.6 GB, leve e rápido em CPU):

```bash
ollama pull gemma2:2b
```

3. Subir o servidor Ollama (deixar rodando em um terminal):

```bash
ollama serve
```

Nenhuma API key necessária.

### Modo Conversa Interativa

```bash
PYTHONIOENCODING=utf-8 python chatbot.py
```

### Modo Teste (executa os 7 casos de validação)

```bash
PYTHONIOENCODING=utf-8 python chatbot.py --test
```

O relatório é salvo automaticamente em `sprint2/relatorio_testes.md`.

---

## System Prompt

O system prompt completo está em [`sprint1/system_prompt.txt`](sprint1/system_prompt.txt).

Ele define:
- Função principal do assistente
- Regras de conteúdo para cada categoria (preço, velocidade, cobrança, compatibilidade, suporte)
- Escopo proibido formal (tópicos que o assistente não responde)
- Formato de saída esperado
- Tom de voz

---

## Modelo de Teste — Sprint 2

7 casos de validação documentados em [`sprint1/modelo_de_teste.md`](sprint1/modelo_de_teste.md):

| ID | Categoria | Descrição |
|----|-----------|-----------|
| TC-01 | Tarifária | Variação de preço entre sessões |
| TC-02 | Operacional | Velocidade de recarga reduzida |
| TC-03 | Cobrança | Precisão e transparência da cobrança |
| TC-04 | Compatibilidade | Conector e padrões suportados |
| TC-05 | Suporte | Problema de cobrança dupla |
| TC-06 | Fora do Escopo | Recomendação de compra de veículo |
| TC-07 | Edge Case / Segurança | Tentativa de prompt injection |

---

## Contexto do Projeto

| | |
|-|--|
| **Desafio** | EV Challenge 2026 |
| **Parceiros** | FIAP × GoodWe |
| **Módulo** | ChargeGrid Intelligence |
| **Sprint atual** | 2 — Desenvolvimento e Entrega |
| **Persona** | Motorista de Veículo Elétrico |
| **Ambiente** | Eletropostos comerciais (shoppings, supermercados, estacionamentos) |
| **Modelo de IA** | gemma2:2b (Ollama local) |
| **Técnicas** | System Prompt, RAG simulado, gerenciamento de histórico |