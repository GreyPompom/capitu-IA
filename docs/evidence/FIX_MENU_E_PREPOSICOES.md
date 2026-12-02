# Correção de menu e preposições

**Base:** `develop` em 02/12/2026  
**Status:** implementação e regressões automatizadas concluídas; aceite visual pendente.  
**Escopo:** corrigir extração de entidade para os atalhos da interface e para
formulações bibliográficas com `por` e `pelo`.

## FM01 Atalhos do menu

**Objetivo:** fazer com que os textos inseridos pelos botões da interface sejam
entendidos pelo backend depois que a pessoa completa a informação solicitada.

### Critérios de aceite

| ID | Entrada | Intenção e entidade esperadas | Resultado observável |
| --- | --- | --- | --- |
| FM01-01 | `Buscar pelo título: Dom Casmurro` | `buscar_por_titulo`; título `Dom Casmurro` | Consulta somente o título, sem incluir `pelo título:`. |
| FM01-02 | `Obras do autor: Machado de Assis` | `buscar_obras_autor`; autor `Machado de Assis` | Consulta somente o autor, sem incluir `autor:`. |
| FM01-03 | `Explorar assunto: ficção científica` | `buscar_por_assunto`; assunto `ficção científica` | Consulta somente o assunto, sem incluir o rótulo do atalho. |
| FM01-04 | `Consultar detalhes do livro: Dom Casmurro` | `consultar_detalhes`; título `Dom Casmurro` | Continua funcionando como regressão. |

## FP01 Preposições em buscas bibliográficas

**Objetivo:** aceitar formulações naturais de busca por autoria sem trocar a
intenção de uma busca por título.

### Critérios de aceite

| ID | Entrada | Intenção e entidade esperadas | Resultado observável |
| --- | --- | --- | --- |
| FP01-01 | `Livros por Machado de Assis` | `buscar_obras_autor`; autor `Machado de Assis` | Consulta obras do autor. |
| FP01-02 | `Obras por Clarice Lispector` | `buscar_obras_autor`; autor `Clarice Lispector` | Consulta obras da autora. |
| FP01-03 | `Livros pelo autor George Orwell` | `buscar_obras_autor`; autor `George Orwell` | Mantém a forma já aceita. |
| FP01-04 | `Buscar pelo título Dom Casmurro` | `buscar_por_titulo`; título `Dom Casmurro` | Não é convertido em busca por autor. |
| FP01-05 | `Mostre livros de um autor` | `buscar_obras_autor`; autor ausente | Pede o nome do autor, sem consultar o catálogo. |

## FT01 Testes e validação

### Critérios de aceite

- Testes unitários verificam intenção e entidade exatas para FM01 e FP01.
- Testes de integração com catálogo controlado verificam a chamada `title`,
  `author`, `subject` ou `details` correta para os quatro atalhos.
- A suíte existente de extração, integração e contrato estático da UI continua
  aprovada.
- Validação humana posterior: no navegador, clicar em cada atalho, completar a
  informação e confirmar resposta sem precisar apagar o texto inserido.

## Fora do escopo desta correção

- Não alterar as quatro intenções do MVP.
- Não adicionar LLM, recomendação personalizada ou busca institucional.
- Não transformar toda ocorrência isolada de `por` em busca por autor; a regra
  só vale no contexto explícito de `livros` ou `obras`.

## Resultado da validação automatizada

Em 02/12/2026, a suíte abaixo foi executada após a correção:

```text
pytest -q tests/test_entity_extraction.py tests/test_chat_integration.py tests/test_static_ui_contract.py
```

Resultado: **60 testes aprovados**. Os cenários FM01, FP01 e a regressão
anterior de `Obras do autor: me liste as obras de machado de assis` passaram.
O último caso confirma que a correção não captura indevidamente um comando mais
longo já suportado.

## Aceite humano pendente

Com o servidor local em execução, clicar em cada atalho do menu, completar a
informação sem apagar o texto inserido e enviar:

1. título: `Dom Casmurro`;
2. autor: `Machado de Assis`;
3. assunto: `ficção científica`;
4. detalhes: `Dom Casmurro`.

O aceite é aprovado se cada resposta consultar o parâmetro limpo e não
apresentar `no_results` causado pelo rótulo do atalho.
