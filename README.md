# Nenhuma Bala de Prata — tradução PT-BR

> ## ⚠️ Aviso importante
>
> Esta é uma **tradução não autorizada** do ensaio "No Silver Bullet" de Frederick P. Brooks, Jr. (1986), distribuída **sem fins lucrativos** com finalidade exclusivamente educacional.
>
> Existe **tradução oficial em português** no livro *"O Mítico Homem-Mês"* (Editora Campus/Elsevier Brasil) — **a leitura da edição oficial é fortemente recomendada**.
>
> 📄 **Antes de baixar, compartilhar ou reutilizar este material, leia o arquivo [`DIREITOS.md`](DIREITOS.md).**
>
> 🚨 **Detentores dos direitos:** para solicitar remoção, abra uma *issue* com título "Takedown Request". Compromisso de remoção em 72 horas, sem contestação.

---

Tradução para o português do Brasil do ensaio **"No Silver Bullet — Essence and Accident in Software Engineering"**, de **Frederick P. Brooks, Jr.**, originalmente publicado em 1986 nos *Proceedings of the IFIP Tenth World Computing Conference* e posteriormente incluído como capítulo na edição de aniversário de *The Mythical Man-Month* (Addison-Wesley, 1995).

> *"Não existe um único desenvolvimento, seja em tecnologia ou em técnica de gestão, que por si só prometa, dentro de uma década, sequer uma melhoria de uma ordem de magnitude em produtividade, confiabilidade ou simplicidade."*

## Sobre o texto

Um dos ensaios mais influentes da engenharia de software. Brooks argumenta que não há — e provavelmente nunca haverá — uma única inovação capaz de produzir ganhos de uma ordem de magnitude em produtividade, confiabilidade ou simplicidade no desenvolvimento de software, porque a dificuldade **essencial** da atividade (elaborar estruturas conceituais complexas) não pode ser atacada da mesma forma que as dificuldades **acidentais** (representação em linguagens, restrições de hardware, etc.).

As quatro propriedades essenciais do software, segundo Brooks: **complexidade**, **conformidade**, **mutabilidade** e **invisibilidade**.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| [`DIREITOS.md`](DIREITOS.md) | **Leia primeiro.** Aviso de direitos autorais, política de *takedown* e termos de uso |
| `nenhuma-bala-de-prata.tex` | Código-fonte LaTeX da tradução |
| `nenhuma-bala-de-prata.pdf` | Versão compilada pronta para leitura |
| `.gitignore` | Ignora artefatos auxiliares do LaTeX |

## Como compilar

Requer distribuição LaTeX com `pdflatex` e os pacotes `babel` (com suporte a português do Brasil), `lmodern`, `geometry`, `setspace`, `hyperref`, `enumitem`, `longtable` e `array` — todos padrão no TeX Live e MiKTeX.

```bash
pdflatex nenhuma-bala-de-prata.tex
```

Ou, via [Overleaf](https://www.overleaf.com/), basta subir o `.tex` em um projeto novo.

## Créditos

- **Autor original:** Frederick P. Brooks, Jr. (1931–2022), University of North Carolina at Chapel Hill
- **Obra original:** © Pearson Education / Addison-Wesley / Elsevier / ACM
- **Tradução PT-BR:** consulte o histórico de commits deste repositório

## Contribuições

Correções de tradução, *typos*, ajustes de diagramação e revisões técnicas são bem-vindas via *pull request* ou *issue*. Ao contribuir, você reconhece os termos descritos em [`DIREITOS.md`](DIREITOS.md).

## Direitos autorais

Este repositório **não detém** direitos sobre o conteúdo traduzido. Nenhuma licença é concedida. Leia [`DIREITOS.md`](DIREITOS.md) na íntegra antes de qualquer uso.
