# Sugestão de Infraestrutura para o Supermercado Larissa

## 1. Objetivo

Propor uma infraestrutura segura, modular e escalável para atender as operações do Supermercado Larissa, contemplando frente de caixa, retaguarda administrativa, estoque, financeiro, CFTV, Wi-Fi corporativo, Wi-Fi para clientes, acesso remoto, backups, monitoramento e continuidade operacional.

A recomendação prioriza tecnologias amplamente utilizadas em ambientes de varejo, com boa relação custo-benefício e possibilidade de expansão sem ruptura da operação existente.

## 2. Premissas adotadas

Como ainda não há levantamento técnico presencial documentado neste repositório, esta proposta parte das seguintes premissas iniciais:

- Ambiente de pequeno a médio porte.
- Operação com caixas, balanças, coletores, impressoras de etiquetas, computadores administrativos e câmeras IP.
- Necessidade de internet estável, rede segregada e acesso remoto seguro.
- Possível uso de sistema ERP/PDV local ou híbrido.
- Necessidade de alta disponibilidade razoável, sem elevar excessivamente o custo inicial.
- Preferência por Linux, Proxmox VE, MikroTik RouterOS v7, UniFi, PostgreSQL, Docker, WireGuard e Windows Server quando necessário.

Antes da implantação, recomenda-se validar quantidade de usuários, caixas, servidores, câmeras, links de internet, requisitos do ERP, orçamento e criticidade de parada.

## 3. Arquitetura recomendada

A melhor sugestão é uma arquitetura local virtualizada com segurança em camadas, rede segmentada por VLANs, firewall centralizado, Wi-Fi gerenciado, backups locais e externos, além de monitoramento ativo.

### 3.1 Visão geral

```text
Internet Link 1 ─┐
                 ├── MikroTik RouterOS v7 ─── Switch Gerenciável PoE ─── VLANs internas
Internet Link 2 ─┘              │                         │
                                │                         ├── UniFi APs
                                │                         ├── Câmeras IP
                                │                         ├── PDVs
                                │                         ├── Administrativo
                                │                         └── Servidores Proxmox
                                │
                                └── VPN WireGuard / OpenVPN

Cluster Proxmox VE
├── VM Firewall/Serviços auxiliares, se necessário
├── VM ERP/Aplicação
├── VM Banco de Dados PostgreSQL
├── VM Windows Server, se necessário
├── VM Monitoramento
└── Containers Docker para serviços complementares
```

## 4. Componentes principais

### 4.1 Virtualização

Recomenda-se utilizar Proxmox VE como plataforma principal de virtualização.

Configuração inicial sugerida:

- 2 servidores físicos para alta disponibilidade básica.
- 1 storage dedicado ou NAS para backups e retenção local.
- CPU Intel Xeon, AMD EPYC ou Ryzen Pro compatível com virtualização.
- Mínimo de 64 GB de RAM por host, preferencialmente 128 GB se houver CFTV, banco de dados e ERP local.
- Discos SSD/NVMe empresariais para VMs críticas.
- RAID/ZFS espelhado para tolerância a falhas.
- Rede dedicada para backup e replicação.

Para ambiente com orçamento reduzido, iniciar com 1 host Proxmox bem dimensionado e 1 NAS de backup é aceitável, desde que exista plano de expansão para segundo host.

### 4.2 Rede e firewall

Recomenda-se MikroTik RouterOS v7 como roteador/firewall principal, preferencialmente em equipamento dedicado da linha RB/CCR conforme o tráfego esperado.

Funções recomendadas:

- Dual WAN com failover automático.
- Firewall com política padrão restritiva.
- NAT controlado.
- QoS para priorizar ERP, PDV, TEF e VoIP, se houver.
- VPN WireGuard para acesso remoto seguro.
- Logs enviados para servidor central.
- Bloqueio de acesso lateral entre VLANs não autorizadas.

### 4.3 Switches e Wi-Fi

