# Pages non indexées par Google : fluxintelligent.com (mise à jour du 17/11/2026, après corrections)

## Synthèse

- **Statut Google :** inspection API du 17/11 (compte propriétaire `fluxintelligent-owner`).
- **Contrôles techniques :** les 14 pages répondent en 200, avec une canonique auto-référente, `index, follow`, autorisées par robots.txt et présentes dans le sitemap. **Aucun blocage technique.**
- **Cause dominante confirmée : le maillage interne.**
  - Pages orphelines ou à peine reliées.
  - Liens surtout issus de pages sœurs elles-mêmes non indexées, ou des listes de catégorie et de blog.
  - Google ne cite aucune page référente pour 11 des 14 pages : il ne les connaît que par le sitemap.
- **Pas de fusion ni de réécriture importante sans accord.** Aucune demande d'indexation possible par API.

| URL | Priorité | Statut GSC avant (17/11) | Statut GSC après | Cause confirmée / hypothèse | Correction réalisée | Liens internes ajoutés (depuis des pages indexées) | Tests | Action Google restante |
|---|---|---|---|---|---|---|---|---|
| `/agence-ia-immobilier-maroc/` | **P1** | Inconnue de Google | en attente d'exploration | **confirmée** : orpheline (0 lien entrant, inaccessible depuis l'accueil). Cannibalisation du title avec l'article immobilier (même requête de tête). | title Rank Math : « IA immobilier Maroc : agent IA pour agences et promoteurs » devient « **Agence IA immobilier Maroc \| Agent IA agences et promoteurs** ». H1, contenu et canonique inchangés. | article `/ia-pour-immobilier-au-maroc-…/` (ancre « agence IA immobilier au Maroc ») ; hub `/agents-ia/` (bloc « Par métier »). Profondeur : aucune, puis 2. | public 200, title vérifié, 70/70 | **« Demander une indexation » dans l'interface Search Console** |
| `/agent-ia-cabinet-dentaire-maroc/` | P2 | Détectée, non explorée | en attente | liens surtout depuis des pages sœurs ; demande d'exploration faible. Hypothèse : gabarit proche des pages métiers sœurs (similarité 0,31 à 0,34). | aucune modification de contenu | `/agents-ia/`, `/chatbots-experience-client/prise-de-rendez-vous-ia/`. Profondeur : 3, puis 2. | 70/70 | nouvelle exploration |
| `/agent-ia-pharmacie-maroc/` | P2 | Détectée | en attente | idem | aucune | `/agents-ia/`, `/chatbots-experience-client/chatbot-whatsapp-maroc/` | 70/70 | nouvelle exploration |
| `/agent-ia-clinique-veterinaire-maroc/` | P2 | Détectée | en attente | 2 liens de contenu seulement | aucune | `/agents-ia/`, `/…/prise-de-rendez-vous-ia/`. Profondeur : 3, puis 2. | 70/70 | nouvelle exploration |
| `/agent-ia-institut-beaute-maroc/` | P2 | Détectée | en attente | 2 liens de contenu seulement | aucune | `/agents-ia/`, `/…/prise-de-rendez-vous-ia/`. Profondeur : 3, puis 2. | 70/70 | nouvelle exploration |
| `/confirmation-commande-cod-whatsapp-maroc/` | P2 | Détectée | en attente | 1 seul lien de contenu (catégorie) | aucune | `/chatbots-experience-client/chatbot-whatsapp-maroc/`, `/ecommerce-automatise-ia/` | 70/70 | nouvelle exploration |
| `/food-cost-restaurant-prix-achat/` | P2 | Inconnue | en attente | 1 seul lien (liste du blog) | aucune | `/automatisation-ia-cafes-maroc-2025/` | 70/70 | nouvelle exploration |
| `/automatisation-centre-de-formation-maroc/` | P2 | Détectée | en attente | **confirmée : orpheline** | aucune | `/gestion-ecole-privee-frais-scolarite/`, `/automatisation-des-processus/automatisation-administrative/`. Profondeur : aucune, puis 2. | 70/70 | nouvelle exploration |
| `/suivi-relance-devis-sans-double-saisie/` | P2 | Détectée | en attente | pas de lien depuis le service « relances » | aucune | `/crm-ventes-marketing-ia/relances-commerciales-automatisees/`. Profondeur : 3, puis 2. | 70/70 | nouvelle exploration |
| `/comparer-devis-automatisation-ia-maroc/` | P2 | Inconnue | en attente | publiée le 02/11 : délai normal | aucune | `/automatisation-des-processus/automatisation-administrative/`. Profondeur : 3, puis 2. | 70/70 | nouvelle exploration |
| `/rapprochement-encaissements-cod/` | P2 | Inconnue | en attente | publiée le 17/11 | aucune | `/ecommerce-automatise-ia/` | 70/70 | nouvelle exploration |
| `/automatisation-ia-agence-transport/` | P3 | Explorée, non indexée (04/08) | en attente | dernière exploration **antérieure** à l'enrichissement du 03/11 (2 367 mots aujourd'hui) | aucune : contenu déjà substantiel | aucun | 70/70 | nouvelle exploration (option : demande manuelle) |
| `/workflow-ia-coach-musculation-maroc-2025/` | P3 | Explorée, non indexée (06/09) | inchangé | **hypothèse** : contenu générique grand public, hors cœur de cible B2B, année « 2025 » datée, emojis dans les intertitres | **aucune** : proposition ci-dessous | aucun | 70/70 | aucune avant décision |
| `/ia-salon-coiffure-automatisation/` | P3 | Explorée, non indexée (16/06) | inchangé | **confirmée** : contenu mince (418 mots), liste générique, sans prérequis, limites ni indicateurs | **aucune** : enrichissement rédigé (`exec/html/ia-salon-coiffure-automatisation.html`), bloqué par la règle Surfer 80–90 | aucun | 70/70 | aucune avant enrichissement |

