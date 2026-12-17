# Tá Vago 🏨

Sistema desktop de gestão de hospedagem (hotel/motel) feito em **Python**, com interface gráfica em **CustomTkinter** e banco de dados **SQLite**.

O sistema cuida do dia a dia da recepção: cadastro de clientes, controle de quartos e reservas, e login com níveis de acesso diferentes para administrador e recepção.

<!-- Adicione aqui 1 ou 2 prints da tela (arraste a imagem para o editor do GitHub):
![Tela principal](docs/tela-principal.png)
-->

## Funcionalidades

- **Login com nível de acesso**: perfis de administrador e recepção
- **Clientes**: cadastro, consulta e edição
- **Quartos**: categorias, preços e disponibilidade
- **Reservas**: liga cada cliente a um quarto disponível
- **Banco criado automaticamente** na primeira execução

## Tecnologias

| | |
|---|---|
| Linguagem | Python 3 |
| Interface gráfica | CustomTkinter |
| Banco de dados | SQLite 3 |

## Arquitetura

O código é dividido em módulos, separando interface, regras de negócio e acesso a dados:

```
Projeto_tavago/
├── main.py        # Ponto de entrada: cria as tabelas e abre o painel
├── database.py    # Conexão com o SQLite e execução das consultas
├── interface.py   # Painel principal (CustomTkinter)
├── login.py       # Autenticação e cadastro de usuários
├── cliente.py     # Regras de negócio de clientes
├── quarto.py      # Regras de negócio de quartos
└── reserva.py     # Regras de negócio de reservas
```

## Como executar

Pré-requisito: Python 3.10 ou superior.

```bash
git clone https://github.com/Rodolfo-D-Neto/Projeto_tavago.git
cd Projeto_tavago
pip install -r requirements.txt
python main.py
```

O arquivo `ta_vago.db` é criado na primeira execução e fica fora do repositório (`.gitignore`).

## Próximos passos

- [ ] Armazenar senhas com hash (por exemplo, `bcrypt`) em vez de texto puro
- [ ] Iniciar o sistema pela tela de login, em vez de abrir direto como administrador
- [ ] Relatório de ocupação e faturamento
- [ ] Testes automatizados com `pytest`

## O que aprendi

- Modelagem de um banco relacional com entidades ligadas (clientes, quartos, reservas)
- Separação de responsabilidades entre interface, regras de negócio e dados
- Construção de interfaces desktop com CustomTkinter

---

Feito por [Rodolfo](https://github.com/Rodolfo-D-Neto).
