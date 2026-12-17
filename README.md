<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&height=140&color=0:16131f,60:6a45d6,100:ff4545&text=The%20Velops&fontColor=ffffff&fontSize=52&fontAlignY=55" alt="The Velops">

<p align="center">
  <a href="https://the-velops.vercel.app"><img src="https://img.shields.io/badge/ver_o_site-the--velops.vercel.app-6a45d6?style=for-the-badge&logo=vercel&logoColor=white" alt="Ver o site"></a>
  <img src="https://img.shields.io/badge/Inteli_%C3%97_JLL-M%C3%B3dulo_4-ff4545?style=for-the-badge" alt="Inteli × JLL, Módulo 4">
</p>

One-pager do **grupo 05 (turma 26) do Inteli**, que construiu com a **JLL** uma plataforma IoT para gestão de facilities no Módulo 4 (Solução para IoT).

O site apresenta o time, o que cada pessoa fez em cada sprint, o contexto do problema trazido pela JLL, como a solução funciona (com um modelo 3D do nó), o Inteli e o Módulo 4, e um agradecimento aos professores.

## O que tem na página

- **Equipe:** 7 integrantes, com perfil, curso, destaque no módulo e LinkedIn.
- **Sprints 1 a 5:** o que cada um entregou, a partir dos cards do GitLab.
- **Projeto:** o problema, a solução, o modelo 3D do nó IoT, fotos reais e as entregas v0.1 a v0.4.
- **Inteli e Módulo 4:** história, metodologia por projetos e conteúdos do módulo.
- **Agradecimentos:** orientadora e professores do módulo.

## Como foi feito

Um único `index.html` estático, sem build: HTML, CSS e JavaScript puros, com [three.js](https://threejs.org/) para o modelo 3D. Funciona no computador e no celular.

```
index.html   página inteira (estilos e scripts inclusos)
img/         fotos do time, dos professores e do protótipo
```

Para abrir localmente:

```bash
python -m http.server 8765
# e acesse http://127.0.0.1:8765
```

## Deploy

Publicado na Vercel: **https://the-velops.vercel.app**

---

<sub>Feito por Arthur Ventura para o grupo The Velops · Inteli × JLL · 2026</sub>
