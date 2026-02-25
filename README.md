# Projeto GitHub API - Atividade 2

Extração de repositórios e seguidores de um usuário GitHub com paginação.

## 📋 Descrição

Este projeto utiliza a API do GitHub para extrair dados completos sobre repositórios e seguidores do usuário **amzn** utilizando paginação.

## 🚀 Como Executar

### Pré-requisitos
- Python 3.7+
- Biblioteca `requests`

### Instalação

1. Clone o repositório:
```bash
git clone https://github.com/Upsetjojos2/Projeto-GitHub-API.git
cd Projeto-GitHub-API
```

2. Crie um ambiente virtual (opcional):
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows
```

3. Instale as dependências:
```bash
pip install requests
```

### Executar

```bash
python Atividade2.py
```

## 📊 Funcionalidades

- ✅ **Busca de Repositórios**: Lista todos os repositórios públicos do usuário 'amzn' com paginação (5 páginas)
- ✅ **Busca de Seguidores**: Extrai dados de TODOS os seguidores usando paginação dinâmica com `while True`
- ✅ **Exibição de Resultados**: Mostra estatísticas e número total de seguidores coletados

## 🔑 Autenticação

Para aumentar os limites de requisições, defina uma variável de ambiente com seu token:

```bash
export GITHUB_TOKEN='seu_token_aqui'
python Atividade2.py
```

## 📖 Estrutura do Projeto

```
Projeto-GitHub-API/
├── Atividade2.py         # Script principal
├── Atividades.ipynb      # Notebook com análises
└── README.md             # Este arquivo
```

## 🔗 Links Úteis

- [Documentação GitHub API](https://docs.github.com/en/rest)
- [Biblioteca Requests](https://docs.python-requests.org/)
- [GitHub CLI](https://cli.github.com/)

---

**Desenvolvido para fins educacionais**
