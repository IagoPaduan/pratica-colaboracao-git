# Prática de Colaboração com Git e GitHub

> Repositório criado para praticar fluxo de trabalho colaborativo, formatação Markdown, commits organizados, Issues e Pull Requests via **GitHub.dev**.

## Objetivo
Simular a rotina de um projeto real em equipe, testando:

## Pré-requisitos
* Conta ativa no GitHub
* Navegador moderno para acesso ao GitHub.dev

- [x] Criação de repositório público
- [x] Edição de documentação com GitHub.dev
- [ ] Adição de colaboradores
- [ ] Abertura e fechamento de Issues
- [ ] Criação e aprovação de Pull Requests

## Padrão de Commits
Para manter o histórico limpo, utilizamos os seguintes prefixos:

| Prefixo | Quando usar | Exemplo |
| :--- | :--- | :--- |
| `docs:` | Mudanças em documentação | `docs: estrutura inicial do README` |
| `feat:` | Nova funcionalidade | `feat: adiciona script de boas-vindas` |
| `fix:` | Correção de bug | `fix: corrige erro de digitação` |

## Exemplo de Código
```python
def saudacao(nome: str) -> str:
    return f"Olá, {nome}! Bem-vindo ao projeto colaborativo."

print(saudacao("Iago"))
