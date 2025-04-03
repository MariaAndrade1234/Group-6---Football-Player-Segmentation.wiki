# 🛠️ Configuração do Ambiente

## 1️⃣ Instalando o Git

Se ainda não tem o **Git** instalado, siga os passos:

- **Windows**: Baixe e instale pelo site oficial: [git-scm.com](https://git-scm.com/)
- **Linux (Ubuntu/Debian)**: Use o comando:
  ```sh
  sudo apt update && sudo apt install git -y
  ```
- **MacOS**: Instale via Homebrew:
  ```sh
  brew install git
  ```

Após a instalação, configure seu usuário e e-mail:
```sh
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@example.com"
```
Verifique se o Git foi instalado corretamente:
```sh
git --version
```

## 2️⃣ Clonando o Repositório

Para baixar o código para sua máquina, use:
```sh
git clone https://github.com/seuusuario/repositorio.git
cd repositorio
```

Se for um repositório privado, autentique-se usando uma chave SSH ou um token de acesso.

## 3️⃣ Criando uma Branch
Antes de começar a desenvolver, crie uma nova branch:
```sh
git checkout -b minha-feature
```
Isso evita alterações diretas na branch principal (**main** ou **master**).

## 4️⃣ Instalando Dependências

O projeto usa [Python] e bibliotecas.

- **Crie um ambiente virtual**:
  ```sh
  python -m venv venv
  source venv/bin/activate  # Linux/macOS
  venv\Scripts\activate     # Windows
  ```

- **Instale as dependências**:
  ```sh
  pip install -r requirements.txt
  ```

---

# ⚙️ Variáveis de Ambiente

Algumas funcionalidades exigem variáveis de ambiente. Crie um arquivo **.env** na raiz do projeto e adicione:
```env
API_KEY=suachaveaqui
DB_CONNECTION_STRING=seu_banco_de_dados
```

No código, use a biblioteca `dotenv` para carregar essas variáveis:
```python
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv("API_KEY")
```

---

# 🔄 Enviando suas Alterações

Depois de fazer suas modificações no código:
```sh
git add .
git commit -m "Descrição da alteração"
git push origin minha-feature
```

Agora, vá até o **GitHub** e crie um **Pull Request (PR)** para mesclar sua branch com a principal.

---

# 🚀 Solicitação de Merge (Pull Request)

1. Acesse o repositório no GitHub.
2. Clique em **Pull Requests** → **New Pull Request**.
3. Selecione a branch `minha-feature` para mesclar na `main`.
4. Adicione uma descrição detalhada.
5. Clique em **Create Pull Request**.

A equipe revisará o código antes de aceitar o merge! ✅

---