Recomenda-se switches gerenciáveis com suporte a VLAN e PoE para câmeras e access points.

Para Wi-Fi, recomenda-se Ubiquiti UniFi:

- SSID corporativo com WPA2/WPA3 e VLAN dedicada.
- SSID de visitantes/clientes isolado da rede interna.
- SSID operacional para coletores, se necessário.
- Controladora UniFi em VM, container Docker ou appliance dedicado.

## 5. Segmentação por VLAN

A segmentação é essencial para segurança, desempenho e organização operacional.

| VLAN | Nome | Uso | Acesso recomendado |
| --- | --- | --- | --- |
| 10 | Gerência | Equipamentos de rede, Proxmox, storage | Apenas TI |
| 20 | Servidores | ERP, banco, monitoramento, AD | Controlado por firewall |
| 30 | PDV | Caixas, TEF, impressoras fiscais | ERP, banco e internet necessária |
| 40 | Administrativo | PCs administrativos e financeiro | Serviços internos autorizados |
| 50 | CFTV | Câmeras e NVR | Acesso somente ao NVR/monitoramento |
| 60 | Wi-Fi Corporativo | Notebooks e dispositivos internos | Acesso controlado |
| 70 | Wi-Fi Clientes | Visitantes | Somente internet |
| 80 | IoT/Balanças | Balanças, coletores e dispositivos legados | Somente serviços necessários |
| 90 | Backup | Tráfego de backup e replicação | Restrito aos servidores |

## 6. Servidores e serviços sugeridos

### 6.1 Serviços críticos

- ERP/PDV: VM dedicada ou conforme recomendação do fornecedor.
- Banco de dados: PostgreSQL em VM Linux dedicada quando aplicável.
- Arquivos internos: Linux Samba ou Windows Server, conforme necessidade de domínio e permissões.
- Active Directory: Windows Server se houver necessidade de domínio Microsoft.
- DNS interno: preferencialmente redundante.
- NTP interno: sincronização de servidores, PDVs, câmeras e equipamentos de rede.

### 6.2 Serviços complementares

- Docker para aplicações auxiliares.
- Servidor de logs centralizado.
- Monitoramento com Zabbix, Grafana/Prometheus ou solução equivalente.
- Controladora UniFi.
- Repositório de scripts de automação e documentação.

## 7. Segurança

Medidas mínimas recomendadas:

- Política de menor privilégio.
- MFA para acessos administrativos sempre que possível.
- VPN WireGuard para acesso externo; evitar exposição direta de RDP, SSH, Proxmox, banco de dados ou ERP.
- Senhas fortes e cofre de senhas.
- Atualizações programadas para Linux, Windows Server, Proxmox, MikroTik e UniFi.
- Backups protegidos contra ransomware, com retenção imutável quando possível.
- Separação entre rede de clientes e rede interna.
- Auditoria de acessos administrativos.
- Desativação de serviços não utilizados.
- Documentação de regras de firewall.

## 8. Backup e recuperação

Recomenda-se estratégia 3-2-1:

- 3 cópias dos dados.
- 2 mídias ou destinos diferentes.
- 1 cópia externa ou em nuvem.

Plano sugerido:

- Backup diário das VMs críticas no Proxmox Backup Server ou NAS.
- Backup do banco PostgreSQL com dump lógico e cópia física quando aplicável.
- Retenção diária, semanal e mensal.
- Cópia externa criptografada para nuvem ou unidade fora do local.
- Teste mensal de restauração.
- Documentação do tempo estimado de recuperação por serviço.

## 9. Monitoramento e logs

Monitorar no mínimo:

- Disponibilidade dos links de internet.
- CPU, RAM, disco e temperatura dos hosts Proxmox.
- Uso de storage e status SMART dos discos.
- Latência entre PDVs e servidores.
- Status de backups.
- Estado dos switches, APs e MikroTik.
- Serviços críticos do ERP, banco de dados e autenticação.
- Câmeras e NVR, se aplicável.

