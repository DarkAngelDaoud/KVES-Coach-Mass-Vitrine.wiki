# Statistiques de visites

## Principe
Le compteur **GoatCounter** (sans cookie, sans IP stockée en clair) compte les visites. Deux fois par heure (et à chaque modification de la vitrine), un workflow GitHub récupère, un workflow GitHub récupère les chiffres, les **chiffre** (PBKDF2-SHA256 600 000 itérations, AES-256-GCM) et enregistre `data.json`. Sans la phrase secrète, personne ne peut les lire, même si le dépôt est public.

## Lire les chiffres
Ouvre le tableau de bord, tape ta phrase secrète, et coche « Se souvenir sur cet appareil » seulement sur ton propre appareil.

## Un lien par canal
Ajoute `?ref=NOM` à l'adresse de la vitrine :

| Canal | Paramètre |
|---|---|
| Bio TikTok | `?ref=tiktok-bio` |
| Instagram | `?ref=instagram-bio` |
| Snapchat | `?ref=snapchat` |
| Facebook | `?ref=facebook` |
| WhatsApp | `?ref=whatsapp` |
| Vidéo français / darija / arabe | `?ref=video-fr` · `?ref=video-darija` · `?ref=video-arabe` |
| QR codes | `?ref=qr` · `?ref=qr-affiche` · `?ref=qr-carte` · `?ref=qr-flyer` · `?ref=qr-video` |
| Depuis l'application | `?ref=app` |

## Secrets (Settings > Secrets and variables > Actions)
- `GOATCOUNTER_TOKEN` : clé d'API GoatCounter.
- `STATS_PASSPHRASE` : phrase secrète (12 caractères minimum), identique dans les deux vitrines.

Forcer une mise à jour : **Actions** > « Mise à jour des statistiques GoatCounter » > **Run workflow**.
