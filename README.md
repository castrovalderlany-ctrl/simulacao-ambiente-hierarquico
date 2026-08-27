# Atividade 4 — Prática de Simulação de Ambiente Hierárquico

## 1. Identificação
Curso: Curso Superior de Tecnologia em Redes de Computadores
Disciplina: Comutação de Redes Locais
Atividade: Avaliação 04 — Prática de Simulação de Ambiente Hierárquico
Aluno: Valderlany de Castro
Ferramenta utilizada: Cisco Packet Tracer

## 2. Equipamentos utilizados

### Roteador

Foi utilizado um **Cisco 2911**, responsável pelas conexões com os dois switches de Core. O roteador possui duas interfaces FastEthernet utilizadas para realizar essas ligações.

### Switches Core

Foram utilizados dois switches:

* SW-CORE-01
* SW-CORE-02

Eles representam a camada de núcleo da rede. Os dois possuem uma ligação física entre si, preparada para uma futura agregação de link de 4 Gbps.

### Switches Distribution

Foram utilizados dois switches:

* SW-DIST-01
* SW-DIST-02

Eles representam a camada de distribuição e fazem a ligação entre os switches Core e os switches de Edge. As conexões com o Core utilizam interfaces de fibra óptica e estão preparadas para uma futura agregação de link de 2 Gbps.

### Switches Edge

Foram utilizados quatro switches:

* SW-EDGE-01
* SW-EDGE-02
* SW-EDGE-03
* SW-EDGE-04

Eles representam a camada de borda da rede e são responsáveis pela conexão dos dispositivos finais. Conforme solicitado na atividade, não foi utilizada redundância entre os switches de Edge.

### Dispositivos finais

Foram utilizados:

* 4 computadores desktop: PC1, PC2, PC3 e PC4;
* 4 notebooks: Laptop1, Laptop2, Laptop3 e Laptop4;
* 1 servidor: Server0.

Todos os dispositivos finais foram conectados por meio de cabos de rede.

## 3. Topologia

A estrutura da rede está organizada da seguinte forma:

<img width="1920" height="1040" alt="Captura de tela de 2026-08-26 19-37-43" src="https://github.com/user-attachments/assets/2ece36e4-2d73-423c-858c-e9ac0745db47" />

## 4. Ponto extra — Endereçamento IP

Para o ponto extra da atividade, foi configurado o endereçamento IP dos dispositivos finais utilizando a rede `192.168.1.0/24`.

A distribuição dos endereços foi feita sequencialmente:

| Dispositivo | Endereço IP | Máscara       | 
| ----------- | ----------- | ------------- | 
| PC1         | 192.168.1.1 | 255.255.255.0 | 
| Laptop1     | 192.168.1.2 | 255.255.255.0 | 
| PC2         | 192.168.1.3 | 255.255.255.0 | 
| Laptop2     | 192.168.1.4 | 255.255.255.0 | 
| PC3         | 192.168.1.5 | 255.255.255.0 |
| Laptop3     | 192.168.1.6 | 255.255.255.0 | 
| PC4         | 192.168.1.7 | 255.255.255.0 | 
| Laptop4     | 192.168.1.8 | 255.255.255.0 | 
| Server0     | 192.168.1.9 | 255.255.255.0 | 

### Print das configurações de IP

<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-38-39" src="https://github.com/user-attachments/assets/b1c17740-6289-4e2e-801b-a0813b700e36" /><img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-41-48" src="https://github.com/user-attachments/assets/c4113494-7e33-4ad0-a522-df1e03cb296a" />
<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-41-36" src="https://github.com/user-attachments/assets/03bfa6de-7acf-4354-9f6d-1cb5e591deae" />
<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-41-21" src="https://github.com/user-attachments/assets/4e9607ab-d261-494e-8fa2-c4845df81600" />
<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-40-55" src="https://github.com/user-attachments/assets/bbf17761-c3d4-405f-bf2f-734ab6716a05" />
<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-40-38" src="https://github.com/user-attachments/assets/1a2fc0cc-dfd5-4a3a-aff4-25d546920700" />
<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-40-22" src="https://github.com/user-attachments/assets/3adea49d-7167-4add-b7aa-69ee527068fc" />
<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-39-41" src="https://github.com/user-attachments/assets/6c486f5e-8a86-4023-874c-fa7e3d28327c" />
<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-39-05" src="https://github.com/user-attachments/assets/81a14205-dc82-4a33-97f0-cdc18213f1b1" />


### Teste de conectividade

Após a configuração dos endereços IP, foram realizados testes utilizando o comando `ping` para verificar a comunicação entre os dispositivos.

<img width="1920" height="1080" alt="Captura de tela de 2026-08-26 19-45-28" src="https://github.com/user-attachments/assets/f18e9b79-cdb1-446c-b4de-83ee007fedeb" />
