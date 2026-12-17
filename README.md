
# TP10 — Ansible : inventaire, playbook et idempotence

Automatiser la configuration de trois serveurs (deux web, une base de données) avec Ansible, sans se connecter à chaque machine à la main.

---

## 🗂️ Structure du projet

- **`ansible.cfg`** : configuration d'Ansible (inventaire et clé SSH à utiliser)
- **`inventaire.ini`** : la liste des machines, rangées en groupes
- **`group_vars/web.yml`** et **`group_vars/db.yml`** : les variables de chaque groupe
- **`templates/index.html.j2`** : la page d'accueil, une par serveur web
- **`templates/app.conf.j2`** : le fichier de configuration de l'application
- **`site.yml`** : le playbook principal
- **`motd.yml`** : le playbook du message d'accueil (exercice d'idempotence)

---

## 🖥️ L'inventaire

Trois machines sur la même adresse, chacune sur son propre port SSH :

```
[web]
web1 ansible_host=127.0.0.1 ansible_port=2201
web2 ansible_host=127.0.0.1 ansible_port=2202

[db]
db1 ansible_host=127.0.0.1 ansible_port=2203

[all:vars]
ansible_user=deploy
```

- **`[web]` et `[db]`** : les groupes
- **`ansible_host` / `ansible_port`** : comment joindre chaque machine
- **`[all:vars]`** : une variable donnée à toutes les machines d'un coup

Vérifier l'inventaire et la connexion :

```
ansible-inventory --graph
ansible all -m ping
```

`ping` répond `pong` si la connexion SSH marche et que Python est présent sur la machine.

---

## 📄 Une page par serveur web (template)

`templates/index.html.j2` contient la variable magique `{{ inventory_hostname }}`. Ansible la remplace par l'alias de la machine : web1 reçoit une page avec « web1 », web2 une page avec « web2 ».

```yaml
- name: Envoyer la page d'accueil
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/mboa/index.html
```

- **`src`** : le fichier sur le control node (`.j2`)
- **`dest`** : le fichier final sur le serveur (`.html`, sans `.j2`)

Un template évite la duplication : une seule source, des fichiers adaptés à chaque serveur grâce aux variables.

---

## ⚙️ Variables de groupe

Le même fichier `/etc/mboa/app.conf`, mais un port différent selon le groupe :

- `group_vars/web.yml` → `app_port: 8080`
- `group_vars/db.yml` → `app_port: 5432`

Ansible lit `group_vars` tout seul, sans rien écrire dans le playbook.

Deux façons d'écrire le fichier :

**Avec `copy` et `content`** (le texte est dans la tâche) :

```yaml
- name: Créer le fichier de configuration
  ansible.builtin.copy:
    dest: /etc/mboa/app.conf
    content: "port={{ app_port }}\n"
```

**Avec `template`** (le texte est dans `templates/app.conf.j2`) :

```yaml
- name: Créer le fichier de configuration
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/mboa/app.conf
```

---

## 🔁 L'idempotence

Lancer un playbook une fois ou dix fois donne **le même résultat**.

**Le problème** (`motd.yml`, première version) : `shell` avec `echo ... >> /etc/motd` ajoute une ligne à chaque lancement. Le module exécute la commande **sans regarder l'état** : il n'est pas idempotent.

**La correction** : remplacer `shell` par `copy`, qui décrit **l'état voulu** du fichier entier :

```yaml
- name: Message de bienvenue
  ansible.builtin.copy:
    dest: /etc/motd
    content: "Bienvenue sur {{ inventory_hostname }}, une machine de Mboa Market\n"
```

**La preuve** : au deuxième lancement, le récap affiche `changed=0` sur toutes les machines.

> `shell` et `command` exécutent toujours ; les modules comme `copy`, `file`, `template` ou `apt` vérifient l'état avant d'agir. On garde `shell` seulement quand aucun module n'existe.

---

## ▶️ Lancer

```
ansible-playbook site.yml
ansible-playbook motd.yml
```

Tester sans rien modifier :

```
ansible-playbook site.yml --check --diff
```

Vérifier le résultat sur les serveurs :

```
ansible web -m command -a "cat /var/www/mboa/index.html"
ansible all -m command -a "cat /etc/mboa/app.conf"
```

---

## Ce que j'ai appris

- `path` (module `file`) ≠ `src` / `dest` (modules `copy` et `template`)
- Chaque module a ses propres paramètres : `name` veut dire « paquet » pour `apt`, mais « chemin » pour `file`
- `copy` envoie un fichier tel quel ; `template` remplace d'abord les variables Jinja2
- Ansible ne supprime jamais seul un ancien fichier : il faut une tâche avec `state: absent`
