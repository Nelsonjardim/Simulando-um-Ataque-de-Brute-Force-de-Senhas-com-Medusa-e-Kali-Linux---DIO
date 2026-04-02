# Simulando-um-Ataque-de-Brute-Force-de-Senhas-com-Medusa-e-Kali-Linux--DIO
Desafio proposto durante o módulo de Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Durante o teste de força bruta no serviço FTP, utilizei o Medusa com uma wordlist customizada. A ferramenta levou alguns segundos para identificar a credencial válida. Isso demonstra a fragilidade de utilizar senhas comuns e protocolos sem criptografia.

Fase de reconhecimento: Identificação dos serviços ativos no IP 192.168.56.101;

Vulnerabilidades: identificação de serviços frágeis, que no caso em tela foi FTP;

Exploração: Uso do Medusa para automação de Brute Force;

Pós-exploração: validação e listagem dos diretórios.

Seguem imagens para melhor elucidação do passo a passo

Passo 1 <img width="1536" height="864" alt="01-nmap-scan" src="https://github.com/user-attachments/assets/511b4ed0-2e92-470c-a167-7bf28bfbc5c6" />

Passo 2 <img width="1536" height="864" alt="02-enum4linux" src="https://github.com/user-attachments/assets/b4894f63-a4e6-407f-aed1-e69cc40c0989" />

Passo 3 <img width="1536" height="864" alt="3-medusa-login-confirmado" src="https://github.com/user-attachments/assets/6dac9e12-7f04-4024-b8aa-12f5aae7cc83" />
A realização deste desafio permitiu compreender na prática como ataques de força bruta exploram falhas comuns de configuração e o uso de credenciais fracas. A automação com o Medusa demonstrou a velocidade com que um atacante pode testar centenas de combinações em protocolos como FTP, reforçando a necessidade de camadas de proteção robustas. Adentrando ao tema de proteção devemos sempre ter em mente alguns pontos essenciais, sendo eles:

Implementação de políticas de senhas;

Bloqueio de conta no caso de falhas consecutivas ao tentar entrar em uma conta;

Autenticação de dois fatores (2FA);

Uso de protocolos seguros.
