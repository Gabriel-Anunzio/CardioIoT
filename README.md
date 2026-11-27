# CardioIoT | Aplicando Conhecimento 4

**Aluno:** Gabriel Anunzio Araujo  
**Professor:** Andre Luis de Oliveira  
Universidade Presbiteriana Mackenzie · Objetos Inteligentes Conectados

Baixe o [pacote do projeto](CardioIoT_A4_Codigo_e_Evidencias.zip) para acessar a árvore de arquivos e os dados.

## Abrir o projeto

1. Abra o [CardioIoT no Wokwi](https://wokwi.com/projects/481880011598783489) e clique no botão verde ▶. O link é público.
2. Aguarde a compilação. No monitor serial, procure a mensagem `MQTT conectado a test.mosquitto.org:1883`.
3. Clique no bloco **AD8232 – modelo virtual**. Em **Eletrodo desconectado (0/1)**, selecione **1** e veja `lead=1` no serial. Volte para **0** para restabelecer a leitura. O controle de frequência ajusta o sinal sintético.
4. Para consultar os oito ensaios, abra [medicoes-virtuais.csv](medicoes-virtuais.csv). Os gráficos e o log original estão na mesma pasta.

O projeto público usa o firmware de demonstração. Para repetir a coleta automática, use `testes/sketch-instrumentado.ino` em uma cópia do projeto. Essa versão abre um segundo cliente MQTT no ESP32 simulado e registra os quatro blocos recebidos e os quatro comandos com confirmação de início do PWM. Use apenas uma instância do projeto por vez para evitar que sessões com o mesmo identificador se desconectem.

## Painel Node-RED

Instale o Node-RED, inicie-o e importe `node-red/flows.json` pelo menu **Import**. Clique em **Deploy** e abra [o painel local](http://localhost:1880/cardioiot). Mantenha o Wokwi em execução. O painel exibe o ECG recebido e inclui um botão de teste do buzzer. A lógica do fluxo foi verificada localmente com entradas de teste. A recepção ao vivo no painel permanece pendente.

## Código e evidências

| Pasta | Conteúdo |
| --- | --- |
| `wokwi/` | Firmware de demonstração, diagrama, modelo virtual do AD8232 e configuração MQTT |
| `node-red/` | Fluxo importável e página do painel |
| `testes/` | Firmware instrumentado, extração das medidas do log e teste de lógica do painel |
| `dados/` | CSV, gráficos, capturas e log serial |
| `docs/` | Diagrama da comunicação |

O ensaio de 27/11/2026 usou o relógio virtual do ESP32. O intervalo do sensor inclui a formação do bloco de amostras. O intervalo do atuador termina no início do PWM. O broker público recebe somente dados sintéticos. A montagem virtual tem finalidade acadêmica.
