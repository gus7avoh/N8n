# Análise de Resoluções com n8n

Workflows do **n8n** com agentes de IA que analisam resoluções da **Arsae-MG** em busca de contradições e ambiguidades e geram um relatório.

O projeto dá continuidade ao [Projeto_Adk_resolucoes](https://github.com/gus7avoh/Projeto_Adk_resolucoes), feito antes com o Google ADK. Este repositório guarda as versões criadas ao longo do desenvolvimento.

## Como funciona

1. O workflow detecta documentos no Google Drive.
2. O texto é extraído, dividido em trechos e transformado em embeddings com o Gemini.
3. Os trechos são salvos no Supabase, usado como banco vetorial.
4. O usuário pede a análise pelo chat.
5. Um agente gerenciador aciona os demais e reúne as respostas em um relatório.

Na versão 4, a mais completa das versões funcionais, os agentes são:

| Agente | Papel |
| --- | --- |
| `gerenciador_de_agentes` | Coordena todo o processo |
| `busca_documentos_tool` | Localiza os documentos na base |
| `Contradicao_1` a `Contradicao_5` | Procuram contradições |
| `gerenciador_contradicao_tool` | Compara e filtra as contradições encontradas |
| `Ambiguidade_1` a `Ambiguidade_5` | Procuram ambiguidades |
| `gerenciador_ambiguidade_tool` | Compara e filtra as ambiguidades encontradas |
| `gerar_relatorio_tool` | Escreve o relatório final |

## Tecnologias

- n8n
- Google Gemini, para os agentes e os embeddings
- Supabase, como banco vetorial
- Google Drive, como origem dos documentos
- MCP (Model Context Protocol), nas versões mais recentes

## Como usar

1. No n8n, crie um workflow e escolha **Import from File**.
2. Importe um arquivo de `Resoluções/Versões funcionais/`.
3. Configure as suas credenciais do Google Drive, do Gemini e do Supabase nos nós.
4. Ajuste a pasta do Google Drive e a tabela do Supabase.
5. Abra o chat do workflow e peça a análise.

As credenciais não são incluídas na exportação do n8n, por isso precisam ser configuradas em cada instalação.

## Estrutura

```text
Resoluções/
├── Versões funcionais/   # versões 1 a 4 do projeto
├── Respostas testes/     # respostas geradas nos testes
└── *.json                # experimentos, versões intermediárias e exemplos estudados
```

## Aviso

As análises são geradas por IA e podem conter erros. Elas apoiam a revisão das normas, mas não substituem a avaliação de um especialista.

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
