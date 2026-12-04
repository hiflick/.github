<div align="center">
  <img src="../assets/hiflick.svg" alt="Flick, le replay pour Windows" width="100%">
</div>

## Le replay pour Windows

Flick garde en mémoire les 30 dernières secondes de ton écran. Il se passe quelque chose en jeu : <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>X</kbd> en fait un clip. Un clic l'envoie sur goflick.lol et copie le lien de sa page, qui se lit directement dans Discord.

| | |
|---|---|
| Site | [goflick.lol](https://goflick.lol) |
| Plateforme | Windows 10 et 11 |
| Clé API | `/my` sur le Discord |
| Limites d'envoi | images de 8 Mo, clips de 2 minutes et 95 Mo |

On a construit Flick.

---|---|
| Site | [goflick.lol](https://goflick.lol) |
| Plateforme | Windows 10 et 11 |
| Clé API | `/my` sur le Discord |
| Limites d'envoi | images de 8 Mo, clips de 2 minutes et 95 Mo |

### Ce qu'on construit

**Flick.** L'app Windows, en Rust avec GPUI. Replay instantané encodé par la carte graphique (NVENC, AMF ou Quick Sync), captures de zone ou d'écran, bibliothèque de clips à renommer, partager ou supprimer.

**goflick.lol.** Une page par clip ou capture, avec lecteur vidéo, lien à un instant précis et aperçu Discord. Les pages ne sont pas indexées par les moteurs de recherche.

**L'API et le bot.** L'hébergeur des images et des clips, et le bot Discord qui délivre les clés API. Seule la clé qui a envoyé un fichier peut le supprimer.

---

<sub>hiflick · le code et l'infrastructure sont privés</sub>
