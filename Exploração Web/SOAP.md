## Enunciado:
#### The web project was rushed and no security assessment was done. Can you read the /etc/passwd file?

##### [link do desafio](https://learn.cylabacademy.org/library/376?page=1&category=1&search=soap)

## Contextualização

Este desafio aborda uma vulnerabilidade conhecida como XXE (XML External Entity), que ocorre quando uma aplicação processa documentos XML permitindo a resolução insegura de entidades externas.

Essa vulnerabilidade pode comprometer a confidencialidade das informações armazenadas no servidor, permitindo a exposição indevida de arquivos e outros recursos.

Para compreender melhor o funcionamento dessa vulnerabilidade, recomendo a leitura do [meu write-up sobre XXE](https://github.com/ChDan1el/cybersecurity/blob/main/XXE.md).

## Resolução:

### 1. Análise inicial

Ao acessar o site, deparei-me com uma página de apresentação da empresa responsável pela criação do CTF

<img width="1463" height="833" alt="{7F2DCDA1-375B-44C3-913B-01F1FC27B3D5}" src="https://github.com/user-attachments/assets/c0063a79-a73c-4fcc-aadc-bef146f1f9e8" />

Após analisar a página e seu código-fonte, não identifiquei nenhuma informação relevante. Dessa forma, decidi utilizar o Burp Suite para analisar a comunicação entre o cliente e o servidor.

Ao clicar no botão `Details`, observei que a aplicação realizava uma requisição ao servidor contendo dados no formato XML.

<img width="1473" height="881" alt="{1342EAE6-5F19-4945-941E-FCB7A0CC3D9B}" src="https://github.com/user-attachments/assets/09b99d8d-6fac-483d-ab46-89fde34380e5" />

A utilização de XML chamou minha atenção, pois documentos nesse formato podem apresentar vulnerabilidades quando processados por um interpretador configurado de maneira insegura.

### 2. Análise da vulnerabilidade

Com base nas características da requisição, levantei a hipótese de que a aplicação poderia apresentar uma vulnerabilidade de XXE.

Com base nisso, utilizei o seguinte payload no corpo da requisição XML para verificar se a aplicação era vulnerável a XXE:

```xml
<!DOCTYPE stockCheck [
    <!ENTITY xxe SYSTEM "file:///tmp/xxe-demo.txt">
]>
```

<img width="1467" height="894" alt="{2AA81052-E630-4C1A-A394-1DA6B2ED9055}" src="https://github.com/user-attachments/assets/4dffdbcd-dedd-4cf6-ba23-a1a775d639cb" />



# FLAG: academy{XML_3xtern@l_3nt1t1ty_f0bf520b}

### Mitigação
Para mitigar vulnerabilidades de XXE, é fundamental desabilitar o processamento de entidades externas, configurar corretamente os interpretadores XML e manter as bibliotecas utilizadas pela aplicação atualizadas.

### Conclusão
Este desafio demonstra os riscos associados ao processamento inseguro de documentos XML, reforçando a importância de configurar corretamente os interpretadores e realizar avaliações de segurança durante o desenvolvimento de aplicações web.
