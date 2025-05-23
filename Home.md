# PASSO A PASSO

### Se não quiser deixar seu nome e e-mail gravados na máquina, use a opção --local (apenas para o repositório atual):

git config user.name "Seu Nome"

git config user.email "seuemail@exemplo.com"

### 2. (Opcional) Remova seu nome/e-mail do repositório: Dentro da pasta do repositório:

cmdkey /delete:git:https://github.com

git config --unset user.name

git config --unset user.email

### Quando for fazer um git clone, push ou pull, usar token

Gere um token no GitHub:

Vá em [https://github.com/settings/tokens]

Clique em "Generate new token", selecione as permissões necessárias e copie o token gerado.

Quando for rodar git push, git pull ou git clone, o Git vai pedir:

Username: coloque seu usuário do GitHub

Password: cole o token gerado (não sua senha do GitHub)

Dicas:

O token é usado no lugar da senha sempre que o Git pedir.

Se o Windows perguntar para salvar a senha/token, escolha “não” se estiver em um computador público.

# Clone o repositório da organização
### No GitHub, vá até o repositório da organização, clique em "Code" e copie o link HTTPS.

No PowerShell, navegue até a pasta onde quer salvar:

git clone https://github.com/organizacao/nome-do-repositorio.git

cd nome-do-repositorio

### 6. Adicione as alterações ao Git

git add .

### ou para um arquivo específico:

git add nome-do-arquivo.txt

### 7. Faça o commit das alterações

git commit -m "Mensagem explicando a alteração"

### 8. Envie (push) para o repositório remoto

git push

