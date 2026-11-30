# CardioIoT | Aplicando Conhecimento 4

**Aluno:** Gabriel Anunzio Araujo  
**Professor:** Andre Luis de Oliveira  
Universidade Presbiteriana Mackenzie · Objetos Inteligentes Conectados

Olá, professor Andre! Reuni aqui o código e os resultados do CardioIoT. Para testar a simulação, é só abrir o link abaixo e seguir estes passos.

## Vídeo de demonstração

Apresentação do funcionamento do CardioIoT em tempo real,
incluindo o sensor, o atuador e a comunicação via MQTT.

[Assistir à demonstração no YouTube](https://youtu.be/y7bK6FhG-Kk)

## Como testar no Wokwi

1. Abra o [CardioIoT no Wokwi](https://wokwi.com/projects/481880011598783489) e clique no botão verde **▶ Start the simulation**. O projeto abre sem login.
2. Aguarde a compilação. No monitor serial, procure a mensagem `MQTT conectado a test.mosquitto.org:1883`. É a confirmação de que o ESP32 abriu a conexão com o broker.
3. Clique no módulo **AD8232 – modelo virtual** e mude **Eletrodo desconectado (0/1)** para **1**. O monitor serial deve mostrar `lead=1`. Depois, volte para **0** para restabelecer a leitura. O controle de frequência ajusta o sinal sintético.

## Onde deixei os resultados

Registrei quatro medições do sensor e quatro do atuador. Deixei os valores no [CSV](medicoes-virtuais.csv), os gráficos do [sensor](sensor.png) e do [atuador](atuador.png) e uma [captura do monitor serial](wokwi-ensaios.jpg). O log completo e o código estão no [ZIP do projeto](CardioIoT_A4_Codigo_e_Evidencias.zip).

Usei o relógio virtual do ESP32. No sensor, medi do início do bloco de amostras até a recepção via MQTT. No atuador, medi do envio do comando até o início do PWM informado pelo firmware. Para repetir a coleta automática, deixei o arquivo `testes/sketch-instrumentado.ino` no ZIP. Use-o em uma cópia do projeto e execute uma instância por vez.

## Painel ao vivo

Com a simulação em execução, abra o [painel CardioIoT](https://raw.githack.com/Gabriel-Anunzio/CardioIoT/main/painel.html). Também é possível baixar `painel.html` e abri-lo no navegador com acesso à internet. A página se conecta ao mesmo broker do ESP32 por WebSocket seguro na porta 8081 e assina `cardioiot/a4-7e4b91c2/#`.

O contador aumenta a cada bloco de 25 amostras. Confira a sequência do último bloco junto ao gráfico. O botão **Testar buzzer** envia o comando ao ESP32 e mostra a confirmação quando recebe a resposta com o mesmo identificador.

No teste com o Wokwi em execução, recebi 13 blocos de 25 amostras no painel web. O último bloco observado tinha sequência 131. O painel indicou eletrodos conectados e 75,0 bpm no sinal sintético. Acionei o buzzer pelo painel e recebi a confirmação do ESP32. Testei separadamente o fluxo Node-RED com entradas locais.

Para usar o painel Node-RED local, importe `node-red/flows.json`, clique em **Deploy** e abra http://localhost:1880/cardioiot.

No ZIP, deixei o firmware e o circuito em `wokwi/`, o painel em `node-red/`, os scripts em `testes/`, as evidências em `dados/` e o diagrama de comunicação em `docs/`.
