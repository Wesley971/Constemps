<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner-nuit.svg">
  <img src="docs/banner-jour.svg" alt="" width="100%">
</picture>

<h1 align="center">Constemps</h1>

<p align="center"><em>Un peu, chaque jour.</em></p>

<p align="center">App web de révision espacée (flashcards, moteur FSRS) qui protège la régularité plutôt que le bachotage, et qui vérifie la compréhension avec une IA, pas seulement la mémoire.</p>

<p align="center">TypeScript · React · NestJS · Prisma · MySQL · Docker · Gemini</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/05-accueil-nuit.png">
  <img src="docs/screenshots/01-accueil.png" alt="Accueil sur ordinateur : la lanterne du jour, le message de la semaine et les decks sur leur corde">
</picture>

## Ce que j'ai construit

- **Révision espacée** avec l'algorithme FSRS (ts-fsrs) et un palier quotidien par deck : les révisions dues passent avant les cartes neuves, pour garder une charge raisonnable.
- **IA Gemini centralisée** : évaluation des réponses libres avec un retour pédagogique, génération de cartes, messages du tableau de bord.
- **Sécurité** : JWT en cookie httpOnly, rate limiting, Helmet.
- **Accessibilité** : audit WCAG, ARIA, navigation au clavier.
- **Interface** d'inspiration japonaise, pensée mobile d'abord, avec mode jour, nuit ou auto.
- Testée par de vrais utilisateurs, retours intégrés version après version.

<table>
  <tr>
    <td width="60%" valign="top">
      <img src="docs/screenshots/03-revision-ia.png" alt="Révision d'une question ouverte : verdict de l'IA, points forts, points à améliorer et réponse de référence"><br>
      <sub>Une question ouverte corrigée par l'IA.</sub>
    </td>
    <td width="40%" valign="top">
      <img src="docs/screenshots/06-mobile.png" alt="Sur mobile : l'accueil et une carte en cours de révision"><br>
      <sub>Sur mobile.</sub>
    </td>
  </tr>
</table>

<sub>Captures prises sur un compte de démonstration, avec des données inventées.</sub>

## État du projet

En pause depuis octobre 2026 et sans démo en ligne (l'ancien serveur a été fermé). Le code est fonctionnel et se lance entièrement en local. Redéploiement : [`DEPLOYMENT.md`](DEPLOYMENT.md).

## Lancer en local

Prérequis : Node.js 22.12+, Docker, une clé [Gemini](https://aistudio.google.com/apikey) (facultative : sans elle, l'app marche sans les fonctions IA).

```bash
docker compose up -d                          # MySQL
cp apps/api/.env.example apps/api/.env        # renseigner JWT_SECRET et GEMINI_API_KEY
cd apps/api && npm install && npx prisma generate && npx prisma migrate deploy && cd ../..
cd apps/web && npm install && cd ../..
npm install && npm run dev                    # API + front, sur http://localhost:5173
```

Guide pas à pas et dépannage : [`docs/LANCER-EN-LOCAL.md`](docs/LANCER-EN-LOCAL.md).

---

Wesley Abdoul, développeur full stack TypeScript · [LinkedIn](https://www.linkedin.com/in/wesley-abdoul-ab2b36313) · [Portfolio](https://wesley971.github.io/Portfolio-Gold/)

© 2026 Wesley Abdoul. Tous droits réservés. Code visible à titre de démonstration, réutilisation interdite sans mon accord écrit.
