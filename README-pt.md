<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README-zh-TW.md">繁體中文</a> ·
  <a href="README-en.md">English</a> ·
  <a href="README-fr.md">Français</a> ·
  <a href="README-ru.md">Русский</a> ·
  <a href="README-es.md">Español</a> ·
  <strong>Português</strong> ·
  <a href="README-de.md">Deutsch</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar: descubra, verifique e acompanhe o ecossistema de plugins">
</p>

**Descubra plugins DSH, consulte registros de compatibilidade e integre dados do ecossistema às suas ferramentas.**

O DSH Plugin Radar coleta continuamente candidatos a plugins, consolida registros de compatibilidade e publica um catálogo navegável junto com dados legíveis por máquina. Use-o para encontrar plugins ou para alimentar seu próprio marketplace, ferramenta ou diretório comunitário.

**[Explorar plugins](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[Integrar dados](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[Registrar plugin](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## Escolha sua entrada

| O que você quer fazer | Por onde começar |
|---|---|
| Encontrar o plugin ideal | [Site Radar](https://adamplatin123.github.io/dsh-plugin-radar/) com navegação, filtros, destaques e pacotes |
| Ver destaques e pacotes | [Catálogo de destaques e pacotes](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md), curado manualmente |
| Ler registros completos no GitHub | [Catálogo completo](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md) e [catálogo por categoria](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| Integrar dados de compatibilidade | [API de dados e critérios](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| Enviar plugin ou corrigir registro | [Registro comunitário](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md) e [Issues](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| Entender ou manter o Radar | [Motor público](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine) e [guia de arquitetura](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## Estado dos dados

<!-- AUTO:summary:START -->

Snapshot: `20261105T070000Z` · Horário do snapshot: 2026-11-05 15:00:02 UTC+8. Este resumo é gerado automaticamente a partir da agregação dos snapshots mesclados.

| Catálogo localizado e deduplicado por repositório | Quantidade |
|---|---:|
| Total de registros | 13,663 |
| Compatíveis | 8,636 |
| Incompatíveis | 3,479 |
| Pendentes | 1,482 |
| Não testados | 66 |

A soma das quatro faixas equivale ao total do catálogo. Contagens de monitoramento (repositórios removidos ou localizações ambíguas) ficam à parte no [endpoint de status](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json). Evidências detalhadas por versão testada ainda não estão totalmente publicadas.

<!-- AUTO:summary:END -->

## Como interpretar os registros de compatibilidade

O catálogo público mescla várias rodadas históricas; os status são sinais de filtragem e devem ser lidos junto com as instruções de instalação e a versão atual de cada plugin.

| Status | Como interpretar |
|---|---|
| Compatível | Os registros mesclados contêm conclusão de funcionamento em tempo de execução; verifique as evidências de teste para versão e condições específicas |
| Incompatível | Os registros mesclados contêm falha em tempo de execução; pode mudar após atualizações do autor ou do ambiente |
| Pendente | Ainda sem conclusão definitiva; pode envolver problemas do ambiente de teste ou conflito de registros |
| Não testado | Sem cobertura de teste em tempo de execução |

O catálogo plano público ainda não fornece, para cada registro, o commit completo do plugin, versão testada, data/hora e logs. Ponteiros globais de versão não substituem essas evidências individuais, e um registro histórico "compatível" não significa validação na versão mais recente do DSH.

Leia primeiro as instruções de instalação, permissões e desinstalação no repositório original, faça uma validação mínima em ambiente de testes e mantenha um caminho de rollback. Um veredito de execução não equivale a uma auditoria completa de funcionalidade, desempenho ou segurança.

## Como funciona

O Radar reúne registros de testes de produção, linhas de base históricas e registros comunitários em um único modelo de agregação, derivando catálogos, APIs JSON e o site. Destaques curados, pacotes e metadados enriquecidos complementam a vitrine; entradas comunitárias sem cobertura de teste entram como "não testado".

```mermaid
flowchart TB
    subgraph Production["Pipeline de produção · Repo da organização"]
        direction LR
        Discover["Descobrir candidatos<br/>GitHub + npm"]
        Test["Instalação isolada e verificação<br/>Motor de testes fechado"]
        Snapshot["Snapshots por rodada"]
        Discover --> Test --> Snapshot
    end

        History["Snapshots espelhados<br/>Linha de base histórica"]
        Register["Registro PR comunitário"]
        Identity["Mapeamento e resolução<br/>Renomeações · Auditoria de links<br/>Atualização de estrelas"]
        Canonical["Motor de agregação público<br/>Normalização · Deduplicação<br/>Arbitragem de conflitos"]
        History --> Canonical
        Register -->|"Entradas sem cobertura → não testado"| Canonical
        Identity --> Canonical

        Catalog["Catálogo Markdown<br/>Lista completa<br/>Por categoria"]
        Export["JSON público<br/>Estatísticas 4 faixas<br/>Conciliação item a item"]
        Curated["Enriquecimento visual<br/>Destaques · Pacotes<br/>Metadados"]
        Bake["Compilação do site<br/>Detalhes completos<br/>Filtro compatível padrão"]
        Export --> Bake
        Curated --> Bake

    Production -->|"Sincronizar: Org → Este repo"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"Categorias e monitoramento"| Bake
    Catalog --> Readers["Usuários<br/>Contribuidores"]
    Bake -->|"Site Pages"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["Marketplaces<br/>Ferramentas externas"]

    classDef source fill:#eff6ff,stroke:#7aa7e3,color:#163a65
    classDef private fill:#fff3ed,stroke:#da916e,color:#743d24
    classDef core fill:#e8f8f8,stroke:#29a4aa,color:#12535b,stroke-width:2px
    classDef output fill:#f0f4ff,stroke:#879cda,color:#24396d
    classDef audience fill:#f5f6f8,stroke:#a3adbc,color:#334155
    class Discover,Snapshot,History,Register,Identity,Curated source
    class Test private
    class Canonical core
    class Catalog,Export,Bake output
    class Readers,Consumers audience
```

Os motores de descoberta, agregação, renderização e distribuição são open source. O motor de testes em produção ainda não é aberto, portanto a reprodução completa dos testes ainda depende da infraestrutura de produção.

Divisão atual em dois repositórios: o [repositório do pipeline da organização](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins) gera os snapshots, enquanto [este repositório](https://github.com/AdamPlatin123/dsh-plugin-radar) hospeda o registro comunitário, o motor público, os espelhos de dados e o site.

Mais detalhes: [Visão geral e roadmap](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [Arquitetura](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [Contratos de dados](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## Integração de dados do ecossistema

Os endpoints JSON estáticos públicos dispensam chaves de API; recomenda-se cache no consumidor e a disponibilidade depende da hospedagem do GitHub.

- [Status dos dados: ponteiro do snapshot e estatísticas](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [Detalhes dos plugins: repositório, veredito, estrelas e descrição](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

Para integrações contínuas, recomendamos:

- **Cache centralizado**: atualize em segundo plano a partir de cada 15 minutos com jitter aleatório; use requisições condicionais HTTP `ETag` quando disponíveis.
- **Tentativas limitadas**: configure timeouts e backoff exponencial para falhas temporárias, limites ou erros de servidor (até 3 tentativas recomendadas); respeite `Retry-After`.
- **Manter dados válidos**: só substitua o cache após validar os novos dados; em caso de falha, continue servindo o último conjunto válido exibindo a data e o status da atualização.
- **Distribuição em escala**: consumidores de alto volume devem usar cache ou espelho próprio.

O exemplo abaixo demonstra apenas uma leitura única com timeout; integrações contínuas devem adicionar as políticas de cache e fallback acima.

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

Consulte primeiro o pequeno endpoint de status para detectar atualizações; valide o arquivo de detalhes separadamente sem assumir que o mesmo ID de snapshot garanta bytes idênticos. Quando precisar de consistência entre arquivos, fixe ambos no mesmo SHA completo de commit Git e concilie os totais por faixa. Espelhos podem ter atraso; confira a data dos dados ao trocar de fonte.

Essas práticas reduzem requisições repetidas e suavizam falhas breves, sem garantir proteção contra todos os tipos de ataque. Os dados do site Radar são empacotados na compilação, então uma indisponibilidade temporária do JSON público geralmente não afeta a navegação no site publicado.

Veja campos, cache, fallback e atribuição na [documentação completa da API](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md).

## Contribuição e manutenção

- **Registrar plugin**: adicione o topic `dsh-plugin` ao seu repositório público ou envie um PR ao [registro comunitário](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md).
- **Corrigir veredito**: abra uma [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) com a URL do repositório, versão do plugin, versão do DSH e logs reproduzíveis.
- **Manter o motor**: consulte o [guia do motor](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md).
- **Manter o catálogo ou site**: leia as [regras de catalogação](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md), o [guia do site](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md) e o [manual operacional](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md).

## Comunidade

[dshfind.com](https://dshfind.com) reúne materiais de aprendizado de DSH, marketplace de plugins e recursos da comunidade.

Autores, mantenedores e usuários podem entrar no grupo do WeChat "DSH-Plugins Community Group 3":

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="QR Code do WeChat DSH-Plugins Community Group 3, atualizado em 2026-10-16, válido até 2026-10-23"></a>

Atualizado em **2026-10-16**. A imagem indica validade até **2026-10-23**; caso tenha expirado, peça um novo código ao administrador do grupo. Clique na imagem para ver o original.

## Licença e agradecimentos

Código e dados usam a [licença MIT](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE). Ao citar os dados, recomenda-se creditar o DSH Plugin Radar e o respectivo ID do snapshot.

Este é um projeto comunitário sem afiliação oficial à DeepSeek; registros e recomendações não constituem endosso oficial. Obrigado aos autores de plugins, contribuidores e à comunidade DSH.

Agradecimento especial aos participantes do beta fechado do DSH pelo feedback, testes práticos de plugins e relatos de problemas.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="Foto em grupo dos participantes do beta fechado do DSH (lista parcial)">
</p>

*Foto em grupo dos participantes do beta fechado do DSH · Cobre apenas parte dos participantes e não é uma lista completa de contribuidores.*

Se quiser adicionar crédito público ou corrigir agradecimentos, avise-nos por [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) ou PR.
