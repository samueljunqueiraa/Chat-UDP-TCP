cat << 'EOF' > README.md
# 💬 Chat Multi-Protocolo (UDP & TCP)

Este projeto implementa um sistema de chat funcional utilizando os protocolos de transporte **TCP** (Transmission Control Protocol) e **UDP** (User Datagram Protocol) para demonstrar a comunicação em rede.

---

## 🚀 Funcionalidades
* **Conexão TCP**: Garantia de entrega e ordem das mensagens.
* **Comunicação UDP**: Foco em velocidade e baixa latência.
* **Interface CLI**: Interação direta via terminal.

---

## 🛠️ Tecnologias
* **Linguagem**: Java (Networking API).
* **Protocolos**: TCP/IP e UDP.

---

## 📥 Como Executar
```bash
# Clone o repositório
git clone [https://github.com/samueljunqueiraa/Chat-UDP-TCP.git](https://github.com/samueljunqueiraa/Chat-UDP-TCP.git)

# Compile os arquivos Java
javac *.java

# Execute o Servidor e depois o Cliente
java Servidor
java Cliente
```

## 🏗️ Estrutura do Projeto
TCPHandler.java: Gerencia conexões orientadas a fluxo.

UDPHandler.java: Gerencia datagramas sem estado.

Main.java: Ponto de entrada do sistema.

🐾 Desenvolvido para estudos de infraestrutura e redes. EOF
