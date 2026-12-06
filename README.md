# Quando Escrevo — Acervo Digital

Site oficial do estudo crítico e antologia **Quando Escrevo**, de **Erigutemberg Meneses**. O site é o prolongamento digital do livro impresso e é acessado pelos QR Codes impressos em cada página.

> *A experiência humana transformada em poesia — estudo crítico e antologia.*
> Blumenau, 2026.

---

## Sumário

- [Visão geral](#visão-geral)
- [Tese crítica](#tese-crítica)
- [Funcionalidades](#funcionalidades)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Sistema de QR Codes](#sistema-de-qr-codes)
- [Como rodar localmente](#como-rodar-localmente)
- [Como publicar](#como-publicar)
- [Como manter o acervo](#como-manter-o-acervo)
- [Detalhes técnicos](#detalhes-técnicos)
- [Acessibilidade](#acessibilidade)
- [Política editorial de conteúdo](#política-editorial-de-conteúdo)
- [Pendências antes do lançamento](#pendências-antes-do-lançamento)
- [Créditos e licença](#créditos-e-licença)
- [Contato](#contato)

---

## Visão geral

O projeto **Quando Escrevo — Acervo Digital** é um site de página única (`index.html`) que reúne, em um único endereço:

- o **estudo crítico** que sustenta o livro;
- os **poemas integrais** organizados em três regimes formais (contenção, contaminação e dispersão);
- as **faixas musicais** do projeto *Sonetos em Bossa Nova*;
- a **coordenada biográfica** do autor;
- a **obra jurídica e acadêmica** complementar;
- o **aparato de referências e créditos**.

O site foi projetado para ser:

- **único** — um só arquivo HTML, sem dependências externas;
- **estável** — cada poema e cada faixa possui um identificador permanente que corresponde ao QR Code do livro impresso;
- **honesto** — onde o texto integral de um poema ainda não foi localizado, o site diz *"não localizado"* e explica o critério verificável que contaria como encontrado.

### O livro

| Dado | Valor |
|---|---|
| Título | *Quando Escrevo* |
| Subtítulo | A experiência humana transformada em poesia — estudo crítico e antologia |
| Autor | José Erigutemberg Meneses de Lima |
| Cidade | Blumenau, Santa Catarina |
| Ano | 2026 |
| Natureza | Estudo crítico + antologia (não é biografia nem autobiografia) |
| Obras antologiadas | *Portas da Solidão* (1996), *Raptos Líricos — Sonetos* (2005), *Rotas de Outono* (2020) |

---

## Tese crítica

A poética de Erigutemberg Meneses opera em **três regimes formais complementares**:

| Regime | Forma | Função | Obras principais |
|---|---|---|---|
| **Contenção** | Soneto clássico | Tornar o afeto verificável, contar cada passo | *Portas da Solidão*, *Muitas Almas*, *Há Sempre Uma Mulher* |
| **Contaminação** | Sonetilho / cordilho | Misturar tradições, desestabilizar hierarquias | *Raptos Líricos — Sonetos* (2005) |
| **Dispersão** | Verso livre / poema longo | Deixar o afeto respirar sem contagem | *Rotas de Outono* (2020) |

A dimensão **translinguística e transmidiática** (traduções, *Sonetos em Bossa Nova*, QR Codes) não substitui as formas anteriores — prolonga suas possibilidades de existência e recepção.

---

## Funcionalidades

- ✅ **Página única, sem dependências externas** — funciona offline após aberta.
- ✅ **Responsivo** — mobile, tablet e desktop.
- ✅ **Filtro de poemas por regime** — Todos · Sonetos · Sonetilhos/Cordilhos · Verso Livre.
- ✅ **Menu mobile** com toggle e fechamento automático ao clicar em link.
- ✅ **Destaque automático** da seção ativa no menu (via `IntersectionObserver`).
- ✅ **Blocos de "não localizado"** com critério verificável (política editorial).
- ✅ **CSS de impressão** — gera uma versão limpa para PDF ou leitura em papel.
- ✅ **Acessibilidade** — `prefers-reduced-motion`, foco visível, ARIA no menu, contraste adequado.
- ✅ **SEO e Open Graph básicos** (meta `description`, `author`, `theme-color`).

---

## Estrutura do projeto
