## Enunciado:
#### My dog-sitter's brother made this website but I can't get in; can you help?

##### [link do desafio](https://learn.cylabacademy.org/library/200?page=5&category=1)

## Contextualização
Este desafio aborda a exposição de informações sensíveis no lado do cliente (client-side) de uma aplicação web.

Uma aplicação web pode ser dividida em duas partes:
- Client-side: responsável pelo código executado no navegador do usuário.
- Server-side: responsável pelo processamento de informações no servidor, incluindo autenticação e acesso ao banco de dados.
Informações sensíveis não devem ser armazenadas no código disponibilizado ao cliente, pois esse conteúdo pode ser visualizado pelo usuário.

## Resolução:

### 1. Análise inicial
Ao acessar o site, deparei-me com uma tela de login simples.

<img width="461" height="554" alt="{D9D2F777-D3A5-4763-9D01-1D72471511FE}" src="https://github.com/user-attachments/assets/b91a00e1-b049-4a4f-8162-fd3d7fc2d405" />

Inicialmente, testei credenciais comuns, `username:admin & password:admin`, mas a aplicação informou que eram inválidas.

<img width="563" height="716" alt="{9D068203-6302-4877-90ED-B47CFF67C0CA}" src="https://github.com/user-attachments/assets/2e13e615-c9e7-469b-a531-18f7fca3776f" />

### 2. Análise do código-fonte 
Durante a análise do código-fonte da página, identifiquei uma referência ao arquivo JavaScript `index.js`.

<img width="527" height="445" alt="{5AB639D4-B7AE-4A42-A360-BFC87B5A273B}" src="https://github.com/user-attachments/assets/0317a107-4608-4cba-ba11-4e66a5d89af1" />

Ao analisar seu conteúdo, identifiquei uma string codificada em Base64.

String: `cGljb0NURns1M3J2M3JfNTNydjNyXzUzcnYzcl81M3J2M3JfNTNydjNyfQ`

<img width="1916" height="124" alt="{4551B38E-2C10-439B-9A6B-C23B49BFFE9B}" src="https://github.com/user-attachments/assets/11b437a9-8565-48d9-9c84-f4ddfd45c34a" />

O Base64 é um método de codificação que permite representar dados utilizando caracteres textuais. Diferentemente da criptografia, ele não oferece confidencialidade, pois não depende de uma chave para recuperar a informação original.

### 3. Resultado

Decodificando a string no [cyberchef](https://gchq.github.io/CyberChef/), obtive a flag

<img width="1247" height="571" alt="{E21550A7-DE68-4955-B7AD-7399DAD6FD56}" src="https://github.com/user-attachments/assets/01ad1eca-d0ed-452e-86d8-c4d5a8b64c31" />

# FLAG: picoCTF{53rv3r_53rv3r_53rv3r_53rv3r_53rv3r}

### Mitigação
Informações sensíveis devem ser armazenadas e processadas no lado do servidor. Além disso, a autenticação deve ser validada pelo servidor, evitando que a segurança da aplicação dependa exclusivamente do código executado no navegador.

### Conclusão
Este desafio demonstra a importância de compreender a diferença entre client-side e server-side, evidenciando os riscos de expor informações sensíveis no código-fonte de uma aplicação web.
