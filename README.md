# Projeto 02 — VLANs e Roteamento Inter-VLAN

#Laboratório desenvolvido no Cisco Packet Tracer com o objetivo de implementar uma rede empresarial segmentada por VLANs, permitindo a comunicação entre diferentes departamentos por meio do roteamento Router-on-a-stick.

## Tecnologias e conceitos utilizados

- Cisco Packet Tracer
- VLAN 802.1Q
- Switch Cisco 2960
- Roteador Cisco 2911
- Portas Access e Trunk
- Roteamento Inter-VLAN
- Endereçamento IPv4
- Testes de conectividade com Ping

## Segmentação da rede

| VLAN | Departamento | Rede |
|---|---|---|
| 10 | Administrativo | 192.168.10.0/24 |
| 20 | Suporte | 192.168.20.0/24 |
| 30 | Visitantes | 192.168.30.0/24 |

## Gateways

- VLAN 10: 192.168.10.1
- VLAN 20: 192.168.20.1
- VLAN 30: 192.168.30.1

## Configurações implementadas

- Criação e identificação das VLANs.
- Associação das portas do switch aos departamentos.
- Configuração de portas Trunk.
- Configuração de subinterfaces no roteador.
- Implementação de roteamento entre VLANs.
- Testes de conectividade utilizando ICMP (Ping).
