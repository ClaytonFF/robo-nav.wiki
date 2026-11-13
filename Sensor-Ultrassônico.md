#  Montagem do sensor ultrassônico HC-SR04
## o que é sensor ultrassônico?

O sensor ultrassônico HC-SR04 é um componente eletrônico barato e muito usado para medir distâncias sem encostar nos objetos. Ele funciona de forma parecida com o sonar de um morcego ou de um submarino, sendo uma das peças mais populares em projetos com Arduino e robótica.


<img width="640" height="293" alt="Sensor_Robô_NAV " src="https://github.com/user-attachments/assets/b1207f4e-1eb6-464a-aee2-32696f802afc" />


## Como ele funciona na prática?

Você vai notar que ele tem dois cilindros na frente que parecem "olhos". Cada um tem uma função bem definida:
• Emissor (Trigger): Ele dispara um pulso de som de alta frequência, chamado de ultrassom. O ouvido humano não consegue escutar esse som.
• Receptor (Echo): Ele fica esperando esse som bater em algum obstáculo à frente e voltar em forma de eco


## Como ele calcula a distância?

O cálculo acontece de maneira muito rápida através de três passos simples:
• Disparo: O microcontrolador (como um Arduino) manda um sinal para o sensor emitir o som.
• Cronômetro: O sensor mede exatamente quanto tempo o som levou para ir até o objeto e voltar.
• Conta matemática: Como já sabemos a velocidade do som no ar (cerca de 340 metros por segundo), o código divide o tempo por dois e multiplica pela velocidade. A divisão por dois é essencial porque o som faz o caminho de ida e volta
 


