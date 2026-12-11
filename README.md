# Lakehouse Sísmico

O Databricks Asset Bundle define o job `lakehouse_sismico` no alvo `dev`. O job usa computação serverless e é disparado manualmente. USGS e EMSC podem carregar a Bronze em paralelo. As tarefas Silver escrevem em sequência na tabela `sismos.silver.eventos`, e a Gold atualiza `sismos.gold.terremotos_por_mes` depois das duas.

## Validar, publicar e executar

Use a Databricks CLI em um workspace com serverless e Unity Catalog. A identidade do job precisa de permissão para criar ou acessar e atualizar as tabelas e volumes do catálogo `sismos`, além de permissão para criar o catálogo caso ele ainda não exista. [Instalação da Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli/install)

Na raiz do repositório, autentique o perfil `lakehouse` com a URL do seu workspace. Pule o login se o perfil já estiver autenticado.

```powershell
databricks auth login --host https://SEU-WORKSPACE.cloud.databricks.com --profile lakehouse
databricks bundle validate --profile lakehouse
databricks bundle deploy --profile lakehouse
databricks bundle run --profile lakehouse lakehouse_sismico
```

O alvo `dev` é selecionado por padrão. Cada usuário tem seu próprio job de desenvolvimento. Jobs no mesmo workspace escrevem nas mesmas tabelas e volumes de `sismos`.

## Parâmetros da execução

| Parâmetro | Padrão | Efeito |
| --- | --- | --- |
| `ano` | `2025` | Ano consultado nas duas APIs. Silver e Gold continuam processando o histórico já carregado. |
| `extrair` | `sim` | Use `nao` para carregar a Bronze a partir dos arquivos que já estão na landing. |

Com `extrair=sim`, o compute precisa acessar `earthquake.usgs.gov` e `www.seismicportal.eu`. Se o workspace bloquear esse acesso, crie o volume `sismos.bronze.landing` no Catalog Explorer caso ele ainda não exista. Coloque os GeoJSON de cada fonte em `/Volumes/sismos/bronze/landing/terremotos/<fonte>/ano=AAAA/mes=MM.geojson`, com `fonte` igual a `usgs` ou `emsc`, e execute com `extrair=nao`.

```powershell
databricks bundle run --profile lakehouse --params 'extrair=nao' lakehouse_sismico
```

Os notebooks `01_extract.py` e `02_bronze.py` servem à aula 2. Os arquivos em `Queries/` são exemplos para uso manual.
