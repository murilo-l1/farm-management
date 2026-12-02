# Guia de contribuição

Obrigado pelo interesse em contribuir com o QuantaPlanta! Este projeto nasceu como TCC na UTFPR e está aberto para que outros estudantes, professores e interessados o estendam. Ao participar, você concorda com o [Código de Conduta](CODE_OF_CONDUCT.md).

## Fluxo de trabalho

1. Procure uma [issue](https://github.com/murilo-l1/farm-management/issues) existente ou abra uma nova descrevendo o problema ou a proposta. Para mudanças grandes (nova entidade, mudança de schema, novo módulo), discuta na issue **antes** de começar.
2. Faça um fork do repositório e crie uma branch a partir da `main`:
   - `feat/<descricao-curta>` para funcionalidades
   - `fix/<descricao-curta>` para correções
   - `docs/<descricao-curta>` para documentação
3. Rode o projeto localmente seguindo o [README](README.md#como-rodar).
4. Faça commits pequenos no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), como já é feito no histórico:
   `feat: filtro por categoria no dashboard`, `fix: cálculo do ROI com ciclo sem receitas`.
5. Abra o pull request para a `main` preenchendo o template. O CI precisa passar e ao menos uma revisão é necessária antes do merge.

## Arquitetura do backend

Camadas: **Controller → Usecase (interface) → Service (implementação) → Repository → Entity**.

- **Controller:** expõe os endpoints REST e delega para as interfaces de usecase.
- **Usecase:** interfaces separadas em `*Command` (escrita) e `*Fetch` (leitura).
- **Service:** implementa os usecases e concentra as regras de negócio.
- **Repository:** interfaces Spring Data JPA.
- **Domain:** entidades (`entity`), DTOs (`dto`), payloads de requisição (`payload`) e enums (`enumeration`).
- **Mapper:** MapStruct para conversão entidade ↔ DTO. Para entidades com relacionamentos, siga o padrão de `mapper/ItemMapper.java`.

### Convenções

- **DTOs e Payloads são `record`**; as demais classes continuam como `class`.
- As validações do Payload devem refletir as restrições da entidade correspondente.
- Toda entidade estende `AbstractEntity` (`id`, `createdAt`, `updatedAt`).
- **`@Transactional` fica na camada de usecase** (`*CommandImpl` / `*FetchImpl`), não no service. Como `spring.jpa.open-in-view=false`, o mapper acessa associações lazy fora do service; sem a transação no usecase, ocorre `LazyInitializationException`.
- Todo dado pertence a um usuário: consultas e escritas devem sempre filtrar pelo usuário autenticado.
- Parâmetros opcionais no controller usam `@RequestParam(required = false)`; datas usam `@DateTimeFormat(iso = DateTimeFormat.ISO.DATE)`.

### Mensagens de erro

- Mensagens em **português**, declaradas como constantes em `exception/handler/message/ErrorMessage.java`.
- Cada exceção tem sua mensagem fixa e não recebe parâmetros. O status HTTP vem da classe que ela estende (ex.: `UserNotFoundException extends NotFoundException`).
- Para mensagens dinâmicas, use um método `static` em `ErrorMessage` e passe o resultado ao `super(...)`, como em `CropCycleHasTransactionsException`.

### Banco de dados

O Hibernate roda com `ddl-auto=validate`, então o schema nunca é gerado pelo código. Toda mudança de schema exige **duas** alterações no mesmo PR:

1. `docker/init/init.sql`, usado no ambiente local (recrie o volume com `docker compose -f docker/docker-compose.yaml down -v`).
2. Uma nova migration `src/main/resources/db/migration/V<n>__descricao.sql`, usada em produção. Nunca edite uma migration já existente.

Enums nativos do PostgreSQL são mapeados com `@Enumerated(EnumType.STRING)` + `@JdbcType(PostgreSQLEnumJdbcType.class)`, e o `CREATE TYPE` precisa vir antes da tabela que o usa.

## Frontend

O frontend fica em `frontend/` (Vue 3 + TypeScript + PrimeVue). Antes de abrir o PR, garanta que `npm run build` passa sem erros de tipo. Reaproveite os componentes existentes (ex.: o wrapper de `DataTable`) e mantenha a interface utilizável no celular.

## Roadmap

Funcionalidades e estudos identificados no TCC e ainda não realizados. Todos são bons candidatos a contribuição ou a novos trabalhos acadêmicos:

| Funcionalidade | Origem |
|---|---|
| Fluxo de caixa mensal em gráfico de barras | Avaliação da versão final |
| Indicar que o valor lançado se refere à área total do ciclo, com custo por unidade de área | Avaliação da versão final |
| Separar categorias de insumos e de transações, incluindo arrendamento entre as categorias padrão | Avaliação da versão final |
| Cadastro de propriedades ou áreas, com vínculo dos ciclos a cada uma | Avaliação da versão final |
| Data de vencimento e aviso de prazo nos lançamentos pendentes | Entrevista com produtores |
| Anexo de comprovante ao lançamento | Entrevista com produtores |
| Integração com Open Finance para conciliação automática de boletos | Entrevista com produtores |
| Controle de estoque de insumos com reaproveitamento entre ciclos | Projeto do sistema |
| Cadastro de transações por chatbot em linguagem natural no WhatsApp | Projeto do sistema |
| Emissão de Nota Fiscal eletrônica | Projeto do sistema |
| Distribuição como aplicativo instalável no celular (PWA) | Avaliação do protótipo |
| Apuração de culturas perenes, como frutíferas | Avaliação da versão final |
| Análise das causas de lucro ou prejuízo de cada ciclo, possivelmente com IA | Limitação identificada |

Estudos que dependem de pesquisa de campo: implantação durante um ciclo produtivo completo, avaliação com mais produtores, de outros municípios e culturas, e uso em pomares já em produção.

## Dúvidas

Abra uma issue com a label `question`.
