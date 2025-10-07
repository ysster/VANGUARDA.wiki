#  Documentação – VANGUARDA

##  Visão Geral
O projeto consiste em um **jogo 2D de ação e aventura**, no qual o jogador controla um personagem armado que deve derrotar inimigos e superar obstáculos de **parkour**.  
Após eliminar os inimigos de uma fase, o jogador encontrará **dois caminhos possíveis** para seguir. A escolha do caminho será feita **por comando de voz**, o que adiciona uma camada de interatividade e inovação ao jogo.  

Além disso, existe uma **sequência secreta de comandos de voz** que, se descoberta, revela uma **string especial** e permite **zerar o jogo de forma oculta**.

---

##  Descrição Detalhada do Projeto

###  O que é
Um jogo interativo de **ação com elementos de plataforma e reconhecimento de voz**, desenvolvido como projeto de **Programação Orientada a Objetos (POO)**.  
O jogador deve:
1. **Abater inimigos** em cada fase.  
2. **Superar obstáculos** de parkour.  
3. **Escolher caminhos** por meio da voz.  
4. Descobrir **a sequência secreta** para desbloquear o final verdadeiro.  

---

###  Funcionalidades Principais
- **Sistema de combate:** o personagem possui uma arma para enfrentar inimigos.  
- **Movimentação e Parkour:** pular, correr, escalar e se equilibrar em plataformas.  
- **Escolhas por voz:** o jogo interpreta a voz do jogador (ex: “esquerda” ou “direita”) para decidir o caminho.  
- **Sistema de fases:** cada fase contém desafios e inimigos diferentes.  
- **Final secreto:** uma sequência oculta de voz revela uma string especial e encerra o jogo de forma alternativa.  

---

###  Arquitetura do Código

O código será dividido em **módulos orientados a objetos**, conforme a seguir:

| Módulo / Classe | Função Principal |
|-----------------|------------------|
| `Main` | Ponto de entrada do jogo. Inicia os módulos principais. |
| `Player` | Classe do jogador. Controla movimentação, combate e estado. |
| `Enemy` | Classe dos inimigos, com IA simples de movimentação e ataque. |
| `Weapon` | Controla disparos, dano e animações de ataque. |
| `Level` | Gerencia o cenário, obstáculos e parkour. |
| `VoiceControl` | Responsável por capturar e interpretar comandos de voz. |
| `PathChoice` | Controla as bifurcações de caminho e verifica a sequência secreta. |
| `UI` | Interface gráfica (vida, munição, mensagens). |
| `GameManager` | Centraliza o fluxo do jogo e o controle das fases. |

---

##  Etapas de Entrega (Cronograma Detalhado)

| Semana | Etapa | Descrição |
|--------|-------|-----------|
| **1** | Planejamento | Definir história, mecânicas e estrutura do código. |
| **2** | Protótipo inicial | Implementar movimentação do jogador e cenário básico. |
| **3** | Sistema de combate | Adicionar inimigos e arma funcional. |
| **4** | Parkour e obstáculos | Inserir plataformas, pulos e colisões. |
| **5** | Sistema de voz | Integrar biblioteca de reconhecimento de voz (SpeechRecognition). |
| **6** | Escolhas de caminho | Criar bifurcações e lógica de sequência secreta. |
| **7** | Interface e HUD | Exibir informações do jogador e mensagens de voz. |
| **8** | Testes e polimento | Corrigir bugs, ajustar dificuldade e finalizar o jogo. |

---

##  Requisitos Técnicos

- **Linguagem:** Python  
- **Bibliotecas:**
  - `pygame` — renderização e mecânica do jogo  
  - `SpeechRecognition` — captura e interpretação de voz  
  - `pyaudio` — entrada de áudio (microfone)  
  - `numpy` — manipulação de dados e cálculos (opcional)  

**Versões sugeridas:**
```txt
pygame==2.5.2
SpeechRecognition==3.10.0
pyaudio==0.2.13
numpy==1.26.0
