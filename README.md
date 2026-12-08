# Conscientização: Phishing de contas Facebook

> **Projeto educativo de segurança.** O objetivo deste repositório é **conscientizar** estudantes de segurança, educadores e usuários sobre como funcionam golpes de phishing que imitam a tela de login do Facebook — para que saibam **reconhecer e se defender** deles. O foco é defensivo.

---

## ⚠️ Aviso legal e ético

- Este material existe **apenas para fins educativos e de conscientização**.
- **Phishing é crime.** Capturar credenciais de outra pessoa sem autorização viola leis de crime cibernético (no Brasil, a Lei 12.737/2012 e o art. 154-A do Código Penal, entre outras) e os Termos de Serviço do Facebook/Meta.
- Nada aqui deve ser usado para enganar, coletar dados ou acessar contas de terceiros. Testes de segurança só são legítimos em sistemas **que você possui** ou para os quais tem **autorização explícita e por escrito**.
- Este projeto **não é afiliado, endossado ou suportado pelo Facebook/Meta**. O nome e o layout são usados apenas para ilustrar como portais falsos imitam serviços conhecidos.
- Use somente em laboratório isolado, com contas de teste **suas**, e apague qualquer dado coletado após a análise.

---

## O que este projeto demonstra

Uma simulação básica de campanha de phishing, em HTML, CSS e PHP, com uma página que imita o login do Facebook. O objetivo é mostrar, em ambiente controlado, como um site falso pode parecer legítimo — e por que isso engana tanta gente.

Estrutura do repositório:

```
PhishingFacebook/
├── Facebook/
│   ├── index.php       # Página simulada de login
│   ├── config.php      # Configuração de conexão com o banco (lab)
│   ├── MySql/
│   │   └── raphntc.sql # Esquema do banco de demonstração
│   ├── _css/           # Estilos da página
│   ├── favicon.ico
│   └── Readme.txt      # Notas de setup do laboratório (XAMPP)
└── README.md
```

A página simulada recebe os dados digitados, grava em um banco MySQL de demonstração e redireciona para a página oficial com uma tela de erro de login — reproduzindo o comportamento típico do golpe, em que a vítima não percebe o roubo na hora.

> Este repositório **não documenta como montar, configurar ou operar** uma campanha contra pessoas reais. A descrição acima é conceitual, igual à que você encontra em qualquer material de segurança — serve para reconhecer o golpe, não para reproduzi-lo.

---

## 🚩 Como reconhecer (sinais de alerta)

- **URL estranha.** O login real do Facebook só acontece em `facebook.com`. Desconfie de variações, domínios parecidos, encurtadores e links recebidos por mensagem.
- **Login pedido fora do site oficial.** Nenhum link de e-mail, SMS, WhatsApp ou rede social precisa da sua senha do Facebook.
- **Pressa e pressão.** "Sua conta será bloqueada", "confirme agora" — urgência é tática clássica.
- **Erros sutis.** Layout levemente diferente, idioma esquisito, certificado de domínio diferente.
- **Página que "falha" no login e te manda para o site real.** É um comportamento comum de páginas falsas: depois de capturar os dados, elas redirecionam para o site verdadeiro.

---

## 🛡️ Como se proteger

- **Confira o endereço** antes de digitar a senha. Na dúvida, abra `facebook.com` você mesmo, pelo navegador, em vez de clicar no link recebido.
- **Ative a verificação em 2 etapas (2FA)** na conta. Mesmo com a senha vazada, o atacante não entra sem o segundo fator.
- **Senha única** para o Facebook — não reutilize a de e-mail ou outros serviços. Use um gerenciador de senhas.
- **Nunca** digite sua senha em páginas enviadas por estranhos ou em links de "verificação de conta".
- **Desconfie de DMs e links** mesmo vindos de "amigos" — contas comprometidas enviam golpes automaticamente.

---

## 🧯 Fui vítima — e agora?

1. **Troque a senha** do Facebook imediatamente (e do e-mail vinculado, se usar a mesma).
2. **Ative o 2FA** se ainda não tiver.
3. **Encerre todas as sessões** nas configurações de segurança.
4. **Denuncie** a página falsa ao Facebook e, se houve prejuízo, registre um boletim de ocorrência.
5. Avise contatos que possam ter recebido mensagens de golpe pela sua conta.

---

## Recursos

- Central de segurança do Facebook: https://www.facebook.com/safety
- Cartilha de Segurança (CERT.br): https://cartilha.cert.br/
- Como reconhecer phishing (Google Safety Center): https://safety.google/

---

*Material de conscientização. Reconhecer o golpe é a melhor defesa.*
