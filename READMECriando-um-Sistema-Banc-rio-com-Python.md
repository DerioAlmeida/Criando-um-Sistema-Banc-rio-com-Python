# Criando-um-Sistema-Banc-rio-com-Python
"Este repositório contém Criando um Sistema Bancário com Python DIO
Etapa 1: Estrutura do Projeto
Crie uma pasta para o projeto:

bash
Copiar
Editar
mkdir sistema-bancario-python
cd sistema-bancario-python
Estrutura sugerida:

css
Copiar
Editar
sistema-bancario-python/
├── banco.py
├── cliente.py
├── conta.py
├── main.py
└── README.md
🧠 Etapa 2: Lógica do Sistema Bancário (exemplo básico com POO)
cliente.py
python
Copiar
Editar
class Cliente:
    def __init__(self, nome, cpf):
        self.nome = nome
        self.cpf = cpf
conta.py
python
Copiar
Editar
class Conta:
    def __init__(self, cliente, saldo=0):
        self.cliente = cliente
        self.saldo = saldo

    def depositar(self, valor):
        self.saldo += valor

    def sacar(self, valor):
        if valor <= self.saldo:
            self.saldo -= valor
        else:
            print("Saldo insuficiente.")

    def extrato(self):
        print(f"Cliente: {self.cliente.nome} | Saldo: R${self.saldo:.2f}")
main.py
python
Copiar
Editar
from cliente import Cliente
from conta import Conta

def main():
    cliente1 = Cliente("João da Silva", "123.456.789-00")
    conta1 = Conta(cliente1)

    conta1.depositar(1000)
    conta1.sacar(300)
    conta1.extrato()

if __name__ == "__main__":
    main()
📜 Etapa 3: Criar o README.md
Crie um README.md com uma descrição do projeto:

markdown
Copiar
Editar
# 💰 Sistema Bancário em Python

Este é um sistema bancário simples feito com Python, utilizando Programação Orientada a Objetos.

## Funcionalidades
- Criar cliente
- Criar conta
- Depositar
- Sacar
- Visualizar extrato

## Como executar

```bash
python main.py
yaml
Copiar
Editar

---

## 🗃️ Etapa 4: Git e GitHub

### 1. Iniciar repositório Git:

```bash
git init
2. Criar .gitignore (opcional):
markdown
Copiar
Editar
__pycache__/
*.pyc
3. Fazer o primeiro commit:
bash
Copiar
Editar
git add .
git commit -m "feat: sistema bancário inicial"
4. Criar repositório no GitHub
Acesse github.com, crie um repositório com o nome sistema-bancario-python.

5. Subir para o GitHub:
bash
Copiar
Editar
git remote add origin https://github.com/seu-usuario/sistema-bancario-python.git
git branch -M main
git push -u origin main
✅ Etapa Final: Testar e Melhorar
Algumas ideias de melhoria:

Menu interativo com input() para operações;

Validação de CPF;

Criação de múltiplos clientes e contas;

Armazenar dados em arquivo .json ou banco de dados.
