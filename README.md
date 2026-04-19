# Nenhuma Bala de Prata — tradução PT-BR

Tradução para o português do Brasil do ensaio **"No Silver Bullet — Essence and Accident in Software Engineering"**, de **Frederick P. Brooks, Jr.** (1986).

> *"Não existe um único desenvolvimento, seja em tecnologia ou em técnica de gestão, que por si só prometa, dentro de uma década, sequer uma melhoria de uma ordem de magnitude em produtividade, confiabilidade ou simplicidade."*

## Sobre o texto

Publicado originalmente nos *Proceedings of the IFIP Tenth World Computing Conference* (H.-J. Kugler, ed., Elsevier Science B.V., Amsterdam, 1986, pp. 1069–76) e posteriormente incluído como capítulo na edição de aniversário de *The Mythical Man-Month* (Addison-Wesley, 1995), este ensaio é um dos textos mais influentes da engenharia de software. Brooks argumenta que não há — e provavelmente nunca haverá — uma única inovação capaz de produzir ganhos de uma ordem de magnitude em produtividade, confiabilidade ou simplicidade no desenvolvimento de software, porque a dificuldade essencial da atividade (elaborar estruturas conceituais complexas) não pode ser atacada da mesma forma que as dificuldades acidentais (representação em linguagens, restrições de hardware, etc.).

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `nenhuma-bala-de-prata.tex` | Código-fonte LaTeX da tradução |
| `nenhuma-bala-de-prata.pdf` | Versão compilada pronta para leitura |
| `DIREITOS.md` | Nota sobre direitos autorais e uso |
| `.gitignore` | Ignora arquivos auxiliares do LaTeX |

## Como compilar

Requer uma distribuição LaTeX com `pdflatex` e os pacotes `babel` (com suporte a português do Brasil), `lmodern`, `geometry`, `setspace`, `hyperref` e `enumitem` — todos padrão em instalações comuns do TeX Live ou MiKTeX.

```bash
pdflatex nenhuma-bala-de-prata.tex
```

Ou, via Overleaf, basta subir o `.tex` em um novo projeto.

## Créditos

- **Autor original:** Frederick P. Brooks, Jr. (1931–2022), University of North Carolina at Chapel Hill
- **Tradução:** veja histórico de commits
- **Obra original:** © Frederick P. Brooks / Addison-Wesley / Elsevier

## Direitos autorais

O texto original é protegido por direitos autorais. Leia o arquivo [`DIREITOS.md`](DIREITOS.md) antes de redistribuir ou reutilizar este material.

## Contribuições

Correções de tradução, typos, ajustes de diagramação e revisões técnicas são bem-vindas via *pull request* ou *issue*.
