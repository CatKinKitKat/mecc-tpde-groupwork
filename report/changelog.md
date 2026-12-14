# Changelog — revisão técnica e editor LaTeX (TPDE Grupo 12)

Data: 2026-12-14. Base: `de2af80` + `41b740e`/`3b743b3`.

## chapters/01-resumo-executivo.tex

| Local | Antes | Depois | Motivo |
|---|---|---|---|
| Abertura | "índices Shodan/Censys" | "índices Shodan" | Censys sem suporte |
| Abertura | "o rechecimento de 14/12/2026" | "a nova verificação de 14/12/2026" | Regra de vocabulário |
| Tab. 1.1 | "DNS é histórico/directo" | "DNS é histórico ou direto conforme a classe de interação" | Três classes de interação |
| Tab. 1.1 | "ownership de serviços" | "titularidade de serviços" | Vocabulário |
| Tab. 1.1 | "duas etiquetas CVE" | "206 etiquetas automáticas inferidas por versão; escolheram-se 2 para laboratório" | Fato de evidência |
| Tab. 1.1 | "ExifTool (6 PDFs), Mapa de Pessoal 2026, soma de fornecedores TI, ocupação atual" | "ExifTool (6 PDFs) e ocupação atual de instalações" | Decisão C: remover Mapa/Fornecedores |
| Parágrafo de risco | "O mapa de pessoal citado não foi obtido nesta auditoria" | Removida a referência ao mapa | Decisão C |
| Novo parágrafo | — | Interações diretas (dig ANY, dns3, PDFs ids, páginas, ANOGOV, screenshots, nslookup) | B.8: parágrafo completo no 01 |

## chapters/02-inteligencia-passiva.tex

| Local | Antes | Depois | Motivo |
|---|---|---|---|
| Pegada lógica | "Por isso, substitui-se histórico por observado." | "os endereços podem ser respostas atuais e não apenas histórico" | A. remover nota de revisão |
| Linha temporal | "renovações anuais em outubro desde 2020"; "próxima outubro de 2027" | Emissões 2020-08-31…2026-10-16, validade 2027-05-02, próxima ~abril de 2027 | B.1 |
| Linha temporal | artefacto crt.sh "consultado a 28 de novembro"; CertSpotter 502 | crt.sh 502 em 2026-12-06; 16 linhas/9 serials; data inconsistente; mun-sines sem certificados | B.1 |
| Tabela subdomínios | colunas `l` | `p{}` + `\caption`/`\label{tab:subdominios}` | E |
| Tabela subdomínios | fontes "Oficial, CT, RapidDNS, subfinder" | "subfinder, DNS" / "Oficial, subfinder, DNS" / RapidDNS (3 A + NAT64) | B.2 |
| Tabela subdomínios | "Desconhecido" | "Desconhecido: sem atribuição a serviço municipal" | B.2 |
| Tabela subdomínios | "Rechecido" | "Nova verificação" | Regra de vocabulário |
| Texto | "Marcar arquivo1b..." | "sugerem instâncias de teste ou legadas (inferência)" | A |
| Texto | "deve usar estes factos. Cuidado com..." | "operação atual não foi verificada por HTTP, embora o DNS resolvê-lo" | A |
| Texto | "faltam WHOIS DNS.PT, CT e Wayback" | "não foram consultados; atribuição continua por confirmar" | A |
| Email/DNS | "não foram observados", "Faltam…", "seriam recolhidos" | Achados/limitações: "não consultados", NODATA vs falha, fallback RFC 5321 | A |
| Wire Maze | "indício fraco"; sem datas | "indício moderado"; snapshots 2026-12-06/11-12; 21.465,96 € | B.4 + decisão 2 |
| Negócio | "O Mapa de Pessoal… permanecem não verificados" | Cita `wayback_budget_news_2026` e `trinta_contratos_2026` | A + C |
| Tabela negócio | "Projetos: Portugal 2020 e PRR"; "concurso balnear 2024" | "Portugal 2020, Portugal 2030 e PRR"; sem concurso | B.11 |
| Tabela negócio | Linhas Mapa de Pessoal/Fornecedores TI | Removidas | Decisão C |
| Tabela 2.2 | "13 instalações" | "18 instalações" | B.3 |
| Tabela 2.2 | DOMSU "Rua N.ª Sr.ª dos Remédios"; agenda 2026-11-07; "Posto de Turismo" | "R. B n.º 132"; "Página de Contactos (captura 2026-11-07)"; "Posto de Informação Turística" | B.3 |
| Tabela 2.2 | Edifício Técnico: só boletim 2007 | "Travessa de São Marcos, 7 (Street View, Anexo K); boletim 2007: Rua N.ª Sr.ª dos Remédios" | B.3 |
| Metadados | "resultados ambíguos" | 325/4/3 resultados com queries e alcance | B.10 |
| Vários | "directas" | "diretas" | D |
| Estrutura | 35 linhas com `\\\\` | 0 linhas (perl) | E |

