# 📚 H2Next — Biblioteca de Comandos Oficiais do ChatGPT 2026

> Referência técnica profissional e verificada dos comandos, atalhos, deep links e recursos oficiais do **ChatGPT Desktop**, **Codex** e **Work** — organizada para uso no dia a dia.

<div align="center">

![Capa do eBook](cover.png)

**Edição 26/11/2026 · Português do Brasil · 30 páginas**

[![eBook PDF](https://img.shields.io/badge/eBook-PDF-00ebe5?style=for-the-badge&logo=adobe-acrobat-reader&logoColor=white)](H2Next_Biblioteca_Comandos_ChatGPT_2026_EBOOK.pdf)
[![Fonte HTML](https://img.shields.io/badge/Fonte-HTML-00f0a0?style=for-the-badge&logo=html5&logoColor=white)](H2Next_Biblioteca_Comandos_ChatGPT_2026_EBOOK.html)
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-CC%20BY%204.0-9fb0c5?style=for-the-badge)](LICENSE)

</div>

---

## 📖 Sobre o projeto

Este repositório contém um **eBook profissional** que reúne, de forma organizada e verificável, a biblioteca completa de comandos oficiais do ChatGPT — uma referência prática para profissionais, times de tecnologia e entusiastas que usam o ChatGPT, Codex e Work no fluxo de trabalho diário.

O conteúdo foi extraído e cruzado com a **documentação oficial da OpenAI**, e cada entrada recebe uma **marca de status** que indica o nível de comprovação:

| Marca | Significado |
|-------|-------------|
| `[OFICIAL]` | Aparece na documentação oficial consultada da OpenAI. |
| `[CONDICIONAL]` | Oficial, mas depende de plano, ambiente, ferramenta, versão, permissões ou disponibilidade gradual. |
| `[HISTÓRICO]` | Recurso ou comando oficial documentado em versão anterior; pode ter mudado ou deixado de existir. |
| `[NÃO OFICIAL]` | Convenção de prompt; não é comando executável da plataforma. |
| `[NÃO CONFIRMADO]` | Alegação de internet sem documentação oficial suficiente. |

> ⚠️ **Princípio editorial:** toda entrada é rastreável até uma fonte oficial da OpenAI, ou claramente marcada como não oficial/não confirmada. O objetivo é entregar uma referência prática e honesta — sem inflar promessas, sem tratar rumor como recurso.

## ✨ Destaques

- ✅ **32 comandos com barra (`/`)** agrupados por função (conversas, ambiente, planejamento, modelo, status, projetos)
- ✅ **Atalhos de teclado completos** para Windows e macOS, organizados por contexto
- ✅ **Deep links `codex://`** oficiais e parâmetros documentados
- ✅ **Recursos oficiais** (pesquisa, imagens, voz, dados, projetos, memória, GPTs, Skills)
- ✅ **Desmistificação de "comandos secretos"** e rumores da internet
- ✅ **Diferença clara** entre comando, atalho, recurso e prompt
- ✅ **Fontes oficiais** consultadas, com data de verificação
- 🎨 **Tema escuro** alinhado à identidade visual da H2Next (ciano/verde sobre fundo azul-preto)

## 📂 Estrutura do repositório

```
.
├── H2Next_Biblioteca_Comandos_ChatGPT_2026_EBOOK.pdf   # eBook final (30 páginas)
├── H2Next_Biblioteca_Comandos_ChatGPT_2026_EBOOK.html  # Fonte HTML editável
├── cover.png                                            # Imagem da capa (preview)
├── assets/
│   ├── logo-h2next.png                                  # Logotipo H2Next
│   └── icon-h2next.png                                  # Ícone H2Next
├── README.md
└── LICENSE
```

## 📑 Sumário do eBook

1. Como ler este catálogo
2. Comandos oficiais com barra (`/`)
3. Como descobrir os comandos disponíveis na sua conta
4. Atalhos de teclado — Windows
5. Atalhos de teclado — macOS
6. Deep links e esquemas oficiais do Codex Desktop
7. Recursos oficiais do ChatGPT (não são comandos com `/`)
8. Comandos de barra históricos / legados
9. Comandos "secretos", ocultos e rumores
10. Diferença entre comando, atalho, recurso e prompt
11. Fontes oficiais consultadas
12. Conclusão e limites de abrangência

## 🚀 Como usar

### Apenas ler

Baixe o arquivo [`H2Next_Biblioteca_Comandos_ChatGPT_2026_EBOOK.pdf`](H2Next_Biblioteca_Comandos_ChatGPT_2026_EBOOK.pdf) e abra em qualquer leitor de PDF.

### Editar / regenerar

O eBook foi gerado a partir de um HTML que usa apenas CSS padrão. Para editar o conteúdo ou ajustar o design:

1. Edite o arquivo HTML diretamente, ou regenere-o a partir do script Python na pasta `scripts/` do projeto original.
2. Para converter HTML → PDF, use qualquer motor baseado em Chromium (Playwright, Puppeteer, ou o comando de impressão do navegador com tamanho de página `720 × 1020 px`):

   ```bash
   # Exemplo com Playwright (Node.js)
   npx playwright install chromium
   node convert.js  # veja a skill PDF para o script html2pdf
   ```

## 🔍 Veracidade e limites

A lista de comandos com `/` documentada aqui é a **referência do aplicativo desktop ChatGPT/Codex**, não uma lista universal para todos os ambientes. A própria documentação da OpenAI diz que os comandos variam conforme ambiente, plano e acesso.

**Para ver os comandos realmente disponíveis no seu aplicativo:**

1. Digite `/` no campo de mensagem e consulte as opções apresentadas.
2. Digite `$` para verificar Skills habilitadas no ambiente.
3. Abra **Configurações › Atalhos de teclado** para conferir as combinações da sua instalação.

Não existe evidência pública de uma lista completa de *comandos secretos* universais do ChatGPT. **Não invente nem confunda rumores com funções oficiais.**

## 📌 Sobre a H2Next

A **H2Next** é a marca responsável por esta edição técnica. O logotipo e o ícone (`assets/`) são usados aqui apenas como elementos de identidade visual do eBook e não são licenciados para uso externo sem autorização.

## 📄 Licença

- **Conteúdo do eBook (texto, estrutura, design):** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) — você pode compartilhar e adaptar, com atribuição à H2Next.
- **Logotipo e ícone da H2Next (`assets/`):** **não são cobertos pela licença CC BY**. São marcas da H2Next e não devem ser reutilizados sem autorização expressa.
- **Comandos, atalhos e nomes de produtos (ChatGPT, Codex, OpenAI):** pertencem aos respectivos detentores; este projeto é uma referência independente e não tem afiliação oficial com a OpenAI.

## 🤝 Contribuições

Encontrou um erro, um comando desatualizado ou quer sugerir uma melhoria? Abra uma **Issue** ou envie um **Pull Request**. Contribuições que adicionem ou corrijam entradas devem sempre citar a **fonte oficial** correspondente.

## ⭐ Apoie

Se este eBook foi útil, deixe uma ⭐ no repositório — isso ajuda mais pessoas a encontrá-lo.

**Repositório:** https://github.com/luizhenriqueamadeu/ebook_comandos_chatgpt

---

<div align="center">

**H2Next · Edição 2026.11 · Português do Brasil**

*Use com clareza. Verifique sempre no aplicativo.*

</div>
