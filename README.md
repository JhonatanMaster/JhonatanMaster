# Jhonatan Frossard Novais

**Engenheiro da Computação | Desenvolvedor Java | Sistemas fiscais (implementados as novas regras com IBS e CBS) e visão computacional**

Cuido da área fiscal do ERP da empresa onde trabalho. Hoje implemento no sistema as regras da Reforma Tributária: leio as notas técnicas e os schemas da SEFAZ, valido o entendimento com a equipe fiscal e transformo isso em código. Também já criei e vendi projetos de visão computacional e construo aplicações web completas, do banco ao deploy.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jhonatan-frossard/)

## O que você procura?

| Se você quer... | Vá para |
|---|---|
| Uma visão rápida do perfil | [Em resumo](#em-resumo) |
| Alguém de Java, ERP e área fiscal | [Experiência atual](#experiência-atual) |
| Alguém de IA e visão computacional | [Visão computacional](#visão-computacional) |
| Ver código e aplicações web | [Projetos pessoais](#projetos-pessoais) |
| Saber como eu tomo decisões técnicas | [Desafio rápido](#desafio-rápido) |

## Em resumo

| | |
|---|---|
| **Atuação** | Backend Java e regras fiscais em ERP |
| **Stack principal** | Java, SQL, MySQL, Docker |
| **Também uso** | Python, YOLO, TypeScript, React, Node.js, PostgreSQL |
| **Diferencial** | Traduzir norma fiscal em regra de sistema, conversando com a área de negócio |
| **Formação** | Engenharia da Computação, Centro Universitário Facens (UniFACENS) |
| **Localização** | Brasil |

## Experiência atual

**Área fiscal do ERP**

- **Reforma Tributária:** cálculo e destaque das novas regras fiscais como (IBS e CBS) nos documentos fiscais,  preparação do sistema para as regras de 2027.
- **NFe e NFCe:** emissão, cancelamento, devolução e tratamento de rejeições na integração com a SEFAZ.
- **Normas técnicas:** leitura das notas técnicas e adaptação do sistema aos novos schemas XML (XSD).
- **Trabalho com a equipe fiscal:** consultoria constante com os especialistas para levar a regra correta ao ERP.
- **Qualidade dos dados:** verificação automática da tributação cadastrada e scripts SQL para correção e virada de regras.

**Tecnologias:** Java 8, Swing, MySQL, Maven, JUnit, JasperReports, XML/XSD, Docker e Git.

## Visão computacional

### Detecção do uso de celular em lojas (projeto vendido, repositório privado)
Sistema que acompanha câmeras de segurança em tempo real, identifica o uso de celular em áreas restritas e avisa os responsáveis com foto e vídeo do momento. O gestor deixa de procurar em horas de gravação e recebe só o que precisa revisar.

```mermaid
flowchart LR
    A[Câmeras RTSP] --> B[YOLO: rastreia pessoas]
    B --> C[YOLO: confirma o celular]
    C --> D[Grava o clipe]
    D --> E[Fila de upload]
    E --> F[(Firebase)]
    F --> G[Alertas e relatório diário por e-mail]
```

- **Dois modelos em sequência:** um rastreia, o outro confirma o objeto no recorte da imagem.
- **Um processo por câmera:** câmeras podem ser ligadas ou desligadas pela configuração, sem reiniciar o sistema.
- **Alertas por perfil:** cada gerente recebe só a própria loja, e a administração recebe o consolidado.
- **Stack:** Python, YOLO (Ultralytics), OpenCV, CUDA, Docker, Firebase, SendGrid.

## Projetos pessoais

### [NotaDual](https://github.com/JhonatanMaster/notadual)
Emissor web de NFe e NFCe pensado para a Reforma Tributária. **Em desenvolvimento:** a base está publicada e já consulta o status da SEFAZ em homologação; a emissão de notas ainda será construída.

- Backend modular, decisões de arquitetura documentadas (ADRs), testes, CI e verificação de segredos no código.
- **Stack:** Java 21, Spring Boot 4, React, TypeScript, Docker, GitHub Actions.

### [Controle Finanças](https://github.com/JhonatanMaster/app-controle-financas)
Aplicação para famílias que controla a despensa, monta a lista de compras e acompanha os gastos.

- Registra a compra pelo QR Code da NFCe, com loja, itens e valores.
- O ambiente completo sobe em Docker com um comando.
- **Stack:** Next.js, React, TypeScript, Fastify, Supabase (PostgreSQL), Docker.

### AppWeb (repositório privado, apresento em entrevista)
Plataforma de agendamento para profissionais de nail design, com feed de fotos, programa de fidelidade e relatório financeiro.

- Vários salões no mesmo sistema, com dados isolados por Row Level Security e perfis de acesso distintos.
- Assinaturas com Stripe e relatórios em PDF e Excel.
- **Stack:** React, TypeScript, Vite, Node.js, Express, Supabase (PostgreSQL), Docker.

<details>
<summary><b>Ver outros projetos em Python</b></summary>
<br>

- [cellphone-detector](https://github.com/JhonatanMaster/cellphone-detector): detecção do uso de celular em ambiente industrial com YOLO e Python.
- [lavinmq-order-processor](https://github.com/JhonatanMaster/lavinmq-order-processor): processamento de pedidos com API assíncrona, filas e workers em Python.

</details>

## Desafio rápido

Três situações baseadas nos meus projetos. Pense na sua resposta e clique para ver a minha.

<details>
<summary><b>1. A internet da loja caiu durante uma detecção. Como não travar a análise das câmeras?</b></summary>
<br>

Separando as tarefas. A câmera só grava o clipe e o coloca em uma fila; outro processo cuida do envio. Se a rede ficar lenta, a fila espera e a detecção continua.

</details>

<details>
<summary><b>2. A mesma pessoa fica dez minutos no celular. Como não disparar centenas de alertas?</b></summary>
<br>

Rastreando cada pessoa por um identificador e aplicando um intervalo mínimo entre alertas. O sistema lembra quando avisou pela última vez e ignora as repetições nesse período.

</details>

<details>
<summary><b>3. A SEFAZ não respondeu ao envio de uma nota. Enviar de novo?</b></summary>
<br>

Ainda não. A nota pode ter sido autorizada e só a resposta ter se perdido. Primeiro se consulta a nota pela chave de acesso; reenviar às cegas pode gerar duplicidade.

</details>

## Competências

| Área | Tecnologias |
|---|---|
| **Backend** | Java, Node.js, Express, Fastify, Maven |
| **Banco de dados** | MySQL, PostgreSQL, Supabase |
| **Frontend** | React, Next.js, TypeScript, CSS, Vite |
| **Infraestrutura** | Docker, Docker Compose, GitHub Actions, Traefik, Linux (VPS) |
| **Fiscal** | NFe, NFCe, IBS, CBS, ICMS, PIS/COFINS, XML/XSD, integração com a SEFAZ |
| **IA e visão computacional** | Python, YOLO, OpenCV, CUDA, Firebase | Claude code
| **Dados** | Python, Pandas, NumPy, scikit-learn, Jupyter |

## Aprendendo agora

**Desenvolvimento com IA:** estou aprendendo a usar agentes e skills do Claude Code. Já configurei agentes para arquitetura, design, implementação, revisão e segurança, sempre com a minha aprovação antes da implementação.

## Contato

Quer conversar sobre Java, sistemas fiscais ou visão computacional? Me chame no [LinkedIn](https://www.linkedin.com/in/jhonatan-frossard/).
