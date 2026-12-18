<div align="center">

# 🚌 Clocker Bus

**Sistema web para consulta, acompanhamento e gerenciamento de rotas de ônibus universitárias em Araraquara - SP.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

</div>

---

## 📌 Sobre o Projeto

Este projeto foi desenvolvido para as disciplinas de **IHCO (Interação Humano-Computador)** e **VVET (Verificação, Validação e Teste de Software)**. O site tem como objetivo facilitar a rotina de estudantes que usam transporte público diariamente em Araraquara (**IFSP, UNESP, UNIARA, UNIP e FATEC**).

A aplicação oferece busca de linhas, filtros por faculdade, mapa interativo com rastreamento de GPS em tempo real, além de áreas separadas para **passageiros** e **motoristas**, com foco em usabilidade, acessibilidade e testes automatizados.

---

## ✨ Funcionalidades

### 👤 Passageiro
- **Busca e filtros inteligentes:** encontre linhas por nome, ponto de parada ou filtre diretamente por faculdade.
- **Mapa interativo:** visualização dos polos universitários via **Leaflet** e acompanhamento do ônibus em tempo real via **Socket.io**.
- **Itinerários personalizados:** adicione e gerencie trajetos organizados por turno (Manhã, Tarde e Noite), com validação de horário e lista de paradas.
- **Histórico de linhas:** acesso rápido às rotas consultadas recentemente.
- **Perfil:** cadastro, login, edição de nome/senha e seleção de avatar.

### 🚍 Motorista
- **Painel de gerenciamento:** visualização e edição de linhas e horários de saída.
- **Controle de viagem:** iniciar ou pausar rotas com transmissão de localização (GPS) em tempo real para os passageiros.

### ♿ Acessibilidade e Interface
- **Modo Claro / Escuro** persistente via `localStorage`.
- **Ajuste de tamanho de fonte** (de 50% a 150%).

---

## 📂 Estrutura do Projeto

```text
clocker-bus/
├── css/                # Estilos e temas da aplicação
├── html/               # Páginas secundárias (login, cadastro, conta, motorista, etc.)
├── imagens/            # Ícones e avatares
├── js/                 # Lógica em JavaScript
│   ├── auth.js         # Proteção de rotas por tipo de usuário
│   ├── cadastro.js     # Validações e cadastro
│   ├── configuracao.js # Tema claro/escuro e tamanho de fonte
│   ├── conta.js        # Perfil e edição de dados
│   ├── gerenciarRotas.js # Painel do motorista e envio de GPS
│   ├── historico.js    # Histórico de linhas acessadas
│   ├── itinerarios.js  # Itinerários por turno
│   ├── login.js        # Autenticação
│   ├── menu.js         # Controle de visibilidade do menu
│   └── principaisRotas.js # Busca, filtros, cards e mapa Leaflet
├── index.html          # Página inicial
└── package.json        # Dependências e scripts de teste (Jest)
```

---

## 🚀 Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/mariamartinsnunes/clocker-bus.git](https://github.com/mariamartinsnunes/clocker-bus.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd clocker-bus
   ```
3. Abra o arquivo `index.html` no navegador (ou utilize a extensão **Live Server** no VS Code).

### 🧪 Executar os Testes

Para rodar os testes unitários configurados com **Jest** e **jsdom**:

```bash
npm install
npm test
```

---

## 🛠️ Tecnologias Utilizadas

- **Front-end:** HTML5, CSS3, JavaScript (ES6+), Bootstrap
- **Mapas e Tempo Real:** Leaflet, Socket.io
- **Testes:** Jest, jsdom
- **Persistência (simulada):** `localStorage`

---

## 👥 Equipe

- **Lauane Alves Santana** · [GitHub](https://github.com/lauanesantana)
- **Maria Luiza Martins Nunes** · [GitHub](https://github.com/mariamartinsnunes)
- **Murilo Otávio Marquesini** · [GitHub](https://github.com/murilomarquesini)
- **Sarah Marques Pendenza** · [GitHub](https://github.com/Sarahmp25)

---

<div align="center">
  Desenvolvido para as disciplinas de IHCO e VVET
</div>
