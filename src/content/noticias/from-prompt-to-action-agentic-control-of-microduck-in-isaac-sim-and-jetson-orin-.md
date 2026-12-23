---
title: "Do prompt à ação: controle agente do Microduck no Isaac Sim e no Jetson Orin Nano"
date: 2026-12-21
categoria: "agents"
fonte: "Hugging Face"
fonteUrl: "https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck"
resumo: "O NVIDIA Isaac Sim agora oferece suporte às APIs nativas da Microduck, permitindo que você crie e teste aplicativos de robôs em simulação. Adicione compreensão de cena, navegação e perguntas e respostas sobre a cena com um agente Hermes usando o NVIDIA Cosmos e o Nemotron 3.5 Bolt no Jetson Orin Nano, usando a mesma interface de aplicativo que o ph"
destaque: false
---

O NVIDIA Isaac Sim agora oferece suporte às APIs nativas da Microduck, permitindo que você crie e teste aplicativos de robôs em simulação. Adicione compreensão de cena, navegação e perguntas e respostas sobre a cena com um agente Hermes usando o NVIDIA Cosmos e o Nemotron 3.5 Bolt no Jetson Orin Nano, usando a mesma interface de aplicativo do robô físico.

Agora você pode desenvolver aplicativos para o Microduck no NVIDIA Isaac Sim usando as APIs nativas do robô. Os desenvolvedores podem usar a mesma interface para enviar comandos de movimento e receber imagens da câmera, leituras de sensores e o estado do robô de um Microduck simulado ou físico. Este tutorial usa essa integração para criar um aplicativo de agente que interpreta solicitações de texto e observações da câmera para controlar O Show

O NVIDIA Jetson Orin Nano executa o aplicativo agente e o controlador de robô da Pollen, enquanto uma estação de trabalho com GPU executa o Isaac Sim com o Newton Physics Engine para simular o Microduck e seu ambiente. Essa configuração de hardware-in-the-loop (HIL) permite que os desenvolvedores avaliem o aplicativo no hardware Jetson de destino e repitam tarefas em condições controladas.

Figura 1. As habilidades treinadas com o Isaac Lab e o Newton se tornam ferramentas do agente; o Jetson controla o Microduck no Isaac Sim e recebe feedback da câmera e do estado.

Prepare uma estação de trabalho com GPU Linux para executar o NVIDIA Isaac Sim 6.2 e um Jetson Orin Nano para executar o aplicativo do agente e o software de controle de robôs da Pollen. Clone o repositório do Microduck e use a mesma versão em ambos os computadores.

Use uma estação de trabalho Linux com GPU e suporte a Docker e GPU NVIDIA. Analise a licença do Isaac Sim e, em seguida, baixe a imagem do simulador.

docker pull nvcr.io/nvidia/isaac-sim Em seguida, clone o repositório e execute a configuração da estação de trabalho:

git clone https://github.com/NVIDIA-AI-IOT/Microduck-with-Jetson cd Microduck-with-Jetson bash scripts/setup_workstation.sh O script prepara o ambiente Python, baixa o Isaac Sim 6.2.0, verifica o acesso à GPU, baixa e verifica o modelo e as políticas do robô e prepara o cenário do escritório com cafeteria incluído.

---

**Fonte original:** [Hugging Face](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck)
