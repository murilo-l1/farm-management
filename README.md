# QuantaPlanta — Gestão financeira para pequenos produtores rurais

[![CI](https://github.com/murilo-l1/farm-management/actions/workflows/ci.yml/badge.svg)](https://github.com/murilo-l1/farm-management/actions/workflows/ci.yml)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)](LICENSE)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![Spring Boot 4](https://img.shields.io/badge/Spring%20Boot-4.0-6DB33F)
![Vue 3](https://img.shields.io/badge/Vue-3-42b883)
![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-336791)

Sistema web de gestão financeira para pequenos produtores rurais, com foco na olericultura. Cada receita ou despesa é vinculada a um **ciclo produtivo**, e o resultado é apurado **por ciclo**, sem exigir cadastros contábeis, fiscais ou patrimoniais prévios.

## Sobre o trabalho

Projeto desenvolvido como Trabalho de Conclusão de Curso do Bacharelado em Ciência da Computação da **UTFPR — campus Ponta Grossa**, aprovado em 29/10/2026.

> **Sistema de Gestão Financeira para Pequenos Produtores Rurais**
> Murilo Lusvarghi Garcia · Orientador: Prof. Dr. Vinícius Camargo Andrade · Coorientador: Prof. Dr. Richard Duarte Ribeiro

- **Problema:** o pequeno produtor ainda controla receitas e despesas em papel ou planilhas soltas, e as ferramentas comerciais ou exigem cadastros pensados para grandes propriedades ou apuram o resultado por mês do ano civil, o que dissolve o resultado de cultivos curtos e sobrepostos.
- **Método:** *Design Science Research Methodology* (DSRM). Os requisitos vieram de um mapeamento sistemático da literatura, de entrevistas com produtores de olerícolas, da inspeção de ferramentas comerciais (Aegro, MyFarm, eProdutor) e do recorte legal de agricultor familiar.
- **Avaliação:** questionário baseado no TAM 3 (17 afirmações, escala de 5 pontos), aplicado ao protótipo (4 produtores) e à versão final (6 produtores). A média geral subiu de **3,72** para **4,59**, e as respostas com nota 4 ou 5 passaram de 61,8% para **94,1%**.

### Funcionalidades

| Módulo | O que faz |
|---|---|
| Ciclo produtivo | Registro de cultivos (planejamento → ativo → colheita → finalizado) com indicadores recalculados a cada lançamento: ROI, progresso e saúde do ciclo |
| Transações | Receitas e despesas sempre vinculadas a um ciclo, com detalhamento dos insumos consumidos |
| Insumos e categorias | Catálogo de insumos; categorias padrão criadas automaticamente no cadastro da conta |
| Parceiros | Fornecedores e compradores com validação de CPF/CNPJ |
| Dashboard | Despesas por categoria, desempenho orçamentário por ciclo e fluxo de caixa mensal |
| Conta | Cadastro, login (JWT em cookie HttpOnly) e perfil do usuário; interface adaptada ao celular |

## Como rodar

**Pré-requisitos:** Java 21, Node.js 20+ e Docker.

```bash
# 1. Banco de dados (PostgreSQL na porta 15435, já com schema e dados de exemplo)
docker compose -f docker/docker-compose.yaml up -d

# 2. Configuração local da API (arquivo ignorado pelo git)
cp src/main/resources/application-local.properties.example src/main/resources/application-local.properties

# 3. API — http://localhost:8080 (Swagger em /swagger-ui.html)
./gradlew bootRun            # no Windows: gradlew.bat bootRun

# 4. Frontend — http://localhost:8081 (em outro terminal)
cd frontend
npm install
npm run dev
```

Acesse **http://localhost:8081** e entre com uma das contas de exemplo:

| E-mail | Senha | Conteúdo |
|---|---|---|
| `demo@quantaplanta.com` | `quanta123` | Conta de demonstração com ciclos e transações |
| `teste@email.com` | `teste123` | Dados de teste para desenvolvimento |

> O schema do banco é criado pelos scripts em `docker/init/` apenas na **primeira** subida do volume. Se você alterar o `init.sql`, recrie o volume: `docker compose -f docker/docker-compose.yaml down -v` e suba de novo.

## Tecnologias

- **Backend:** Java 21, Spring Boot 4 (Web, Security, Data JPA), MapStruct, Lombok, Flyway, SpringDoc OpenAPI
- **Frontend:** Vue 3 + TypeScript, Vite, PrimeVue, Tailwind CSS, Chart.js, Pinia
- **Banco:** PostgreSQL 18

```
├── src/main/java/com/dev/farmmanager   API: controller → usecase → service → repository → entity
├── src/main/resources/db/migration     Migrations Flyway (usadas em produção)
├── frontend/                           SPA em Vue 3
├── docker/                             Banco local e scripts de inicialização (init.sql, dados de exemplo)
└── docs/                               Guias de deploy (Railway, Cloud Run)
```

## Como contribuir

O projeto está aberto para a comunidade acadêmica da UTFPR e para qualquer pessoa interessada em estendê-lo. Leia o [guia de contribuição](CONTRIBUTING.md) antes de abrir um pull request. A seção *Trabalhos Futuros* do TCC virou o [roadmap](CONTRIBUTING.md#roadmap) do projeto e é um bom ponto de partida.

## Licença

Código distribuído sob a [licença MIT](LICENSE). O texto do TCC é licenciado separadamente sob CC BY-NC 4.0.
