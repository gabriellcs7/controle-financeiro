# 💰 Controle Financeiro

Uma aplicação em linha de comando (CLI) simples e eficiente desenvolvida em **Python** para controle de finanças pessoais. Permite gerenciar receitas e despesas, categorizar gastos, emitir relatórios mensais e acompanhar o saldo disponível em tempo real, com persistência automática em arquivos JSON e sem dependências externas.

[![GitHub](https://img.shields.io/badge/GitHub-gabriellcs7%2Fcontrole--financeiro-181717?logo=github&logoColor=white)](https://github.com/gabriellcs7/controle-financeiro)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Persistência](https://img.shields.io/badge/Armazenamento-JSON-orange?logo=json&logoColor=white)
![Dependências](https://img.shields.io/badge/Depend%C3%AAncias-Zero%20(Standard%20Library)-brightgreen)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-yellow)

---

## 📌 Funcionalidades

- **Registro de Receitas e Despesas:**
  - Cadastro de descrição com validação (impede campos vazios ou apenas numéricos).
  - Entrada de valor flexível com suporte a vírgula ou ponto (`150,50` ou `150.50`), com validação defensiva contra números negativos ou infinitos.
  - Preenchimento automático da data no formato `DD/MM/AAAA`.
- **Categorização de Gastos:**
  - Despesas organizadas em 8 categorias essenciais: *Alimentação*, *Transporte*, *Moradia*, *Lazer*, *Saúde*, *Educação*, *Tecnologia* e *Outros*.
- **Consulta de Saldo e Totais:**
  - Exibição consolidada do total de receitas, total de despesas e saldo líquido disponível.
- **Relatório por Categoria:**
  - Totalização e agrupamento das despesas por área, facilitando identificar onde estão os maiores custos.
- **Relatório Mensal Filtrado:**
  - Filtro por mês (1 a 12) e ano (entre 1900 e o ano atual).
  - Exibe receitas e despesas do período selecionado e calcula o saldo exclusivo daquele mês.
- **Edição e Exclusão Granular:**
  - Menus dedicados para alterar valor, descrição ou categoria de registros existentes.
  - Exclusão seletiva de itens por índice numerado.
- **Persistência de Dados em JSON:**
  - Armazenamento automático em `receitas.json` e `despesas.json` com indentação legível e codificação UTF-8 (`ensure_ascii=False`).
  - Tratamento nativo para arquivos inexistentes na primeira inicialização.

---

## 🛠️ Categorias Disponíveis

Ao registrar ou editar uma despesa, você pode classificá-la entre:

| Código | Categoria | Descrição / Exemplos |
| :---: | :--- | :--- |
| **1** | **Alimentação** | Supermercado, restaurantes, lanches e delivery |
| **2** | **Transporte** | Combustível, aplicativo, transporte público e manutenção |
| **3** | **Moradia** | Aluguel, condomínio, energia, água e internet |
| **4** | **Lazer** | Cinema, viagens, passeios e assinaturas de streaming |
| **5** | **Saúde** | Consultas, exames, medicamentos e plano de saúde |
| **6** | **Educação** | Cursos, mensalidades, livros e materiais |
| **7** | **Tecnologia** | Softwares, periféricos, eletrônicos e serviços |
| **8** | **Outros** | Gastos imprevistos e despesas diversas |

---

## 🚀 Como Executar

### Pré-requisitos
- Ter o **Python 3.8** ou superior instalado no seu sistema.
- Não é necessário instalar nenhuma biblioteca adicional via `pip` — o projeto utiliza exclusivamente a biblioteca padrão do Python (`json`, `math`, `datetime`).

### Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/gabriellcs7/controle-financeiro.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd controle-financeiro
   ```

3. **Execute o programa:**
   ```bash
   python main.py
   ```

---

## 💻 Visão Geral dos Menus

### Menu Principal
```text
========== CONTROLE FINANCEIRO ==========
1 - Registrar receita
2 - Registrar despesa
3 - Consultar saldo
4 - Listar movimentações
5 - Relatório por categoria
6 - Excluir dados
7 - Editar dados
8 - Puxar por relatório mensal
9 - Sair
```

### Exemplo de Consulta de Saldo
```text
========== CONSULTAR SALDO ==========
Total de receitas: R$ 3500.00
Total de despesas: R$ 1850.50
Saldo disponível: R$ 1649.50
```

### Exemplo de Relatório por Categoria
```text
========== RELATÓRIO POR CATEGORIA ==========
Alimentação: R$ 620.00
Transporte: R$ 230.50
Moradia: R$ 850.00
Lazer: R$ 150.00
```

---

## 📂 Estrutura de Arquivos

```text
controle-financeiro/
├── LICENSE          # Licença MIT
├── README.md        # Documentação do projeto
├── main.py          # Código-fonte principal com menus e regras de negócio
├── receitas.json    # Base de dados local com receitas cadastradas (gerado ao usar)
└── despesas.json    # Base de dados local com despesas cadastradas (gerado ao usar)
```

### Formato dos Dados Salvos (`JSON`)

**`receitas.json`**:
```json
[
    {
        "descricao": "Salário Mensal",
        "valor": 3500.0,
        "data": "30/11/2026"
    }
]
```

**`despesas.json`**:
```json
[
    {
        "descricao": "Supermercado Semanal",
        "valor": 320.5,
        "categoria": "Alimentação",
        "data": "30/11/2026"
    }
]
```

---

## 🛡️ Validações e Tratamento de Erros

O sistema conta com proteção contra entradas inválidas para garantir a integridade dos dados:
- **Validação de Valor:** Substitui automaticamente vírgulas por pontos (`12,50` vira `12.50`) e rejeita valores zero, negativos, caracteres não numéricos ou valores infinitos (`math.isfinite`).
- **Validação de Descrição:** Rejeita strings vazias e bloqueia descrições compostas unicamente por números.
- **Validação de Datas:** Limita a seleção do mês entre `1` e `12` e o ano entre `1900` e o ano atual no relatório mensal.
- **Navegação Segura:** Caso o usuário digite um índice inexistente nos menus de edição ou exclusão, uma mensagem amigável é exibida sem interromper o fluxo da aplicação.

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👤 Autor

Desenvolvido por **Gabriel Costa** ([@gabriellcs7](https://github.com/gabriellcs7)).