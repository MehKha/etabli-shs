# etabli-shs

# Établi

**Des skills pour la recherche en sciences humaines et sociales**

Établi réunit un ensemble de *skills*, c'est-à-dire des instructions et de courts programmes qu'un agent d'intelligence artificielle (Claude Code, OpenCode, pi, Mistral Vibe…) mobilise pour mener à bien une tâche de recherche. Ils ne dépendent d'aucun éditeur ni d'aucune application particulière : un simple terminal suffit à les employer.

Les skills ont été conçus pour fonctionner aussi avec des modèles de langage locaux, exécutés sur l'ordinateur du chercheur (par exemple au moyen d'Ollama) : l'essentiel du travail est confié aux programmes plutôt qu'au modèle, et la taille des réponses est limitée afin de ne pas excéder les capacités de modèles plus modestes.

Le chercheur conserve la maîtrise de son travail : les skills recherchent, rassemblent et formulent des propositions, sans jamais se substituer à son jugement.

## Les étapes de la recherche

Le projet épouse le déroulement d'une recherche en sciences sociales, depuis la question initiale jusqu'à la discussion des résultats.

| Étape | Objet | État |
|---|---|---|
| **0. Construction de l'objet** | Un dialogue avec un agent conduit de l'intérêt initial à un objet de recherche construit : interrogation des termes du sujet, mise à distance des questions préconstruites, passage de la substance aux relations, comparaison, formulation de la question et des hypothèses. La démarche s'inspire de Bourdieu, Chamboredon et Passeron (*Le métier de sociologue*), de Pinto et de Lenoir. Elle débouche sur une fiche de l'objet, sur la délimitation du sujet et sur les mots-clés de la recherche documentaire. | en préparation |
| **1. Recherche documentaire** | Élaboration de la requête, interrogation des bases francophones et internationales, consultation de la bibliothèque Zotero, tri des références, puis enregistrement dans Zotero. | **recherche disponible** |
| **2. Cadre conceptuel et revue de la littérature** | Sélection de documents dans la bibliothèque Zotero, proposition d'un classement, puis aide à la rédaction. L'étape est conduite deux fois : pour le cadre conceptuel, puis pour la revue de la littérature. | à venir |
| **3. Analyse qualitative des entretiens** | Découpage des entretiens (par question, puis par thème), puis analyse au moyen d'un RAG : repérage des thèmes récurrents, extraction des fragments, classement. Analyse thématique, théorie ancrée (Glaser et Strauss) et autres cadres théoriques. Visée : dégager les principes qui fondent les décisions et les conduites des enquêtés. | à venir |
| **4. Analyse quantitative** | Traitement statistique avec R. | ultérieurement |
| **5. Confrontation des résultats et de la littérature** | Mise en évidence des convergences et des divergences entre les résultats de l'enquête et les travaux existants. | à venir |

**Seule la recherche documentaire est actuellement accessible**, au moyen des trois skills présentés ci-dessous. Le tri des références et leur enregistrement dans Zotero ne sont pas encore publiés.

## Les skills disponibles

| Skill | Fonction |
|---|---|
| `recherche-cairn-persee` | Interroge les bases francophones : Cairn.info, Persée, OpenEdition et HAL. Indique également le dernier numéro paru d'une revue. |
| `recherche-academique` | Interroge les bases internationales : Crossref, OpenAlex, Springer Nature, Semantic Scholar, ERIC, DOAJ, CORE, Web of Science et Scopus (EBSCO et Google Scholar sont prévus, mais n'ont pas encore été éprouvés). |
| `zotero-library` | Consulte en lecture seule la bibliothèque Zotero de l'utilisateur (références, collections, notes, annotations) et vérifie si des DOI y figurent déjà. |

Les deux skills de recherche restituent les références selon les normes APA, accompagnées d'un lien cliquable et, sur demande, du résumé ; ils peuvent en outre produire un fichier BibTeX (`.bib`).

## Installation

Les skills se trouvent dans le dossier `skills/` du dépôt ; chacun est accompagné d'une notice (`README.md`) qui en détaille les options, les réglages et les clés.

Les skills fonctionnent dans tout environnement capable de lancer un agent. Node.js 18 ou plus récent est requis (22.21 ou plus récent dans un bac à sable réseau, comme celui de Claude Code) ; aucun paquet n'est à installer. Dans chaque cas, une copie de `skills/cles-modele.txt`, renommée `cles.txt` et complétée par les clés d'accès de l'utilisateur, doit être placée dans le même dossier que les skills. Ce fichier ne doit jamais être partagé.

### Dans un terminal

Copier les dossiers des skills dans le répertoire de skills de l'agent : par exemple `.claude/skills/` à la racine du projet pour Claude Code.

### Dans Obsidian

Le module [Claude Sidebar](https://github.com/derek-larson14/obsidian-claude-sidebar), disponible parmi les modules communautaires d'Obsidian, ouvre dans une barre latérale un terminal où s'exécute un agent (Claude Code, OpenCode, pi…). Les skills sont alors ceux de cet agent. Pour Claude Code, il suffit de les copier dans le dossier `.claude/skills/` du coffre et de lancer l'agent depuis la racine du coffre (clic droit sur le dossier, puis « Open here »).

## État d'avancement

Le projet est en cours d'élaboration. Les skills ont été éprouvés avec Claude Code, dans un terminal et dans Obsidian au moyen du module Claude Sidebar ; leur emploi avec Opencode et Deepssek a été testé et concluant ainsi qu'avec Qwen3.5 9b et Pi.