## chapters/03-modelacao-ameacas.tex

| Local | Antes | Depois | Motivo |
|---|---|---|---|
| Hacktivismo | "verificar com fontes \autocite{projetos_sines}" | "contexto não verificado" (sem citação) | B.5 |
| Tabela ativos | M365 → `wayback_contact_2026` | → `dns_extra` | B.5 |
| Tabela ativos | NS ClouDNS → `sines_pt` | Anexos B/C | B.5 |
| Tabela ativos | ANOGOV sem citação | `contratacao` | B.5 |
| Tabela ativos | Domínio/expiração → WHOIS DNS.PT | Anexo B | B.5 |
| Tabela ameaças | colunas `l` | `p{}` + `\caption`/`\label{tab:ameacas}` | E |
| Tabela vetores | colunas `l`; M365 "sem DMARC observado"; Hacktivismo com `projetos_sines` | `p{}` + `\label{tab:vetores}`; "DMARC não consultado"; sem citação | B.5/D |
| CVE rows | 2 células | 5 células (Prob./Impacto/Mitigação) | D |
| Antes das tabelas | sem escala | Frase com Baixa/Média/Alto e critério | D |

## chapters/04-conclusao.tex

| Local | Antes | Depois | Motivo |
|---|---|---|---|
| Tabela mitigação | "Uniformizar DNS"; mapa de pessoal; sem achados | SPF/DMARC/DKIM+MFA, retirar IP interno do SAN, banners SIG, automação (100 dias), monitorizar renovação | D |
| Tabela mitigação | "mapa de pessoal não verificado" | Removido | Decisão C |
| Detecção | "Se o portal continuar ativo..." | "resolve DNS e InternetDB 443 aberto; atividade não verificada" | D |
| Considerações | "A auditoria distinguiu" | "O trabalho distinguiu" | A |
| Considerações | Claims com Mapa/Fornecedores | Só ExifTool e ocupação | C |
| Âmbito | Parágrafo duplicado de interações diretas | Removido, remete para o Resumo Executivo | B.8 |
| Fim | "O despacho de afetação... não foi obtido" | Removido | C |

## chapters/anexos.tex

| Local | Antes | Depois | Motivo |
|---|---|---|---|
| Anexo A | "2026-11-28 a 2026-12-06" | "2026-11-28 a 2026-12-14" + TODO nslookup/prova 185.136.96.88 | B.9 |
| Anexo H | "stdout não disponível" (2) | `% TODO(grupo)` com ficheiro e caminho redigido | D |
| Anexo I | "descarregados das capturas Wayback" | "e, quando aplicável, diretamente de sines.pt" | B.7 |
| Anexo I | Relatório 2010 "(Wayback 20210316043152)" | "(Wayback 20160210-20181112)" | B.7 |
| Anexo I | "(Wayback ID 6614 / sines.pt ID 6613)" | "(Wayback 6613 / sines.pt 6614)" | B.7 |
| Anexo I | "[bytes]" (6) | "TODO(grupo): preencher..." | B.7 |
| Anexo J | "Capturas obtidas na auditoria" | "durante o trabalho" | A |
| Anexo J | Nomes dos 3 autarcas | "(nome redigido)" ×3 | Decisão 5 |
| Anexo K | ev04 "wildcard Sectigo" | "wildcard GlobalSign" | Decisão 4 |

## main.bib

| Local | Antes | Depois | Motivo |
|---|---|---|---|
| Fim | — | Entrada `dns_extra` (snapshots DNS 28/11/2026) | B.5/D (chave nova, só dados existentes) |

## frontmatter/abstracts.tex

| Local | Antes | Depois | Motivo |
|---|---|---|---|
| Resumo/Abstract | "sem validar serviços atuais nem interagir..." | Removido (PT e EN) | E |

## Não aplicado

- **Anexo K, figura ev36**: substituir a foto do utilizador (maio de 2018) por Street View da Rua do Mar, 4. Falta uma captura válida: o Chromium headless encontra o consentimento da Google e não existe panoid/link para esse ponto. Ficou a foto original; se fornecer o link do Street View (ou o panoid), a figura e a legada são atualizáveis.