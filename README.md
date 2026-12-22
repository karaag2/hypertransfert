# Hypertransfert

Envoyer un fichier d'un ordinateur vers un téléphone en scannant un QR code, sur le même réseau Wi-Fi. Pas de compte, pas d'application à installer sur le téléphone, pas de cloud.

## Utilisation

1. Déposer un fichier dans la page ouverte sur l'ordinateur.
2. Scanner le QR code affiché avec le téléphone.
3. Télécharger le fichier depuis la page qui s'ouvre.

## Stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Framer Motion, busboy, qrcode.react, et un serveur HTTP Node.js écrit à la main.

## Architecture

```text
server.js                     serveur Node : envoi et téléchargement, puis Next.js pour le reste
app/page.tsx                  dépôt du fichier et affichage du QR code
app/d/[id]/page.tsx           page de téléchargement ouverte par le téléphone
components/                   zone de dépôt et QR code
lib/                          adresse IP locale et stockage
.data/                        fichiers reçus et leurs métadonnées (créé au démarrage)
```

Les deux routes de transfert sont traitées par `server.js` avant Next.js :

- `POST /api/raw/upload` écrit le fichier sur le disque au fil de l'eau avec busboy, sans le charger en mémoire ;
- `GET /api/raw/download/:id` le renvoie en flux, avec son nom et son type d'origine.

Un gros fichier ne dépend donc pas de la mémoire disponible. Le lien du QR code utilise la première adresse IPv4 locale de la machine.

## Lancer

Prérequis : Node.js 20.9 ou plus récent, et deux appareils sur le même réseau.

```bash
git clone https://github.com/karaag2/hypertransfert.git
cd hypertransfert
npm install
npm run dev
```

La page répond sur http://localhost:3000. La variable `PORT` permet de changer de port. En production : `npm run build` puis `npm run start`.

## Limites et sécurité

- L'outil est prévu pour un réseau de confiance : il n'y a ni authentification ni chiffrement. Il ne faut pas l'exposer sur Internet.
- Les fichiers restent dans `.data/` jusqu'à ce qu'on les supprime.
- Sur une machine avec plusieurs interfaces réseau, l'adresse choisie peut ne pas être celle du Wi-Fi.

## Statut

Outil personnel fonctionnel, sans démo en ligne puisqu'il sert sur un réseau local.
