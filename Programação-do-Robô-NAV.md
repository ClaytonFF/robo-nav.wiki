#### 🤖 Robô NAV – Navegação Autônoma e Desvio de Obstáculos

#### Documentação técnica e código-fonte das funções básicas do projeto (robo_autonomo_0226.ino)

**Autores:** Clayton, Tainara, Rafael, Guilherme Nascimento, Andrine e João Cláudio.

**Versão:** 1.0
**Repositório:** GitHub – Robo NAV

## 1. Descrição do Projeto

O Robô NAV é um projeto de robótica desenvolvido com Arduino, cujo objetivo é realizar a navegação autônoma, identificando e desviando de obstáculos por meio de um sensor ultrassônico.

O sistema utiliza motores DC para realizar os movimentos e um sensor HC-SR04 para medir a distância dos objetos à sua frente.

## 2. Componentes Utilizados

- Arduino Uno;
- Sensor ultrassônico HC-SR04;
- Ponte H para controle dos motores;
- Dois motores DC;
- LED indicador;
- Chassi para robô;
- Bateria para alimentação;
- Fios e conexões.

## 3. Configuração dos Pinos

### 3.1. Sensor Ultrassônico

| Pino | Arduino | Função |
|---|---|---|
| ECHO | 11 | Recebe o pulso ultrassônico |
| TRIG | 12 | Envia o pulso ultrassônico |

### 3.2. LED Indicador

| Pino | Arduino | Função |
|---|---|---|
| LED | 13 | Indica a detecção de obstáculos |

### 3.3. Motores

| Pino | Arduino | Motor |
|---|---|---|
| M1A | 5 | Motor esquerdo |
| M1B | 6 | Motor esquerdo |
| M2A | 9 | Motor direito |
| M2B | 10 | Motor direito |

## 4. Configuração de Velocidade

O projeto utiliza duas variáveis para controlar a velocidade dos motores.

```cpp
int velM1 = 135;
int velM2 = 120;
```

Os valores variam de 0 a 255, permitindo ajustar a velocidade de cada motor individualmente.

## 5. Funcionamento do Robô

O funcionamento do Robô NAV é baseado na leitura contínua do sensor ultrassônico.

### 5.1. Identificação de Obstáculos

O sensor HC-SR04 realiza medições de distância utilizando ondas ultrassônicas.

A função `ping()` envia um pulso pelo pino TRIG e recebe o retorno pelo pino ECHO, calculando a distância em centímetros.

### 5.2. Lógica de Navegação

O robô utiliza a seguinte lógica:

| Condição | Ação |
|---|---|
| Distância inferior a 30 cm | Detecta obstáculo |
| Obstáculo detectado | Acende o LED |
| Após detectar obstáculo | Para por 1 segundo |
| Após a parada | Gira para a direita por 300 ms |
| Caminho livre | Apaga o LED e segue em frente |

### 5.3. Movimentos do Robô

O sistema possui cinco funções de movimentação:

- `frente()`: movimenta o robô para frente.
- `re()`: movimenta o robô para trás.
- `direita()`: gira no sentido horário.
- `esquerda()`: gira no sentido anti-horário.
- `parar()`: interrompe os motores.

## 6. Código-Fonte

O código-fonte completo está desenvolvido em C++ utilizando a plataforma Arduino IDE.

### 6.1. Inicialização

A função `setup()` configura os pinos de entrada e saída, inicializa a comunicação serial e prepara os componentes para o funcionamento.

### 6.2. Loop Principal

A função `loop()` executa continuamente a leitura do sensor, verifica a presença de obstáculos e determina o movimento do robô.

### 6.3. Medição de Distância

A função `ping()` realiza a medição ultrassônica e converte o tempo de retorno do sinal em centímetros.

### 6.4. Controle dos Motores

As funções de movimentação utilizam `analogWrite()` para controlar a velocidade e o sentido de rotação dos motores.

## 7. Objetivo do Projeto

Desenvolver um robô autônomo capaz de identificar obstáculos em seu percurso e executar manobras de desvio, aplicando conceitos de programação, eletrônica, automação e robótica.

## 8. Tecnologias Utilizadas

- **Hardware:** Arduino Uno.
- **Linguagem:** C++.
- **IDE:** Arduino IDE.
- **Sensor:** HC-SR04.
- **Controle de motores:** Ponte H.
- **Comunicação:** Monitor Serial.

## 9. Possíveis Melhorias

Como evolução do projeto, podem ser implementadas as seguintes funcionalidades:

- Desvio de obstáculos para esquerda e direita;
- Movimento de ré automático;
- Sensor ultrassônico com servo motor;
- Identificação do melhor caminho;
- Controle inteligente de velocidade;
- Sistema de navegação autônoma aprimorado.

---

**Projeto desenvolvido por Clayton, Tainara, Rafael, Guilherme Nascimento, Andrine e João Cláudio.**

*Robô NAV – Tecnologia, inovação e automação.*
