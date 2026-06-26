---
title: Pixi til dokumentation
layout: home
nav_order: 1
---


<div style="background:#e4dfe8; padding:10px; border-radius:6px;">
<h1><strong>PIXI til dokumentation</strong></h1>
Vejledningen er en skalerbar skabelon, der er sat op til at hjælpe OS2 projekter og produkter med at bygge gode overskuelige dokumentationssider.<br>
Skabelonen hjælper med en hurtig opstart og understøtter en stabil struktur.<br><br>

Vejledningen er opdelt i 12 trin, som ses i menuen.

</div>

<br><br><br><br>

Hvis du ikke har en bruger på GitHub, skal du oprette en først: [https://github.com](https://github.com)<br><br>

![Billede af github forside](docs/images/00_opret_profil.png)

<br><br>
### Vejledning som pdf

[Download vejledning](docs/documents/Pixivejledning_just-the-docs.pdf)

<br><br>
### Hvordan kan du bruge siden

Under menupunktet Trin \| samlet er det meste af koden sat op med html for at lave trinene, så de kan foldes ud. Billeder og link er også lagt ind med html. Den grå/lilla boks i toppen af forsiden er lagt ind med html og en smule css.

Menupunkterne Trin 1 - 12 er sat op med markdown og billeder og link er lagt ind med markdown.

**Filtype**: Alle filer er markdownfiler og gemmes som .md<br>
Adskild filnavne der består af flere ord med underscore, FX my_first_page.md

Linjeskift kan i markdown laves med to linjeskift og i både markdown og html med \<br>

**Menupunkterne**: fremstår som et mappetræ i github, [det kan ses her](https://github.com/OS2Valghalla/OS2valghalla-3-pixi/tree/main/docs) - alle mapperne i denne PIXI indeholder kun én fil: index, hvilket er den første fil, der altid kigges efter, når siden renderes. Man kan sagtens have flere filer.

**Header**: Der skal altid skrives en header i filen, ellers vises den ikke - se hvordan man gør i filerne.

Man kan se, hvordan siden og ændringer ser ud under fanen/tab: Preview og foretage ændringer ved at vælge fanen/tab: Edit og/eller blyant.

Der er i denne PIXI oprettet to mapper, en til dokumenter (til download) og en til billeder. Alle de andre sider henviser til dokumenter/billeder i disse mapper, på den måde, skal det kun vedligeholdes et sted.

Mappe og filnavne skal altid være med **små bogstaver** og adskilles med **underscore**.

Så er der bare tilbage at sige: God fornøjelse - og husk, hvis det driller, kan man altid starte forfra eller spørge en ven :smile:


<!--
Første ændring i index.md filen (:

udkommentering af standard teksten.
Udkommentering gøres med <!-- teksten


This is a *bare-minimum* template to create a Jekyll site that uses the [Just the Docs] theme. You can easily set the created site to be published on [GitHub Pages] – the [README] file explains how to do that, along with other details.

If [Jekyll] is installed on your computer, you can also build and preview the created site *locally*. This lets you test changes before committing them, and avoids waiting for GitHub Pages.[^1] And you will be able to deploy your local build to a different platform than GitHub Pages.

More specifically, the created site:

- uses a gem-based approach, i.e. uses a `Gemfile` and loads the `just-the-docs` gem
- uses the [GitHub Pages / Actions workflow] to build and publish the site on GitHub Pages

Other than that, you're free to customize sites that you create with this template, however you like. You can easily change the versions of `just-the-docs` and Jekyll it uses, as well as adding further plugins.

[Browse our documentation][Just the Docs] to learn more about how to use this theme.

To get started with creating a site, simply:

1. click "[use this template]" to create a GitHub repository
2. go to Settings > Pages > Build and deployment > Source, and select GitHub Actions

If you want to maintain your docs in the `docs` directory of an existing project repo, see [Hosting your docs from an existing project repo](https://github.com/just-the-docs/just-the-docs-template/blob/main/README.md#hosting-your-docs-from-an-existing-project-repo) in the template README.

----

[^1]: [It can take up to 10 minutes for changes to your site to publish after you push the changes to GitHub](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll#creating-your-site).

[Just the Docs]: https://just-the-docs.github.io/just-the-docs/
[GitHub Pages]: https://docs.github.com/en/pages
[README]: https://github.com/just-the-docs/just-the-docs-template/blob/main/README.md
[Jekyll]: https://jekyllrb.com
[GitHub Pages / Actions workflow]: https://github.blog/changelog/2022-07-27-github-pages-custom-github-actions-workflows-beta/
[use this template]: https://github.com/just-the-docs/just-the-docs-template/generate
-->
