# CardioIoT | Aplicando Conhecimento 4

**Aluno:** Gabriel Anunzio Araujo  
**Professor:** Andre Luis de Oliveira  
Universidade Presbiteriana Mackenzie · Objetos Inteligentes Conectados

O CardioIoT mostra no navegador o eletrocardiograma sintético gerado no Wokwi. O ESP32 lê o modelo virtual do AD8232 e publica os dados no Mosquitto. Pelo mesmo broker, o painel recebe os blocos de ECG e envia ao ESP32 o comando para acionar o buzzer.

[Abrir o simulador Wokwi](https://wokwi.com/projects/481880011598783489) · [Abrir o painel ao vivo](https://raw.githack.com/Gabriel-Anunzio/CardioIoT/main/painel.html) · [Vídeo do projeto no YouTube](https://youtu.be/y7bK6FhG-Kk)

## Como reproduzir a demonstração

1. No Wokwi, clique em **Start the simulation**. Quando o monitor serial mostrar `MQTT conectado a test.mosquitto.org:1883`, mantenha a simulação rodando e abra o painel em outra aba.
2. No painel, confira **Recebendo ECG**, **Conectados** e a frequência próxima de **75 bpm**. O contador aumenta um bloco por vez. Cada bloco contém 25 amostras, e a sequência do último bloco aparece abaixo do gráfico.
3. No módulo **AD8232 – modelo virtual**, ajuste **Frequência sintética (bpm)** para **100**. Volte ao painel e observe a frequência estimada e os picos mais próximos no gráfico.
4. No Wokwi, mude **Eletrodo desconectado (0/1)** para **1**. O painel mostra **Desconectados** e um traço no campo de frequência. Os blocos continuam chegando. Volte o controle para **0** e a referência para **75 bpm** para ver a curva reaparecer.
5. Clique em **Testar buzzer (300 ms)** no painel. O ESP32 inicia o PWM e devolve o identificador do comando. Quando os identificadores coincidem, o painel mostra **PWM confirmado pelo ESP32**.

[Ver as capturas da demonstração](painel-mqtt.png) · [Ver o diagrama de comunicação](fluxo_virtual.png)

## Comunicação MQTT

O ESP32 usa MQTT sobre TCP na porta **1883** de `test.mosquitto.org`. O [painel web](painel.html) usa MQTT sobre WebSocket seguro na porta **8081** do mesmo broker e assina `cardioiot/a4-7e4b91c2/#`. É possível abrir o arquivo HTML no navegador com acesso à internet. A aquisição nominal é de **250 amostras por segundo**.

| Tópicos após o prefixo | Origem e destino | Uso |
| --- | --- | --- |
| `ecg`, `frequencia`, `status`, `alerta` | ESP32 → painel | Amostras, sequência, frequência e estado técnico |
| `comando/buzzer` | Painel → ESP32 | Solicitação de um pulso com identificador único |
| `atuador/ack` | ESP32 → painel | Identificador do comando e resultado do início do PWM |

O pacote também inclui uma versão do painel em Node-RED. Para usá-la, importe `node-red/flows.json`, clique em **Deploy** e abra [o painel local](http://localhost:1880/cardioiot). O teste de lógica dessa versão usa entradas locais. A gravação mostra o painel web conectado diretamente ao broker.

## Resultados dos oito ensaios

| Componente | Medições | Intervalo medido no relógio virtual do ESP32 | Média |
| --- | ---: | --- | ---: |
| Sensor | 4 | Da primeira amostra do bloco até a recepção pelo segundo cliente MQTT | 1.008,50 ms |
| Atuador | 4 | Do envio do comando até o início do PWM informado pelo firmware | 327,25 ms |

Os oito ensaios usaram um segundo cliente MQTT no ESP32 simulado. Em uma verificação anterior à gravação, o painel recebeu 13 blocos de 25 amostras e chegou à sequência 131. Na demonstração, o contador avança durante a mudança de frequência e a desconexão do eletrodo.

[Planilha CSV](medicoes-virtuais.csv) · [Gráfico do sensor](sensor.png) · [Gráfico do atuador](atuador.png) · [Monitor serial](wokwi-ensaios.jpg)

[Baixar o projeto final com o código e as evidências](CardioIoT_A4_Codigo_e_Evidencias.zip)

O pacote contém o firmware e o circuito em `wokwi/`, o fluxo alternativo em `node-red/`, os ensaios em `testes/`, o log e as capturas em `dados/` e o diagrama em `docs/`. Para repetir a coleta com o mesmo relógio, use `testes/sketch-instrumentado.ino` em uma cópia do projeto e execute uma instância por vez. O protótipo usa exclusivamente sinais sintéticos para fins acadêmicos.
