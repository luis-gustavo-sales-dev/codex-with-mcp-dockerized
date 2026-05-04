# Usamos Node.js para facilitar a instalação via npm
FROM node:20-slim

# Instala git, curl e certificados (necessários para o funcionamento do CLI)
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    ca-certificates \
    && apt-get clean

# Copia o certificado PEM para a pasta de CAs do Linux (renomeando para .crt para o update-ca-certificates reconhecer)
COPY trt.pem /usr/local/share/ca-certificates/trt.crt

# Atualiza a lista de certificados confiáveis do sistema
RUN update-ca-certificates

# Configura o Node.js para também usar este certificado adicional em suas requisições
ENV NODE_EXTRA_CA_CERTS=/usr/local/share/ca-certificates/trt.crt

# Instala o Codex CLI globalmente
RUN npm install -g @openai/codex \
    && rm -rf /var/lib/apt/lists/*

# Definimos o diretório de trabalho onde seu código ficará
WORKDIR /workspace

# O Codex armazena sessões e configs em ~/.codex
# Criamos a pasta para garantir permissões corretas no volume
RUN mkdir -p /root/.codex

# Mantém o container rodando indefinidamente para manipulação via 'docker exec'
CMD ["tail", "-f", "/dev/null"]