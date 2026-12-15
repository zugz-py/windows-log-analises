# Windows Log Analysis — Investigação SOC

## Objetivo

Investigar eventos de segurança do Windows, identificando falhas e sucessos de autenticação e possíveis atividades suspeitas.

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Visualizador de Eventos | Análise de logs |
| PowerShell | Consulta e extração de eventos |
| CSV | Armazenamento de evidências |
| GitHub | Documentação da investigação |

## Eventos analisados

| ID | Descrição |
|---|---|
| 4624 | Autenticação bem-sucedida |
| 4625 | Falha de autenticação |
| 4634 | Encerramento de sessão |

## Resultados da investigação

| Indicador | Resultado |
|---|---|
| Falhas identificadas | 4 |
| Tipo de logon observado | 2 — Interativo |
| Origem observada | Local |
| Intervalo entre as duas falhas da manhã | 2 segundos |
| Evidências suficientes de ataque | Não identificadas |

## Procedimentos realizados

- Filtragem de eventos de segurança.
- Correlação de eventos.
- Análise de status e substatus.
- Consulta de eventos utilizando PowerShell.
- Exportação e anonimização das evidências.
- Proteção de informações pessoais.

## Evidências

[Arquivo CSV anonimizado](falhas_logon_anonimizado.csv)

## Conclusão

Foram identificadas falhas de autenticação de origem local. Após a análise e correlação dos eventos, não foram encontradas evidências suficientes para caracterizar um ataque.

## Competências desenvolvidas

- Análise de logs.
- Investigação de segurança.
- Correlação de eventos.
- PowerShell.
- Coleta e proteção de evidências.
- Documentação técnica.

**Projeto prático de formação para Analista SOC Júnior.**
