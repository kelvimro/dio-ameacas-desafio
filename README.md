# Laboratório de Segurança: Simulação de Ransomware e Keylogger em Python

Projeto desenvolvido como parte do **Bootcamp de Cibersegurança da DIO**, com o objetivo de documentar o funcionamento de malwares simulados em Python (**Ransomware** e **Keylogger**) em ambiente controlado e apresentar medidas práticas de prevenção, detecção e defesa.

> **Aviso Legal e Ético:** Todo o conteúdo deste repositório tem finalidade estritamente educacional e documenta conceitos e simulações voltadas exclusivamente para execução em ambiente de laboratório local, isolado e autorizado.

---

## 1. Objetivo

- Compreender o funcionamento prático de **Ransomware** e **Keylogger** por meio de simulações simples em Python.
- Identificar como esses tipos de malware exploram vulnerabilidades técnicas e falhas humanas.
- Documentar estratégias eficazes de prevenção, detecção e mitigação contra ameaças digitais.

---

## 2. Configuração do Ambiente de Laboratório

Para garantir segurança durante os estudos e evitar qualquer impacto em arquivos reais, o laboratório é estruturado em um ambiente isolado:

| Componente | Função no Laboratório |
| :--- | :--- |
| **Máquina Virtual / Ambiente Isolado** | Execução controlada dos testes sem acesso a dados pessoais ou redes de produção |
| **Python 3 + Ambiente Virtual (`venv`)** | Isolamento das dependências utilizadas nos scripts educacionais (`cryptography`, `pynput`) |
| **Pasta de Arquivos de Teste** | Diretório dedicado contendo apenas arquivos fictícios (`.txt`) para validar criptografia e recuperação |

---

## 3. Cenários Estudados

Os estudos do desafio abordam dois comportamentos clássicos de malware e seus respectivos impactos:

### 3.1 Ransomware Simulado
- **Contexto:** O ransomware sequestra dados da vítima por meio de criptografia, tornando arquivos inacessíveis até que uma chave seja utilizada para restaurá-los, geralmente acompanhado de uma nota exigindo resgate.
- **Etapas da simulação:**
  1. **Preparação:** Criação de arquivos de teste fictícios em um diretório isolado.
  2. **Criptografia:** Geração de uma chave simétrica (como no padrão *Fernet* da biblioteca `cryptography`) e criptografia dos arquivos do diretório de teste.
  3. **Mensagem de "Resgate":** Geração automática de um arquivo de texto simulando o aviso ao usuário sobre o bloqueio dos arquivos.
  4. **Descriptografia:** Execução do processo inverso utilizando a chave gerada para validar a restauração integral dos arquivos de teste.

### 3.2 Keylogger Simulado
- **Contexto:** O keylogger é um malware voltado à captura de dados que monitora silenciosamente as teclas digitadas pelo usuário, podendo expor credenciais, mensagens e informações sensíveis.
- **Etapas da simulação:**
  1. **Captura de Teclas:** Monitoramento de eventos de teclado (ex.: biblioteca `pynput`) com gravação contínua das entradas em um arquivo `.txt`, tratando teclas comuns e especiais.
  2. **Execução mais Furtiva:** Uso de técnicas básicas de discrição no ambiente de teste, como execução sem janela de terminal visível (extensão `.pyw` no Windows) e gravação silenciosa dos logs.
  3. **Envio Automático por E-mail:** Estudo do fluxo de exfiltração de dados, no qual o arquivo de log acumulado é enviado periodicamente via protocolo SMTP (`smtplib`) para uma conta de testes configurada no laboratório.

---

## 4. Reflexão sobre Defesa e Prevenção

Compreender como esses malwares operam permite aplicar camadas complementares de proteção (*Defesa em Profundidade*):

1. **Antivírus e EDR:** Utilizar soluções atualizadas com análise comportamental, capazes de detectar alterações rápidas e em massa de arquivos (típicas de ransomware) e monitoramento suspeito de entradas de teclado (típico de keyloggers).
2. **Firewall e Monitoramento de Rede:** Controlar e inspecionar conexões de saída para bloquear exfiltração não autorizada de dados (como envios SMTP inesperados) e alertar sobre tráfego anômalo.
3. **Sandboxing:** Executar arquivos desconhecidos, anexos suspeitos ou softwares não confiáveis em ambientes isolados (*sandboxes*) antes de permitir acesso ao sistema principal.
4. **Conscientização do Usuário:** Promover boas práticas contra engenharia social e *phishing* — não abrir anexos suspeitos, desconfiar de links desconhecidos e baixar programas apenas de fontes oficiais.
5. **Backups Seguros (Regra 3-2-1):** Manter cópias de segurança periódicas e isoladas (offline ou imutáveis) para garantir a recuperação dos dados em caso de incidente, eliminando a dependência de qualquer resgate.
6. **Princípio do Menor Privilégio e Atualizações:** Restringir permissões administrativas no uso diário e manter o sistema operacional e aplicativos sempre atualizados para reduzir a superfície de ataque.

---

## 5. Conclusão

Este estudo reforça que tanto o ransomware quanto o keylogger dependem frequentemente de brechas simples — como execução indevida de arquivos e ausência de controles básicos de monitoramento. A combinação de ferramentas técnicas (antivírus, firewall, sandboxing e backups) com a conscientização contínua dos usuários é o caminho mais eficaz para prevenir e mitigar esse tipo de ameaça.
