Excellent choix, Noura 👩🏻‍💻 ! Travailler dans **CMD (Invite de commandes)** est parfait pour apprendre les bases de Docker sans interface graphique.
Voici **exactement** ce que tu dois faire, étape par étape, dans ton **terminal Windows (cmd)**, avec des explications pour chaque commande afin que tu puisses **faire les captures d’écran et les commenter** dans ton fichier `.tex`.

---

## 🧩 **Exercice 1 — Découverte de Docker (dans CMD)**

---

### 🔹 **1. Vérifier que Docker est installé et lancé**

👉 Ouvre **CMD** et tape :

```bash
docker --version
```

ou :

```bash
docker info
```

🗒️ **Commentaire :**

> Ces commandes permettent de vérifier que Docker est bien installé et que le démon Docker fonctionne.
> Si tu vois des informations sur la version ou la configuration de Docker, c’est bon signe ✅.
> Si tu obtiens une erreur, assure-toi que **Docker Desktop** est bien ouvert dans ta barre des tâches.

📸 **Capture d’écran :** la sortie de la commande `docker --version`.

---

### 🔹 **2. Exécuter ton premier conteneur**

```bash
docker run hello-world
```

🗒️ **Commentaire :**

> Docker télécharge l’image *hello-world* (si elle n’existe pas encore) puis la lance.
> Tu verras un message “Hello from Docker!” confirmant que ton installation fonctionne correctement.

📸 **Capture :** le message “Hello from Docker!”.

---

### 🔹 **3. Télécharger l’image Nginx sans l’exécuter**

```bash
docker pull nginx:alpine
```

🗒️ **Commentaire :**

> Télécharge l’image *nginx:alpine* depuis Docker Hub sans lancer de conteneur.
> *Alpine* est une version très légère de Linux, idéale pour les tests.

📸 **Capture :** progression du téléchargement dans le terminal.

---

### 🔹 **4. Lister les images présentes**

```bash
docker images
```

🗒️ **Commentaire :**

> Affiche toutes les images disponibles localement.
> Tu devrais voir `hello-world` et `nginx` dans la liste.

📸 **Capture :** tableau affichant les images.

---

### 🔹 **5. Lancer un conteneur Nginx en arrière-plan (port 8080)**

```bash
docker run -d -p 8080:80 --name mon-nginx nginx:alpine
```

🗒️ **Commentaire :**

> `-d` → exécution en **mode détaché** (arrière-plan).
> `-p 8080:80` → le port 8080 de ta machine redirige vers le port 80 du conteneur.
> `--name mon-nginx` → nomme ton conteneur pour le retrouver facilement.

📸 **Capture :** l’ID du conteneur affiché après exécution.

---

### 🔹 **6. Vérifier le serveur dans ton navigateur**

👉 Ouvre ton navigateur et va sur :
[http://localhost:8080](http://localhost:8080)

🗒️ **Commentaire :**

> Si tout fonctionne, tu verras la page “Welcome to nginx!”.
> Cela prouve que le serveur tourne bien dans ton conteneur.

📸 **Capture :** la page Nginx dans ton navigateur.

---

### 🔹 **7. Voir les logs du conteneur**

```bash
docker logs mon-nginx
```

🗒️ **Commentaire :**

> Affiche les journaux d’activité du conteneur : démarrage du serveur, requêtes, etc.

📸 **Capture :** les logs affichés dans le terminal.

---

### 🔹 **8. Lister tous les conteneurs (actifs + arrêtés)**

```bash
docker ps -a
```

🗒️ **Commentaire :**

> `docker ps` → affiche les conteneurs actifs.
> `-a` → inclut aussi les conteneurs déjà arrêtés.

📸 **Capture :** liste complète avec le statut de chaque conteneur.

---

### 🔹 **9. Arrêter et supprimer le conteneur**

```bash
docker stop mon-nginx
docker rm mon-nginx
```

🗒️ **Commentaire :**

> `stop` arrête le conteneur,
> `rm` le supprime définitivement de ton système.

📸 **Capture :** terminal après suppression.

---

### 🔹 **10. Nettoyer les images inutilisées**

```bash
docker image prune -a
```

🗒️ **Commentaire :**

> Supprime toutes les images non utilisées par des conteneurs pour libérer de l’espace.
> Tape `y` pour confirmer.

📸 **Capture :** nettoyage réussi.

---


## 💭 **Questions de réflexion**

### 🔸 Quelle est la différence entre une image et un conteneur ?

> Une **image** est un modèle immuable (comme un plan).
> Un **conteneur** est une instance vivante créée à partir de cette image.
> Exemple : l’image `nginx` → le conteneur `mon-nginx`.

---

### 🔸 Pourquoi utiliser `-d` ?

> L’option `-d` exécute le conteneur en **arrière-plan**, sans bloquer le terminal.
> Cela permet de continuer à taper d’autres commandes pendant que le conteneur fonctionne.

---

Souhaites-tu que je te crée le **fichier `.tex`** prêt à compléter avec ces commandes, commentaires et emplacements pour tes **captures d’écran** (une structure propre et claire pour ton rapport) ?
Je peux te le générer maintenant.
