## Enunciado: 
#### The factory is hiding things from all of its users. Can you login as Joe and find what they've been looking at?

##### [link do desafio](https://learn.cylabacademy.org/library/46?page=1&category=1&search=logo)

## Contextualização
Este desafio aborda uma vulnerabilidade de controle de acesso relacionada à utilização de cookies em aplicações web.

Cookies são pequenas informações armazenadas no navegador, utilizadas para diversas finalidades, como gerenciamento de sessões, autenticação e armazenamento de preferências do usuário.

Entretanto, confiar diretamente em informações controladas pelo cliente para determinar permissões de acesso pode comprometer a segurança da aplicação.

## Resolução:

### 1. Análise inicial
Ao acessar o site, deparei-me com uma tela de login simples.

<img width="924" height="604" alt="{65C23FA2-5A86-42C6-A3EC-DA1753634FAE}" src="https://github.com/user-attachments/assets/9232add5-77e3-48fa-996d-1a94111cfacd" />

Inicialmente, testei credenciais comuns, `username:admin & password:admin`, mas a flag não foi exibida

<img width="911" height="530" alt="{637B3F2F-027E-4930-868E-2B39DEEEC7AA}" src="https://github.com/user-attachments/assets/b5018933-146b-4f1c-9e8f-17fe44a52e9f" />

### 2. Análise dos cookies

Durante a análise dos cookies da aplicação, identifiquei uma informação relacionada aos privilégios administrativos do usuário.

<img width="1743" height="507" alt="{03354D59-A010-4307-BEFF-EFFA0ACE0B4F}" src="https://github.com/user-attachments/assets/f6e67a23-1153-4428-82da-88eb3307cf64" />

O comportamento observado indicou que a aplicação confiava em informações armazenadas no navegador para determinar as permissões de acesso.

Essa implementação representa uma falha de segurança, pois os dados armazenados no cliente não devem ser considerados confiáveis sem uma validação adequada pelo servidor

Então, ao trocar o valor do cookie `admin` de `False` para `True`, a flag nos foi revelada.

### 3. Resultado

A análise confirmou uma falha no controle de acesso da aplicação, permitindo a obtenção da flag no ambiente do desafio.

<img width="521" height="138" alt="{DC941D81-1E8E-43DB-B44B-25AD91BD6036}" src="https://github.com/user-attachments/assets/69c42f6f-838b-446b-bbf1-6d0ed2cb441d" />

<img width="922" height="479" alt="{8FE4D95B-5175-4AB2-98B6-B830C99BF490}" src="https://github.com/user-attachments/assets/2b6501ff-83f5-416f-af57-578467754ffb" />

# FLAG: academy{th3_c0nsp1r4cy_l1v3s_f77a0420}

### Mitigação
Para mitigar essa vulnerabilidade, as permissões dos usuários devem ser verificadas no lado do servidor. A aplicação não deve confiar diretamente em informações fornecidas pelo cliente para conceder privilégios administrativos.

### Conclusão
Este desafio demonstra a importância de compreender o funcionamento dos cookies e os riscos de confiar em informações controladas pelo cliente. Além disso, reforça a necessidade de implementar mecanismos seguros de controle de acesso.
