<div align="center">

<img src=".github/pam/banner.svg" alt="DeskcommCRM: CRM com agentes de IA que atendem, qualificam e vendem no WhatsApp" width="100%">

<br>

<a href="https://wa.me/5511936205799?text=Ol%C3%A1%2C%20P%C3%A2m!%20Vi%20o%20DeskcommCRM%20no%20seu%20GitHub%20e%20quero%20instalar%20no%20meu%20neg%C3%B3cio."><img src="https://img.shields.io/badge/Quero%20instalar-falar%20no%20WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Quero instalar: falar no WhatsApp"></a>
&nbsp;
<a href="#-faça-você-mesmo"><img src="https://img.shields.io/badge/Instalar%20sozinho-guia%20completo-0b1f17?style=for-the-badge&logo=docker&logoColor=white" alt="Instalar sozinho: guia completo"></a>

<br><br>

[![Next.js 16](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ecf8e?logo=supabase&logoColor=white)](https://supabase.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-QR%20ou%20API%20oficial-25D366?logo=whatsapp&logoColor=white)](#-o-que-ele-faz)
[![License: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

</div>

---

## 👋 Oi, aqui é Pâm

Eu implanto o **DeskcommCRM** para negócios que vendem pelo WhatsApp: clínicas, salões, academias, lojas, imobiliárias e prestadores de serviço.

O CRM é **open source** e roda **no seu próprio servidor**. Você não paga mensalidade por usuário e os dados dos seus clientes ficam com você. O que dá trabalho é a parte técnica: servidor, domínio, banco, WhatsApp, chave de IA, e depois ensinar o agente a falar como o seu negócio. **Essa parte eu faço com você.**

<table>
<tr>
<td width="33%" valign="top">

### 1 · Conversa
Você me chama no WhatsApp e me conta como funciona o seu atendimento hoje: quem responde, o que mais perguntam e onde os clientes se perdem.

</td>
<td width="33%" valign="top">

### 2 · Instalação
Eu subo o CRM numa VPS em seu nome, com o seu domínio e HTTPS, e conecto o seu número de WhatsApp.

</td>
<td width="33%" valign="top">

### 3 · Agente no ar
Monto a base de conhecimento, o funil e o agente de IA com o jeito do seu negócio, e testo com você antes de abrir para os clientes.

</td>
</tr>
</table>

<div align="center">

**📲 [Chamar no WhatsApp: (11) 93620-5799](https://wa.me/5511936205799?text=Ol%C3%A1%2C%20P%C3%A2m!%20Vi%20o%20DeskcommCRM%20no%20seu%20GitHub%20e%20quero%20instalar%20no%20meu%20neg%C3%B3cio.)**

</div>

---

## 🎬 Por dentro

<div align="center">
<img src="docs/assets/demo-deskcomm.gif" alt="Demonstração do DeskcommCRM: inbox de WhatsApp, agentes de IA e funil de vendas" width="820">
</div>

---

## ✨ O que ele faz

| | |
|---|---|
| 🤖 **Agente de IA que trabalha de verdade** | Responde no WhatsApp com base no conhecimento do seu negócio (RAG por cliente), qualifica, move o lead no funil e sabe a hora de passar para um humano. |
| 📅 **Agenda** | Consulta horários livres e marca atendimentos pela conversa, com integração ao Google Agenda. |
| 💬 **WhatsApp do seu jeito** | Por QR code, com vários números e proteção anti-banimento, ou pelo canal oficial da Meta com templates aprovados. |
| 🗂️ **Funil que fala a sua língua** | Kanban com vocabulário configurável: lead vira *Paciente*, *Aluno* ou *Cliente*; ganho vira *Agendado* ou *Pago*. |
| 🔁 **Nenhum cliente esquecido** | Follow-up automático de conversas que esfriaram e um radar de quem está sem resposta. |
| 👥 **Equipe junto com a IA** | Inbox compartilhada, distribuição de atendimento, papéis e permissões, tudo auditado. |
| ⚙️ **Automações e webhooks** | Regras QUANDO / SE / ENTÃO e entrada de leads de landing pages, formulários, Zapier ou n8n. |
| 🔐 **LGPD e multiempresa** | Isolamento entre empresas no banco (RLS), anonimização de dados e registro de auditoria. |
| 🧠 **Escolha a sua IA** | OpenRouter, Anthropic ou OpenAI, trocável pela tela. |

---

## 🧰 Stack

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Postgres](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 🛠️ Faça você mesmo

Prefere instalar sozinho? Você precisa de uma VPS com Docker (4 GB de RAM recomendados), um domínio, uma conta grátis no [Supabase](https://supabase.com) e uma chave de IA. Dentro da VPS:

```bash
git clone https://github.com/melgarafael/DeskcommCRM.git
cd DeskcommCRM
bash hostgator-setup-kit/install.sh
```

O instalador pergunta o que é seu (domínio, chaves, senha do admin), gera o resto e sobe tudo com HTTPS. O passo a passo completo, com atualização, backup e outras hospedagens, está no **[guia original do projeto](README.deskcomm.md)**.

> Travou em algum passo? [Me chama no WhatsApp](https://wa.me/5511936205799?text=Ol%C3%A1%2C%20P%C3%A2m!%20Estou%20instalando%20o%20DeskcommCRM%20e%20travei%20num%20passo.) que eu te ajudo.

---

## 🙏 Créditos

O DeskcommCRM é criado e mantido por **[Rafael Melgaço](https://github.com/melgarafael)** e uma comunidade de centenas de contribuidores, no repositório **[melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)**. Este repositório é um fork: a documentação completa, o roadmap e as discussões estão lá.

Distribuído sob a licença **[MIT](LICENSE)**, fornecido "como está", sem garantias.

<div align="center">
<br>
<sub>Implantação e suporte por <b><a href="https://github.com/ascef182">Pâm Ascef</a></b> · <a href="https://wa.me/5511936205799">WhatsApp (11) 93620-5799</a></sub>
</div>
