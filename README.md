# Projeto Python com Ambiente Virtual

Este projeto utiliza um ambiente virtual para isolar as dependências. Siga os passos abaixo para configurar corretamente o ambiente.

## Pré-requisitos

- Python 3.7 ou superior instalado (recomenda-se usar a mesma versão usada no desenvolvimento, ex: Python 3.11)
- `requirements.txt` contendo as bibliotecas necessárias

## Como criar o ambiente virtual

1. **Clone o repositório (caso ainda não tenha feito):**

```bash
git clone https://github.com/usuario/seu-projeto.git
cd seu-projeto
```

2. **Crie um ambiente virtual:**

### Linux/macOS:
```bash
python3 -m venv .venv
```

### Windows:
```powershell
python -m venv .venv
```

> Obs: substitua `python` por `python3.11` ou outro nome, se necessário, dependendo da sua instalação.

3. **Ative o ambiente virtual:**

### Linux/macOS:
```bash
source .venv/bin/activate
```

### Windows (cmd):
```cmd
.venv\Scripts\activate.bat
```

### Windows (PowerShell):
```powershell
.venv\Scripts\Activate.ps1
```

4. **Instale as dependências do projeto:**

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

## Verificando

Para verificar se tudo está instalado corretamente:

```bash
python -m pip list
```

Você deve ver as bibliotecas listadas no `requirements.txt`.

---

##  Desativar o ambiente virtual

Quando terminar, você pode desativar o ambiente com:

```bash
deactivate
```

---

## Observações

- Sempre ative o ambiente virtual antes de rodar seus scripts.
- Para adicionar novas dependências ao projeto:

```bash
pip install nome-da-biblioteca
pip freeze > requirements.txt
```