## Propositions soumises à accord (non appliquées)

1. **Coach musculation :** consolider vers l'article `/fidelisation-salle-de-sport/` (4505, programmé le 18/11) par une 301, une fois cet article publié et indexable. Sinon, réécrire l'article en cas B2B (salle de sport ou coach) et retirer « 2025 ».
2. **Salon de coiffure :** appliquer l'enrichissement déjà rédigé dès qu'un score Surfer entre 80 et 90 est vérifié (quota épuisé). Lien prévu ensuite depuis `/chatbots-experience-client/prise-de-rendez-vous-ia/`.
3. **Pages métiers (dentaire, pharmacie, vétérinaire, beauté) :** si elles restent non explorées 4 à 6 semaines après ces liens, différencier leur gabarit (cas d'usage propres à chaque métier) pour réduire la similarité entre pages sœurs.
4. **P1 :** le schéma Rank Math de la page est « Article ». Un type « WebPage / Service » correspondrait mieux à une page commerciale. Non modifié : changement de schéma, sans effet bloquant.

## Liens ajoutés (9 pages sources, contenu brut : ajout seul ; sauvegardes dans `backup/maillage/`)

- `/ia-pour-immobilier-au-maroc-…/` (3815)
- `/agents-ia/` (3773)
- `/chatbots-experience-client/prise-de-rendez-vous-ia/` (4003)
- `/chatbots-experience-client/chatbot-whatsapp-maroc/` (3419)
- `/automatisation-ia-cafes-maroc-2025/` (3208)
- `/ecommerce-automatise-ia/` (3293)
- `/crm-ventes-marketing-ia/relances-commerciales-automatisees/` (4007)
- `/gestion-ecole-privee-frais-scolarite/` (4509)
- `/automatisation-des-processus/automatisation-administrative/` (4000)

Détail : `resultats/maillage-ajouts.json`. Mesures avant/après : `resultats/maillage-avant.json` et `resultats/maillage-apres.json`.

**Retour arrière :** restaurer le champ `content.raw` de la sauvegarde horodatée de chaque page. Pour le title de P1 : `backup/maillage/rankmath-4489-avant.json`.

## Suivi

### Relevé GSC du 17/11, 12:10 UTC (quelques heures après le maillage)

Aucune page indexée, statuts inchangés ou fluctuants. C'est attendu : Google n'est pas repassé.

| URL | Couverture | Dernière exploration | Pages référentes vues par Google |
|---|---|---|---|
| `/agence-ia-immobilier-maroc/` (P1) | Google ne reconnaît pas cette URL | – | 0 |
| `/agent-ia-cabinet-dentaire-maroc/` | Détectée, non indexée | – | 0 |
| `/agent-ia-pharmacie-maroc/` | Détectée, non indexée | – | 0 |
| `/agent-ia-clinique-veterinaire-maroc/` | Google ne reconnaît pas cette URL | – | 0 |
| `/agent-ia-institut-beaute-maroc/` | Détectée, non indexée | – | 0 |
| `/confirmation-commande-cod-whatsapp-maroc/` | Détectée, non indexée | – | 0 |
| `/food-cost-restaurant-prix-achat/` | Détectée, non indexée | – | 0 |
| `/automatisation-centre-de-formation-maroc/` | Détectée, non indexée | – | 0 |
| `/suivi-relance-devis-sans-double-saisie/` | Google ne reconnaît pas cette URL | – | 0 |
| `/comparer-devis-automatisation-ia-maroc/` | Google ne reconnaît pas cette URL | – | 0 |
| `/rapprochement-encaissements-cod/` | Google ne reconnaît pas cette URL | – | 0 |
| `/automatisation-ia-agence-transport/` | Explorée, non indexée | 2026-08-04 | 2 |
| `/workflow-ia-coach-musculation-maroc-2025/` | Explorée, non indexée | 2026-09-06 | 1 |
| `/ia-salon-coiffure-automatisation/` | Explorée, non indexée | 2026-06-16 | 1 |

**Sitemap :** non resoumis. Dernière soumission le 17/11 à 11:45, acceptée.

### Demandes d'indexation manuelles (API indisponible pour cette action)

1. **`https://fluxintelligent.com/agence-ia-immobilier-maroc/`** : maintenant.
2. **`https://fluxintelligent.com/automatisation-ia-agence-transport/`** : pertinent, car le contenu a été enrichi le 03/11 après la dernière exploration du 04/08.

**Procédure :** Search Console > Inspection de l'URL > coller l'URL > « Demander une indexation ». Ne pas le faire pour les pages P3 non enrichies.

### Contrôles programmés (dans cette session)

| Date | Contrôle | Identifiant de la tâche |
|---|---|---|
| **01/12/2026, 09:10 UTC** | statuts des 14 pages, plus publication et indexabilité de 4505 | `trig_015VYrtNQeZtv7wHKtaLVche` |
| **22/12/2026, 09:10 UTC** | bilan à 5 semaines : différenciation des pages métiers, pertinence des pages sources, aucun lien artificiel | `trig_01TC2m6WTpsSopqyoym9ZGy8` |

## Décisions P3 (17/11)

### Coach musculation (3234) : pas de fusion, deux contenus distincts

| | `/workflow-ia-coach-musculation-maroc-2025/` (actuel) | `/fidelisation-salle-de-sport/` (4505, programmé le 18/11) |
|---|---|---|
| Intention | grand public : un pratiquant obtient un programme et un plan alimentaire d'une IA | B2B gérant de salle : repérer les abonnés sur le départ, relances, renouvellements |
| Volume | 919 mots, intertitres à emojis, « 2025 » dans le titre | 2 043 mots, structure méthodique |
| Risque | conseils d'entraînement et de nutrition nominatifs générés par une IA, angle « IA contre coach humain » | – |

- **Proposition B2B préparée, non publiée :** `exec/html/workflow-ia-coach-musculation-maroc-2025-B2B-proposition.html`.
  - Cible : le coach indépendant ou le studio (accueil, rappels de séances, suivi hebdomadaire, brouillon de programme **validé par le coach**, forfaits et paiements, limites médicales et loi 09-08).
  - Intention distincte de 4505, vers lequel elle renvoie une seule fois.
  - URL conservée. Title proposé sans « 2025 ».
  - Aucun chiffre ni témoignage inventé ; seuls les tarifs déjà publiés par Flux Intelligent.
- **Conditions de publication :** votre accord, plus un score Surfer officiel entre 80 et 90, plus 4505 publié et indexable (pour le lien).

### Salon de coiffure (3299) : enrichissement relu, conservé en brouillon

- **Fichier :** `exec/html/ia-salon-coiffure-automatisation.html` (environ 1 700 mots).
- **Contrôle des faits :** conforme.
  - Seuls tarifs : ceux déjà publiés (3 000 DH ; 8 000 à 80 000 DH).
  - Fenêtre de 24 heures WhatsApp et modèles validés par Meta : exact.
  - Loi 09-08 et CNDP mentionnées avec prudence.
  - Aucun résultat promis.
- **Pertinence :** intention « logiciel salon de coiffure » (agenda, acompte, absences, rappels, réactivation des clientes), distincte de la page institut de beauté.
- **Surfer :** non connecté (réauthentification requise). Aucun éditeur créé, aucun crédit consommé.
- **Statut :** l'article publié reste inchangé jusqu'à un score Surfer vérifié entre 80 et 90.

## État au 17/11, 12:30 UTC : contenus P3 préparés

| Contenu | Fichier | État | Score Surfer | Vérification factuelle | Conditions restantes avant publication |
|---|---|---|---|---|---|
| Coach (3234), version B2B | `exec/html/workflow-ia-coach-musculation-maroc-2025-B2B-proposition.html` (1 539 mots) | **finalisé, en brouillon local**, URL conservée, distinct de 4505 | non mesuré (Surfer non connecté) | faite : aucun chiffre, client ni résultat inventé ; cas d'usage présentés comme scénarios types ; limites médicales et loi 09-08 ; seuls tarifs : ceux déjà publiés ; 6 liens internes en 200 | 1. score Surfer 80–90 ; 2. votre validation ; 3. lien vers 4505 seulement après vérification de sa publication (contrôle programmé le 18/11 à 09:30 UTC, `trig_015xsXZhSB843BUCoJtdogBW`) |
| Salon (3299), enrichissement | `exec/html/ia-salon-coiffure-automatisation.html` (environ 1 700 mots) | **relu, en brouillon local** ; article publié inchangé | non mesuré | faite (voir « Décisions P3 ») | 1. Surfer reconnecté et **éditeur existant** retrouvé ; aucun nouveau crédit sans accord ; 2. score 80–90 ; 3. votre validation |

**Cas d'usage ajoutés à la version coach :**
- **Coach indépendant :** créneaux selon les zones de déplacement, carnets de séances, bilan mensuel.
- **Coach en ligne :** retours vidéo, semaine type validée par le coach, relances sans automatisme répété.
- **Studio multi-coachs :** planning partagé, petits groupes avec liste d'attente, remplacement d'un coach, vue gérant.

**Demandes d'indexation manuelles prioritaires :**
1. `https://fluxintelligent.com/agence-ia-immobilier-maroc/`
2. `https://fluxintelligent.com/automatisation-ia-agence-transport/`

Aucune autre demande, pas de nouvelle soumission du sitemap.

**Contrôles programmés :**
- 18/11 : publication de 4505.
- 01/12 : statuts des 14 pages et dates d'exploration, comparés au relevé du 17/11.
- 22/12 : bilan approfondi.

### Relevé GSC du 17/11 au soir (audit 360°)

**Indexées : 2 sur 14**
- **`/agence-ia-immobilier-maroc/` (P1)** : Envoyée et indexée, exploration du 17/11 à 15:23 UTC, canonique Google = la page elle-même, données structurées PASS.
- **`/rapprochement-encaissements-cod/`** : Envoyée et indexée, exploration du 17/11 à 20:17 UTC.

**Non indexées : 12, sans changement**
- 8 détectées : dentaire, pharmacie, vétérinaire, institut de beauté, food cost, centre de formation, suivi-relance-devis, comparer-devis.
- 1 inconnue : confirmation COD.
- 3 explorées, non indexées : transport, coach, salon.

**Demande manuelle restante :** `/automatisation-ia-agence-transport/` (la P1 est déjà indexée).

Voir `AUDIT-GSC-360-2026-11-17.md`.

### 18/11, 09:30 UTC : vérification de l'article 4505 `/fidelisation-salle-de-sport/`

- **Publication vérifiée :**
  - HTTP 200 ;
  - canonique auto-référente ;
  - `follow, index` ;
  - présent dans `post-sitemap.xml`.
- **GSC :** « Google ne reconnaît pas cette URL » (publié depuis environ 1 h 30, attente normale).
- **Brouillon coach B2B :** lien vers 4505 ajouté (brouillon local uniquement, aucune publication).

### 18/11 : inspection API (mission SEO organique)

- **Indexées :** `/agence-ia-immobilier-maroc/` (P1) et `/rapprochement-encaissements-cod/`, explorées le 17/11.
- **Inchangées :** les 10 autres pages. Aucune anomalie technique.
- **Action :** sitemap renvoyé. Détail dans `SEO-ORGANIC-GROWTH-PLAN.md`, section 7.

### 01/12 : contrôle à 2 semaines (inspection API, J+14)

**Bilan : 4 pages sur 14 indexées** (contre 2 le 17/11).

| URL | 17/11 | 01/12 | Dernière exploration | Pages référentes vues par Google |
|---|---|---|---|---|
| `/agence-ia-immobilier-maroc/` (P1) | indexée | **Envoyée et indexée** | 17/11 | 1 |
| `/rapprochement-encaissements-cod/` | indexée | **Envoyée et indexée** | 17/11 | 1 |
| `/automatisation-ia-agence-transport/` | Explorée, non indexée | **Envoyée et indexée** ✅ | 23/11 | 2 |
| `/workflow-ia-coach-musculation-maroc-2025/` | Explorée, non indexée | **Envoyée et indexée** ✅ | 29/11 | 1 |
| `/agent-ia-clinique-veterinaire-maroc/` | Détectée | Détectée, non indexée | – | 0 |
| `/agent-ia-institut-beaute-maroc/` | Détectée | Détectée, non indexée | – | 0 |
| `/confirmation-commande-cod-whatsapp-maroc/` | Détectée | Détectée, non indexée | – | 0 |
| `/food-cost-restaurant-prix-achat/` | Inconnue | Détectée, non indexée (progression) | – | 0 |
| `/automatisation-centre-de-formation-maroc/` | Inconnue | Détectée, non indexée (progression) | – | 0 |
| `/comparer-devis-automatisation-ia-maroc/` | Détectée | Détectée, non indexée | – | 0 |
| `/agent-ia-cabinet-dentaire-maroc/` | Inconnue | Google ne reconnaît pas cette URL | – | 0 |
| `/agent-ia-pharmacie-maroc/` | Inconnue | Google ne reconnaît pas cette URL | – | 0 |
| `/suivi-relance-devis-sans-double-saisie/` | Détectée | Google ne reconnaît pas cette URL | – | 0 |
| `/ia-salon-coiffure-automatisation/` | Explorée, non indexée | inchangé | 16/06 | 1 |

**Lecture :**
- **Transport :** indexé sans réécriture, après une nouvelle exploration (contenu enrichi le 03/11).
- **Coach :** indexé **dans sa version actuelle**, qui reste en ligne inchangée. La proposition B2B locale (non publiée) n'est donc plus nécessaire pour l'indexation. Elle reste une option qualité, soumise à votre décision.
- **Les 8 pages non explorées** sont toutes dans le sitemap et reliées depuis des pages indexées (profondeur 2). Leur blocage est la **demande d'exploration de Google**, pas un défaut technique. Google n'a encore exploré aucune d'elles.
- **Statut qui varie entre deux relevés** (« Détectée » ↔ « Ne reconnaît pas ») sans exploration : c'est connu sur l'API d'inspection, et ce n'est pas un recul.

**Article 4505 `/fidelisation-salle-de-sport/` :**
- publication vérifiée : HTTP 200, `follow, index`, canonique auto-référente, présent dans `post-sitemap.xml` ;
- GSC : « Détectée, actuellement non indexée », pas encore explorée.

**Aucune action sur le site et aucune nouvelle soumission du sitemap**, conformément à la consigne. Prochain contrôle : 22/12.

### 22/12 : bilan à 5 semaines (inspection API, J+35)

**Bilan : 4 pages sur 14 indexées** (stable depuis le 01/12). L'article 4505 `/fidelisation-salle-de-sport/` est désormais **indexé** (exploré le 20/12).

| URL | 01/12 | 22/12 | Dernière exploration | Pages référentes vues par Google |
|---|---|---|---|---|
| `/agence-ia-immobilier-maroc/` | indexée | indexée | 12/12 | 1 |
| `/rapprochement-encaissements-cod/` | indexée | indexée | 17/12 | 1 (accueil) |
| `/automatisation-ia-agence-transport/` | indexée | indexée | 16/12 | 2 |
| `/workflow-ia-coach-musculation-maroc-2025/` | indexée | indexée | 18/12 | 1 |
| `/food-cost-restaurant-prix-achat/` | Détectée | Détectée, non indexée | – | 0 |
| `/ia-salon-coiffure-automatisation/` | Explorée, non indexée | Détectée, non indexée (lecture API variable) | – | 1 |
| dentaire, pharmacie, vétérinaire, institut de beauté, COD WhatsApp, centre de formation, relance devis, comparer devis (8) | Détectée ou inconnue | **Google ne reconnaît pas cette URL** | jamais | 0 |

- Ces 8 pages n'ont **jamais été explorées**, en 4 mois pour les pages métiers (publiées les 12–18/08, révisées le 28/10).
- Le passage de « Détectée » à « ne reconnaît pas » s'observe sans aucune exploration entre deux relevés. Il reflète une lecture variable de l'API d'inspection, **pas un recul**.
- `/qualification-scoring-leads-ia/` (301) est désormais « Page avec redirection » : réexplorée le 13/12, c'est réglé.

#### Analyse approfondie des 4 pages métiers non explorées

**1. Pages sources des liens : pertinentes et indexées.**
- Les 4 pages reçoivent 3 à 8 liens.
- Ils viennent de pages **toutes indexées** et thématiquement liées :
  - `/agents-ia/` (bloc « Par métier ») ;
  - `/chatbots-experience-client/prise-de-rendez-vous-ia/` ;
  - `/chatbots-experience-client/chatbot-whatsapp-maroc/` ;
  - `/ia/automatisation-ia-casablanca/` ;
  - `/technology-ai-structurer-une-demarche-fiable/` ;
  - les pages sœurs indexées kiné, opticien, garage et docteur.
- Les ancres sont descriptives (« agent IA pour cabinet dentaire au Maroc »…).
- **Ajouter des liens n'est pas le levier.** Aucun lien supplémentaire n'est recommandé.

**2. Pages référentes vues par Google : aucune.**
- Google ne relie encore aucune de ces 4 URL à une page référente, alors que les sources indexées ont été réexplorées en décembre (casablanca 13/12, chatbot WhatsApp 20/12, agents IA 20/12).
- Lecture : Google **connaît** ces liens mais **ne priorise pas** l'exploration de ces URL. C'est un signal de faible demande d'exploration pour ce groupe de pages, pas un problème d'accès.

**3. Différenciation éditoriale entre pages sœurs.** Mesure : similarité Jaccard sur les 5-grammes du contenu.

| Paire | Similarité | Lecture |
|---|---|---|
| dentaire × **kiné** (indexée) | **0,33** | même gabarit : mêmes intertitres, mêmes paragraphes génériques |
| dentaire × vétérinaire | **0,29** | idem |
| vétérinaire × **kiné** (indexée) | **0,22** | idem |
| pharmacie × autres | 0,03 à 0,05 | contenu propre |
| institut de beauté × autres | 0,03 à 0,05 | contenu propre |

- **Dentaire et vétérinaire** reprennent le gabarit de la page kiné, déjà indexée, à environ 30 % du texte en séquences identiques :
  - intertitres identiques : « Gestion traditionnelle ou automatisée : ce qui change concrètement », « Mettre en œuvre un agent IA dans son cabinet / sa clinique, étape par étape », « Points essentiels à retenir », « Définitions utiles » ;
  - paragraphes génériques communs.
  - C'est la **cause éditoriale la plus probable** : Google peut juger ces deux pages comme des variantes d'une page qu'il a déjà.
- **Pharmacie et institut de beauté** sont rédactionnellement distincts. Leur non-exploration relève surtout de la demande d'exploration du groupe : URL au même format `/agent-ia-<métier>-maroc/`, publiées en série la même semaine.
- **Données concrètes faibles** sur les 4 pages : 0 à 4 chiffres vérifiables chacune (durées, volumes, étapes chiffrées). Les pages qui se ressemblent par la structure ne se distinguent pas non plus par les faits.
- **Signal de confiance à corriger :**
  - la page dentaire affiche dans ses sources « Source primaire directe non retrouvée » (carte sanitaire 2020 relayée par la presse) ;
  - la page pharmacie attribue au « Conseil de la concurrence » un constat sur les heures d'accès aux médicaments, sans lien vers l'avis cité.
  - Ces deux références sont à **sourcer à la source primaire ou à retirer**.

#### Recommandations éditoriales (aucune appliquée : votre accord est nécessaire)

| Priorité | Page | Recommandation | Ampleur |
|---|---|---|---|
| 1 | Dentaire | Réécrire les sections communes au gabarit kiné avec des situations propres au cabinet dentaire : urgences et douleurs hors horaires, rappels de détartrage et de contrôle, devis de soins longs (prothèses, implants, orthodontie) à expliquer et relancer, annulations et créneaux libérés, prise en charge AMO ou mutuelle (orientation administrative uniquement, aucune information médicale). Remplacer la référence « source primaire non retrouvée ». | réécriture partielle (~40 % du texte) |
| 2 | Vétérinaire | Même démarche : rappels de vaccins et de vermifuges liés au carnet de l'animal, urgences de nuit et orientation vers une garde, suivi post-opératoire, services annexes (pension, toilettage), fiches par animal plutôt que par client. | réécriture partielle (~40 %) |
| 3 | Pharmacie | Sourcer ou retirer le constat attribué au Conseil de la concurrence. Ajouter un scénario chiffré présenté comme scénario type : volumes de messages, étapes, temps de réponse cible. Aucun chiffre ni client inventé. | ajout ciblé |
| 4 | Institut de beauté | Contenu distinct. Ajouter 2 ou 3 éléments concrets (exemple de déroulé de réservation, gestion des forfaits et séances, politique d'acompte et d'absence) pour renforcer l'utilité. | ajout ciblé |
| 5 | Les 4 | Après les modifications : « Demander une indexation » dans l'interface Search Console, URL par URL. C'est à faire par vous : l'API ne le permet pas. Pas de nouvelle soumission du sitemap. | action manuelle |
| – | Gabarit | Pour les prochaines pages métiers : pas plus d'une page par semaine. Partir d'une trame d'intertitres propre à chaque métier, pas d'un gabarit commun. | méthode |

**Non recommandé :**
- ajouter des liens internes supplémentaires : les sources actuelles sont déjà pertinentes et indexées ;
- fusionner ces pages : chaque métier correspond à une intention de recherche distincte ;
- passer ces pages en noindex.

**Aucune modification du site.** Surfer n'est pas connecté : pas de score mesuré.
