## **Exercice 1 — Découverte de Docker (dans CMD)**

---

### 🔹 **1. Vérifier que Docker est installé et lancé**


```bash
docker --version
```

ou :

```bash
docker info
```

 **Commentaire :**

> Ces commandes permettent de vérifier que Docker est bien installé et que le démon Docker fonctionne.
> Si tu vois des informations sur la version ou la configuration de Docker, c’est bon signe .
> Si tu obtiens une erreur, assure-toi que **Docker Desktop** est bien ouvert dans ta barre des tâches.

 **Capture d’écran :** la sortie de la commande `docker --version`.

<img width="1017" height="331" alt="image" src="https://github.com/user-attachments/assets/3dee0e5a-b710-4ec7-ad1b-ad2dc88eb06b" />

### 🔹 **2. Exécuter ton premier conteneur**

```bash
docker run hello-world
```

 **Commentaire :**

> Docker télécharge l’image *hello-world* (si elle n’existe pas encore) puis la lance.
> Tu verras un message “Hello from Docker!” confirmant que ton installation fonctionne correctement.

 **Capture :** le message “Hello from Docker!”.

<img width="1172" height="336" alt="image" src="https://github.com/user-attachments/assets/620a4b11-4d08-46a0-87e2-c3fce3ff9495" />

### 🔹 **3. Télécharger l’image Nginx sans l’exécuter**

```bash
docker pull nginx:alpine
```

 **Commentaire :**

> Télécharge l’image *nginx:alpine* depuis Docker Hub sans lancer de conteneur.
> *Alpine* est une version très légère de Linux, idéale pour les tests.

 **Capture :** progression du téléchargement dans le terminal.

<img width="1335" height="353" alt="image" src="https://github.com/user-attachments/assets/562d5af0-0cf0-45f4-8a9d-7e67f707d898" />

### 🔹 **4. Lister les images présentes**

```bash
docker images
```

 **Commentaire :**

> Affiche toutes les images disponibles localement.
> Tu devrais voir `hello-world` et `nginx` dans la liste.

 **Capture :** tableau affichant les images.

<img width="1178" height="403" alt="image" src="https://github.com/user-attachments/assets/34269398-4588-4d78-bf8b-5cbcffbdda90" />

### 🔹 **5. Lancer un conteneur Nginx en arrière-plan (port 8080)**

```bash
docker run -d -p 8080:80 --name mon-nginx nginx:alpine
```

**Commentaire :**

> `-d` → exécution en **mode détaché** (arrière-plan).
> `-p 8080:80` → le port 8080 de ta machine redirige vers le port 80 du conteneur.
> `--name mon-nginx` → nomme ton conteneur pour le retrouver facilement.

 **Capture :** l’ID du conteneur affiché après exécution.

<img width="975" height="92" alt="image" src="https://github.com/user-attachments/assets/a2a3eb48-1f9c-45d2-b8f8-31409303df8c" />

### 🔹 **6. Vérifier le serveur dans ton navigateur**

 Ouvre ton navigateur et va sur :
[http://localhost:8080](http://localhost:8080)

 **Commentaire :**

> Si tout fonctionne, tu verras la page “Welcome to nginx!”.
> Cela prouve que le serveur tourne bien dans ton conteneur.

 **Capture :** la page Nginx dans ton navigateur.

<img width="1911" height="386" alt="image" src="https://github.com/user-attachments/assets/e0e6c1a7-85c9-4c3c-bae1-d2c06c6e02d3" />

### 🔹 **7. Voir les logs du conteneur**

```bash
docker logs mon-nginx
```

 **Commentaire :**

> Affiche les journaux d’activité du conteneur : démarrage du serveur, requêtes, etc.

 **Capture :** les logs affichés dans le terminal.

<img width="930" height="395" alt="image" src="https://github.com/user-attachments/assets/eca19d2d-e208-40b8-9fb3-371eec633fc5" />

### 🔹 **8. Lister tous les conteneurs (actifs + arrêtés)**

```bash
docker ps -a
```

 **Commentaire :**

> `docker ps` → affiche les conteneurs actifs.
> `-a` → inclut aussi les conteneurs déjà arrêtés.

 **Capture :** liste complète avec le statut de chaque conteneur.

<img width="1476" height="508" alt="image" src="https://github.com/user-attachments/assets/f4af0a25-2fce-479c-a55b-531e76e78520" />

### 🔹 **9. Arrêter et supprimer le conteneur**

```bash
docker stop mon-nginx
docker rm mon-nginx
```

 **Commentaire :**

> `stop` arrête le conteneur,
> `rm` le supprime définitivement de ton système.

📸 **Capture :** terminal après suppression.

<img width="621" height="197" alt="image" src="https://github.com/user-attachments/assets/1c4af8e2-9afb-41f2-982d-5a67458b7cdf" />

### 🔹 **10. Nettoyer les images inutilisées**

```bash
docker image prune -a
```

 **Commentaire :**

> Supprime toutes les images non utilisées par des conteneurs pour libérer de l’espace.
> Tape `y` pour confirmer.

 **Capture :** nettoyage réussi.

<img width="1303" height="265" alt="image" src="https://github.com/user-attachments/assets/e2204f53-3179-49b5-9dcb-5a0ddec3bb71" />


##  **Questions de réflexion**

### 🔸 Quelle est la différence entre une image et un conteneur ?

> Une **image** est un modèle immuable (comme un plan).
> Un **conteneur** est une instance vivante créée à partir de cette image.
> Exemple : l’image `nginx` → le conteneur `mon-nginx`.

---

### 🔸 Pourquoi utiliser `-d` ?

> L’option `-d` exécute le conteneur en **arrière-plan**, sans bloquer le terminal.
> Cela permet de continuer à taper d’autres commandes pendant que le conteneur fonctionne.


