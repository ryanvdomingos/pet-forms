# Arquivo: backend/Dockerfile

# 1. Use a imagem oficial do Python 3.12 (versão "slim" é mais leve)
FROM python:3.12-slim

# 2. Defina o diretório de trabalho dentro do container
WORKDIR /app

# 3. Copie o arquivo de requisitos
COPY requirements.txt .

# 4. Instale as dependências
# (Usamos --no-cache-dir para manter a imagem leve)
RUN pip install --no-cache-dir -r requirements.txt

# 5. Copie o resto do código do backend para o container
COPY . .

# 6. Exponha a porta que o Flask vai usar
EXPOSE 5000

# 7. O comando para rodar a aplicação (usando Flask)
CMD ["flask", "run"]