Alertas devem ser enviados por e-mail, Telegram, WhatsApp corporativo ou ferramenta equivalente.

## 10. Continuidade operacional

Para reduzir impacto em caso de falha:

- Dois links de internet com operadoras diferentes.
- Nobreaks dimensionados para servidores, rede, caixas e internet.
- Gerador ou plano de energia para operação crítica, se necessário.
- Replicação de VMs entre hosts Proxmox.
- Procedimento documentado de restauração.
- Equipamentos reserva para PDV, switch pequeno, roteador e fonte.

## 11. Plano de implantação

### Fase 1 — Levantamento

- Mapear equipamentos existentes.
- Identificar ERP, banco de dados e integrações fiscais.
- Medir consumo de rede e armazenamento.
- Validar quantidade de câmeras e PDVs.
- Documentar links, IPs, senhas e contratos.

### Fase 2 — Projeto lógico

- Definir VLANs e endereçamento IP.
- Definir regras de firewall.
- Definir política de backup.
- Definir topologia física e pontos de rede.

### Fase 3 — Implantação controlada

- Instalar Proxmox VE.
- Configurar storage, backups e monitoramento.
- Configurar MikroTik e VLANs.
- Migrar serviços por etapas.
- Testar PDVs, ERP, TEF, impressoras e balanças.

### Fase 4 — Validação

- Testar failover de internet.
- Testar restauração de backup.
- Testar VPN.
- Testar isolamento entre VLANs.
- Testar desempenho em horário de pico.

### Fase 5 — Operação assistida

- Acompanhar operação por pelo menos uma semana.
- Ajustar regras, alertas e capacidade.
- Treinar equipe responsável.
- Entregar documentação final.

## 12. Plano de rollback

Antes de cada alteração relevante:

- Exportar configurações do MikroTik.
- Salvar configuração da controladora UniFi.
- Criar snapshot ou backup da VM afetada.
- Registrar horário, responsável e objetivo da mudança.
- Manter plano de retorno para a configuração anterior.

Rollback típico:

1. Interromper a mudança.
2. Restaurar configuração anterior de rede ou VM.
3. Validar conectividade dos PDVs e servidores.
4. Confirmar operação com usuários-chave.
5. Registrar causa e correção definitiva.

## 13. Dimensionamento inicial sugerido

### Opção recomendada

- 2 hosts Proxmox VE.
- 1 NAS ou Proxmox Backup Server dedicado.
- 1 MikroTik com capacidade para dual WAN e VPN.
- 1 ou mais switches gerenciáveis PoE.
- Access points UniFi conforme área de cobertura.
- Nobreaks senoidais para servidores, rede e caixas.

### Opção econômica

- 1 host Proxmox VE.
- 1 NAS para backup local.
- 1 MikroTik com dual WAN.
- Switch gerenciável com VLAN.
- Access points UniFi.

A opção econômica reduz custo inicial, mas não oferece a mesma tolerância a falhas da opção recomendada.

## 14. Melhor recomendação final

A melhor escolha para o Supermercado Larissa é iniciar com uma infraestrutura baseada em Proxmox VE, MikroTik RouterOS v7, switches gerenciáveis com VLAN, Wi-Fi UniFi, backups 3-2-1, VPN WireGuard e monitoramento centralizado.

Essa combinação entrega boa segurança, alta flexibilidade, custo controlado e capacidade de crescimento. Para uma operação de supermercado, a prioridade deve ser garantir continuidade dos caixas, estabilidade do ERP, proteção do banco de dados, isolamento do CFTV e Wi-Fi de clientes, além de recuperação rápida em caso de falha.

## 15. Próximos passos recomendados

- Realizar levantamento presencial ou remoto do ambiente atual.
- Confirmar requisitos do ERP/PDV e integrações fiscais.
- Definir orçamento e nível de disponibilidade desejado.
- Criar diagrama físico e lógico definitivo.
- Elaborar matriz de regras de firewall.
- Executar prova de conceito antes da migração final.
