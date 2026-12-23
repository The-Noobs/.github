# 💬 Padrão de Discussions da The Noobs

Como usamos o GitHub Discussions em todos os repositórios da organização. Este é o padrão. Um repositório pode ter formulário próprio quando precisa de campos específicos (exemplo: `thenoobs-architecture`).

> [!IMPORTANT]
> Este repositório é público. Nada de segredo, credencial, dado de cliente ou contrato com terceiro aqui nem em nenhuma thread.

## 🗂 Três categorias

| Categoria | Slug | Formato | Quem abre | Use quando |
| --- | --- | --- | --- | --- |
| 📣 **Avisos** | `avisos` | Anúncio | Maintainers | Mudança aceita que passa a valer |
| 🧭 **Propostas de mudança** | `propostas-de-mudança` | Thread aberta | Qualquer pessoa | Há um problema e a solução ainda está em aberto |
| ❓ **Dúvidas** | `dúvidas` | Q&A, com resposta marcável | Qualquer pessoa | "Por que é assim?", "onde isso encaixa?" |

A fronteira é nítida: resultado, debate, pergunta. Ideia crua vai em 🧭 Propostas de mudança, sem opções fechadas. Categoria nova só nasce quando o uso mostrar que falta (mesma razão do [ADR 0006](https://github.com/The-Noobs/thenoobs-architecture/blob/main/decisoes/0006-reduzir-as-categorias-de-discussions-para-tres.md)).

## 📄 Formulários

Os formulários ficam em [`DISCUSSION_TEMPLATE/`](../.github/DISCUSSION_TEMPLATE) e valem para todo repositório sem formulário próprio. O GitHub casa o formulário com a categoria pelo **nome do arquivo igual ao slug**, com acento:

| Arquivo | Categoria |
| --- | --- |
| `propostas-de-mudança.yml` | 🧭 Propostas de mudança |
| `dúvidas.yml` | ❓ Dúvidas |

Avisos não tem formulário: só maintainers postam.

## 🏷 Padrão de título e labels

| Categoria | Prefixo do título | Label |
| --- | --- | --- |
| Propostas de mudança | `🧭 [Proposta]: ` | `proposta` |
| Dúvidas | `❓ [Dúvida]: ` | `dúvida` |

O título descreve o assunto, não a conclusão: `🧭 [Proposta]: Como versionar o contrato da API de pagamentos`.

## ✅ Regras de toda thread

1. 🎯 **Comece pelo problema.** Proposta que já traz a solução escolhida é comunicado.
2. 🔀 **Traga pelo menos duas opções reais**, incluindo as descartadas e o motivo.
3. ⚖ **Argumento com base**: cite princípio, ADR ou restrição concreta. Preferência pessoal não conta.
4. ↩ **Diga o custo de reverter**: barato, médio ou caro.
5. 👥 **Marque quem é afetado.** Decisão sem quem mantém o repositório afetado não vale.
6. 🤝 **Discorde da ideia, nunca da pessoa.**
7. 🗣 **O argumento só conta se estiver na thread.** O que ficou no chat não existe daqui a seis meses.
8. 🔒 **Nada sensível**: sem segredo, credencial, dado de cliente ou contrato com terceiro.

## 🔄 Ciclo de vida

```text
🗣 Discussão → 📝 PR ou ADR (com link da thread) → 👀 Revisão → ✅ Aceito → 📣 Aviso
```

- Mudança estrutural (fronteira de serviço, padrão transversal, segurança) vira ADR em [`thenoobs-architecture`](https://github.com/The-Noobs/thenoobs-architecture).
- Mudança de conteúdo (produto, página, estrutura do handbook) vira PR no repositório dono.
- Thread respondida ou decidida é **fechada com o link do resultado**. Dúvida respondida tem a resposta marcada.

## 🚫 O que não pertence às Discussions

| Assunto | Vá para |
| --- | --- |
| Bug ou erro de código | Issue no repositório do serviço |
| Tarefa com dono e prazo | Issue |
| Escolha reversível em um dia, invisível para os outros | PR no próprio repositório |
| Segredo, credencial, dado de cliente | Lugar nenhum. Use o gestor de segredos |
