# hiflick

On fait **Flick**, une petite app Windows pour garder les moments de jeu et les partager en un lien.

Flick garde en mémoire les 30 dernières secondes de ton écran. Il se passe quelque chose : <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>X</kbd> en fait un clip. Un clic sur « Partager » l'envoie sur [goflick.lol](https://goflick.lol) et copie le lien de sa page, lisible directement dans Discord.

## Ce que fait Flick

| | |
|---|---|
| Replay instantané | 15 s à 2 min gardées en continu, encodées par la carte graphique (NVENC, AMF ou Quick Sync) |
| Captures | une zone ou tout l'écran, lien copié dès l'envoi |
| Pages de partage | une page par clip ou capture sur goflick.lol, avec aperçu Discord, absente des moteurs de recherche |
| Bibliothèque | renommer, lire, partager ou supprimer un clip (en ligne, sur le PC, ou les deux) |

Limites d'envoi : images de 8 Mo, clips de 2 minutes et 95 Mo. Au-delà, le fichier reste sur ton PC.

## Les dépôts

| Dépôt | Rôle |
|---|---|
| `flick` | L'app Windows, en Rust avec GPUI |
| `sexcaller-api` | L'API d'envoi et l'hébergeur : images, clips, pages goflick.lol |
| `sexcaller-bot` | Le bot Discord : clés API, envois, statistiques |

Une clé API se crée avec `/my` sur le Discord. Flick l'utilise pour envoyer ; seul son propriétaire peut supprimer ce qu'il a envoyé.

Les dépôts sont privés pour l'instant.
