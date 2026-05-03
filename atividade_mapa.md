# Relatório de Entrega: Monitoramento de Redes com Ferramentas ICMP

Este relatório apresenta os resultados do monitoramento de rede e as respostas aos questionamentos da atividade MAPA, utilizando uma máquina virtual Linux Ubuntu.

**Endereço IP da máquina virtual:** 192.168.0.2
**Máscara de sub-rede:** 255.255.255.0 (/24)
**Endereço da rede:** 192.168.0.0/24
**Endereço IP do gateway/roteador local:** 192.168.0.1

### 1. Medição de Latência e Perda de Pacotes

A latência média observada durante a comunicação com o servidor externo `www.unicesumar.edu.br` foi de aproximadamente **12.89 ms** (min: 12.52 ms, max: 13.90 ms), com 0% de perda de pacotes, baseado em 4 envios ICMP (comando `ping -c 4 www.unicesumar.edu.br`).

A latência média observada durante a comunicação interna com o roteador local (`192.168.0.1`) foi significativamente menor, em torno de **0.54 ms** (min: 0.32 ms, max: 1.06 ms), com 0% de perda de pacotes (comando `ping -c 4 192.168.0.1`).

**Comparação:** A latência entre conexões internas (rede privada) é consideravelmente menor em comparação com conexões externas (Internet), o que é esperado devido à proximidade física e menor número de saltos, roteadores e complexidade da infraestrutura entre os dispositivos na rede local. A conexão externa envolve roteamento através da rede do provedor de acesso e infraestrutura de terceiros, adicionando atrasos.

### 2. Identificação e Análise de Saltos Intermediários

Os saltos intermediários (hops) observados ao rastrear a rota até `www.unicesumar.edu.br` utilizando a ferramenta `traceroute` e `mtr` foram:

1.  `192.168.0.1` (Roteador/Gateway local)
2.  `192.168.3.93`
3.  `108.170.238.82` / `74.125.251.128` (Infraestrutura do provedor/Google)
4.  `141.101.73.30` (Infraestrutura Cloudflare)
5.  `141.101.73.111` (Infraestrutura Cloudflare)
6.  `141.101.73.171` / `141.101.73.149` / `141.101.73.175` (Infraestrutura Cloudflare)
7.  `172.66.150.187` / `104.20.23.130` (Destino - CDN Cloudflare)

Não foram observados pontos críticos que causassem atrasos extremos ou perda de pacotes excessiva durante o teste, de acordo com o `mtr` executado por 30 ciclos. Houve alguma variação de latência no salto 4 e 6 (chegando a picos de 30-40ms), o que é comum na infraestrutura de roteamento dinâmico da Internet, especialmente ao passar pela rede do provedor para a rede da CDN. Isso indica que a configuração está funcionando de maneira satisfatória. Atrasos incomuns e frequentes poderiam indicar congestionamento em links do provedor, configuração de QOS limitando tráfego ICMP, ou roteamento ineficiente.

### 3. Diagnóstico de Falhas de Rede com Ferramentas

O comando `ping` é a primeira linha de diagnóstico. Ele verifica se há conectividade fim a fim em nível da camada de Rede (Camada 3 do modelo OSI). Se o ping responder positivamente, sabemos que a rota existe e o host de destino está acessível. Se falhar (ex: "Esgotado o tempo limite do pedido" ou "Destino inacessível"), sabemos que há uma falha na comunicação, mas o `ping` não informa exatamente onde ocorreu a falha no caminho.

É neste cenário que o `tracert` ou `traceroute` se torna valioso. Quando o `ping` não retorna respostas satisfatórias, o `traceroute` revela o caminho que os pacotes tomam até o destino, mostrando cada roteador (salto) ao longo do percurso. Ele ajuda a isolar a falha: se o `traceroute` parar no roteador local, o problema é na rede interna ou no gateway; se parar no provedor de internet (ISP), o problema está na conexão externa; se chegar perto do destino e falhar, o problema pode estar no provedor de hospedagem ou no servidor de destino.

### 4. Varredura de Rede com NMAP e Análise de Dispositivos Ativos

Foi realizada uma varredura do tipo "ping sweep" (`nmap -sn 192.168.0.0/24`) na rede local identificada. Os seguintes dispositivos foram encontrados ativos:

*   `192.168.0.1` (Gateway/Roteador local - devbox-gateway.internal)
*   `192.168.0.2` (A máquina virtual local - devbox)

Neste caso de ambiente de teste em máquina virtual, nenhum dispositivo não identificado foi detectado, os dois endereços detectados são conhecidos e previstos (gateway e próprio host).

**Implicações de segurança:** Em um ambiente corporativo ou doméstico real, descobrir dispositivos não identificados ou não autorizados através do NMAP levanta sérias preocupações de segurança. Pode indicar intrusão na rede (por exemplo, um atacante conectado ao Wi-Fi), um dispositivo malicioso plantado para interceptar tráfego (Man-in-the-Middle) ou equipamentos instalados sem aprovação da TI (Shadow IT). Esses dispositivos não monitorados podem ser vetores para propagação de malware, roubo de dados, ataques de negação de serviço interno e violações de conformidade. A análise contínua é essencial para o controle de acesso à rede.

### 5. Otimização de Roteamento e Performance de Rede

Variações de latência identificadas pelo `traceroute` e `mtr` são normais em redes públicas, mas na rede interna ou na borda da rede controlada por uma organização, elas devem ser otimizadas.

Para reduzir pontos de latência na **rede interna**:
*   **Otimização de Equipamentos:** Utilizar switches Gigabit ou superiores e evitar o uso de hubs que causam colisões e reduzem a performance.
*   **Segmentação de Rede (VLANs):** Dividir a rede em VLANs para isolar o tráfego de broadcast, reduzindo a carga desnecessária nos dispositivos e organizando o fluxo por departamentos ou tipos de tráfego (dados, voz).
*   **Atualização de Hardware e Firmware:** Manter roteadores, switches e access points atualizados e com capacidade de processamento compatível com o fluxo da rede para não serem gargalos de processamento.

Para **roteamento externo** e borda:
*   **Qualidade de Serviço (QoS):** Configurar QoS no roteador de borda para priorizar tráfego crítico (como VoIP ou videoconferência) sobre tráfego menos sensível a atrasos (como downloads), mitigando efeitos de gargalos no link do ISP.
*   **Rotas Estáticas vs. Dinâmicas:** Em redes com múltiplos links WAN, configurar protocolos de roteamento dinâmico (como BGP ou OSPF) para escolher o caminho mais rápido automaticamente ou distribuir a carga (Load Balancing).
*   **Troca de Provedor (ISP) ou Links Dedicados:** Se a latência for cronicamente alta nos primeiros saltos fora da rede local e afetar os negócios, pode ser necessário negociar acordos de nível de serviço (SLA) melhores ou adotar links dedicados com menor latência garantida em vez de banda larga compartilhada.
