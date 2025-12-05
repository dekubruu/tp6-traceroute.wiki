## Analyse du projet

### Stack & architecture générale

**Backend**

* **Node.js + Express**
* **MongoDB + Mongoose** (`src/config/db.js`)
* Architecture claire :

  * `src/models` : `Event`, `Notification`, `DisplayConfig`, `User`
  * `src/controllers` : `eventController`, `notificationController`, `displayController`, `userController`, `heartbeatController`
  * `src/routes` : `eventRoutes`, `notificationRoutes`, `displayRoutes`, `userRoutes`, `heartbeatRoutes`
  * `src/services/mailer.js` : envoi d’emails avec **nodemailer** (Gmail)

**Frontend**

* **React + Vite**
* UI moderne (Tailwind / classes utilitaires + icônes `lucide-react` + `framer-motion` + `recharts`)
* Organisation :

  * `src/pages` : `Dashboard`, `Events`, `History`, `Notifications`, `MessageSetup`, `Login`
  * `src/components` : `DeviceStatus`, `SideNavigation`, `BottomNavigation`, composants UI (`card`, `badge`, etc.)
  * `src/services` : `events.js`, `display.api.js`, `notifications.api.js`, `users.api.js`
  * `src/hooks/useDashboardData.js` pour charger les données du dashboard

### Modèle métier (DOMAINE Boîte-Alerte)

* **Event** (`Event.js`)

  * Représente un événement venant de l’ESP32 (courrier, colis, alerte…)
  * Champs enrichis : `weight_g`, `rssi`, `beam_state`, `uptime_s`, `event_count`, `battery_percent`
  * Utilisé pour l’historique et les statistiques (Dashboard + History/Events)

* **Notification** (`Notification.js`)

  * `type` ∈ {`mail`, `package`, `alert`}
  * `title`, `description`, `deviceID`, `isNew`, `timestamp`
  * Sert à formater les notifications pour le frontend et les emails

* **DisplayConfig** (`DisplayConfig.js`)

  * `deviceID`, `houseNumber`, `message`
  * Config pour l’afficheur OLED de la boîte (géré par la page **MessageSetup**)

* **User** (`User.js`)

  * `email`, `active`, `deviceID`
  * Représente les utilisateurs abonnés aux notifications email

* **Heartbeat** (en mémoire dans `heartbeatController.js`)

  * L’ESP32 envoie périodiquement un **heartbeat** avec :

    * `deviceID`, `timestamp`, `uptime_s`, `event_count`, `battery_percent`, `rssi`, `weight_g`, `beam_state`, version firmware, etc.
  * Actuellement stocké dans un **tableau en mémoire** (pas en base)
  * Utilisé par le composant **DeviceStatus** côté frontend

### Fonctionnalités déjà en place

* **Dashboard / Analytics**

  * Affiche l’état du device, quelques graphes basés sur les events (via `useDashboardData`)

* **Historique des événements**

  * Pages `Events` / `History.jsx` : liste, filtres, pagination, suppression d’événements

* **Notifications**

  * `notificationController` :

    * Transforme des `Event` en format “notification” pour le frontend
    * Envoie des emails via `sendNotificationEmail`
  * `Notifications.jsx` : affichage des notifications (timeline, badges, etc.)

* **Gestion de l’afficheur**

  * `MessageSetup.jsx` + `displayController` :

    * Lire / modifier `houseNumber` + `message` pour un `deviceID`

* **Abonnement email**

  * `userController.js` :

    * `POST /api/users/subscribe` : inscrire un email
    * `POST /api/users/unsubscribe` : désinscrire
    * `GET /api/users` : liste des utilisateurs actifs (endpoint “admin”)
  * Pas encore d’UI complète d’administration pour ces users

* **Monitoring ESP32 (live)**

  * `heartbeatController.js` : reçoit les heartbeats, stocke en mémoire, renvoie un statut
  * `DeviceStatus.jsx` : appelle `/api/heartbeat/status` (ou équivalent) pour afficher :

    * connecté / pas connecté
    * batterie, RSSI, poids, etc.

## Idées de fonctionnalités pour ton US perso

### Idée 1 – Centre de **préférences de notification** (email)

**Titre** : Centre de préférences d’alertes email

**US perso**

> *En tant qu’utilisateur abonné aux alertes de ma boîte, je veux pouvoir choisir quels types de notifications je reçois et à quels horaires, afin d’éviter d’être dérangé inutilement (par exemple la nuit).*

**Critères d’acceptation (exemples)**

* CA1 : Étant donné que je suis abonné avec mon email, lorsque j’ouvre la page “Préférences”, je vois mes préférences actuelles (types de notifications + plage d’horaires silencieux).
* CA2 : Lorsque je décoche “colis” et que ma boîte détecte un colis, je ne reçois plus d’email pour ce type d’événement.
* CA3 : Lorsque j’active un créneau “ne pas déranger” (par ex. 22h–7h), aucune notification email n’est envoyée pendant ce créneau.
* CA4 : Lorsque je modifie mes préférences et clique sur “Enregistrer”, un message de confirmation s’affiche et mes préférences sont persistées en base.

**Frontend**

* Nouvelle page : `/preferences` (ou `/notification-preferences`)
* Composants :

  * `NotificationPreferences.jsx` (page principale) :

    * Formulaire avec :

      * Cases à cocher : “Courrier”, “Colis”, “Alertes techniques”
      * Temps “De” / “À” pour la plage silencieuse (sélecteurs d’heure)
      * Toggle “Résumé quotidien plutôt que temps réel” (optionnel)
    * Boutons “Enregistrer” / “Réinitialiser”
  * Intégration dans la navigation :

    * Lien dans `SideNavigation` + `BottomNavigation` (“Préférences”)
* Service frontend :

  * Nouveau fichier `src/services/preferences.api.js` ou extension de `users.api.js` :

    * `getPreferences(email)` ou `getPreferences()` si email stocké côté client
    * `updatePreferences(payload)`

**Backend**

* Modifications **User model** (`User.js`) :

  * Ajout de champs :

    ```js
    preferences: {
      types: {
        mail: { type: Boolean, default: true },
        package: { type: Boolean, default: true },
        alert: { type: Boolean, default: true },
      },
      quietHours: {
        enabled: { type: Boolean, default: false },
        from: { type: String, default: "22:00" }, // HH:mm
        to: { type: String, default: "07:00" },
      },
      dailySummary: { type: Boolean, default: false },
    }
    ```

* Nouvelles routes (par ex. dans `userRoutes.js`) :

  ```js
  // GET /api/users/:email/preferences
  router.get("/:email/preferences", getPreferences);

  // PUT /api/users/:email/preferences
  router.put("/:email/preferences", updatePreferences);
  ```

* Nouveau contrôleur ou méthodes dans `userController.js` :

  * `getPreferences(req, res)` :

    * Vérifie que l’email est valide, récupère le `User` et renvoie `user.preferences` (avec valeurs par défaut si undefined).
  * `updatePreferences(req, res)` :

    * Valide le body (types booléens, format d’horaires HH:mm)
    * Met à jour `user.preferences` en base.

* Intégration dans la logique d’envoi d’emails (`notificationController` + `mailer.js`) :

  * Avant d’appeler `sendNotificationEmail` :

    * Récupérer les `User` actifs **et** filtrer selon :

      * `user.preferences.types[type] === true`
      * Si `preferences.quietHours.enabled`, vérifier si l’heure actuelle ∉ plage silencieuse.
  * Optionnel : si plage silencieuse active, stocker l’événement pour un envoi de résumé plus tard (mais ça peut être en “TODO” pour limiter la complexité).

**Base de données**

* **Modèle impacté** : `User`
* Exemples de documents :

```json
{
  "email": "alice@example.com",
  "active": true,
  "deviceID": "ESP32-001",
  "preferences": {
    "types": { "mail": true, "package": false, "alert": true },
    "quietHours": { "enabled": true, "from": "22:00", "to": "07:00" },
    "dailySummary": false
  }
}
```

**Flux global**

1. L’utilisateur s’abonne (déjà existant : `POST /api/users/subscribe`).
2. Le frontend garde l’email (localStorage par exemple) et lui donne accès à la page `/preferences`.
3. Sur `/preferences` :

   * `GET /api/users/:email/preferences` → pre-remplit le formulaire.
   * L’utilisateur modifie ses choix → `PUT /api/users/:email/preferences`.
4. Lorsqu’un nouvel événement arrive de l’ESP32 :

   * `notificationController` charge les `User` actifs.
   * Filtre selon les préférences (type + horaires).
   * Envoie des emails uniquement aux users qui ont choisi ce type et hors plage silencieuse.

---

### Idée 2 – **Historique détaillé des heartbeats** + page de monitoring

**Titre** : Monitoring de la santé de la boîte connectée

**US perso**

> *En tant que propriétaire de la boîte, je veux visualiser l’historique des heartbeats (batterie, WiFi, uptime) afin de surveiller la santé de mon ESP32 et détecter les pannes ou anomalies.*

**Critères d’acceptation (exemples)**

* CA1 : Je vois un graphique de la batterie sur les dernières 24h / 7 jours.
* CA2 : Je peux voir la liste des heartbeats avec `timestamp`, `rssi`, `battery_percent`, `uptime`, etc.
* CA3 : Si la batterie tombe sous un seuil défini (par ex. 20%), le statut est affiché en orange ou rouge sur la page de monitoring.
* CA4 : Les heartbeats sont **persistés en base**, pas perdus au redémarrage du serveur.

**Frontend**

* Nouvelle page : `/monitoring` ou `/device-health`
* Contenu :

  * Graphiques (via `recharts`) :

    * `battery_percent` dans le temps
    * `rssi` dans le temps
  * Timeline / tableau des heartbeats récents
* Nouveau service `heartbeat.api.js` :

  * `getHeartbeatHistory({ deviceID, from, to, limit })`

**Backend**

* Nouveau modèle `Heartbeat` (Mongo) reprenant les champs déjà manipulés par `heartbeatController`.
* `heartbeatController.receiveHeartbeat` :

  * En plus de pousser dans le tableau en mémoire, fait un `Heartbeat.create(...)`.
* Nouvelles routes :

  * `GET /api/heartbeat/history?deviceID=&from=&to=&limit=100`
  * Optionnel : `GET /api/heartbeat/stats` pour obtenir des agrégats (moyenne RSSI, min/max batterie, etc.)

---

### Idée 3 – Page **Admin des abonnés** (gestion des users + export)

**Titre** : Gestion des abonnés et export

**US perso**

> *En tant qu’administrateur de la boîte, je veux pouvoir voir et gérer la liste des emails abonnés, les activer/désactiver et exporter la liste, afin de garder le contrôle sur qui reçoit les notifications.*

**Critères d’acceptation (exemples)**

* CA1 : En étant connecté en admin, je peux accéder à une page listant tous les `User` actifs.
* CA2 : Je peux désactiver / réactiver un utilisateur via un toggle ou bouton.
* CA3 : Je peux exporter la liste des emails au format CSV.
* CA4 : Un utilisateur désactivé ne reçoit plus aucune notification.

**Frontend**

* Nouvelle page : `/admin/users`
* Composants :

  * Tableau des users (email, date d’inscription, statut)
  * Boutons “Activer / Désactiver”, “Exporter CSV”
* Protection d’accès :

  * Utiliser la page `Login.jsx` déjà existante (auth simplifiée “admin / 1234”) pour conditionner l’accès à `/admin/users`.

**Backend**

* Routes dans `userRoutes.js` :

  * `PATCH /api/users/:id/toggle` → active/désactive
  * `GET /api/users/export` → renvoie un CSV
* `userController` :

  * Ajouter `toggleUser` + `exportUsersCSV`

**Base de données**

* Réutilise le modèle `User` existant (pas forcément besoin de nouveaux champs).

---

## Choix de la fonctionnalité pour ton US perso

### Pertinence pédagogique

* **Idée 1 – Préférences de notification**

  * ✅ Couvre **les 3 couches** : formulaire frontend, update en base, logique métier au moment de l’envoi des mails.
  * ✅ Travaille sur un **vrai besoin utilisateur** : ne pas être spammé / personnaliser l’expérience.
  * ✅ Implique de toucher un peu à tout : **React form + API + Mongoose + contrôleur + service mailer**.

* **Idée 2 – Monitoring des heartbeats**

  * ✅ Très intéressant techniquement (séries temporelles, graphes).
  * ✅ Aussi full-stack (nouveau modèle, nouvelles routes, nouvelle page).
  * 🔸 Un peu plus “infra / technique” que “oriented user”, moins centré sur l’utilisateur final.

* **Idée 3 – Page Admin des abonnés**

  * ✅ Utile, simple à comprendre.
  * 🔸 Impact métier plus limité (principalement CRUD + export).
  * 🔸 Moins de logique “métiers” côté backend qu’Idée 1.

### Conclusion

👉 **Je te recommande de choisir l’Idée 1 : *Centre de préférences de notification* comme US perso.**

* Elle est **très cohérente** avec le projet (notifications emails déjà en place).
* Elle a une **bonne complexité pédagogique** : ni trop simple, ni monstrueuse.
* Elle montre que tu **comprends l’existant** (User, Notification, mailer) et que tu es capable de l’enrichir avec une feature centrée utilisateur.

---

## Détail de la fonctionnalité choisie : US perso + specs

### 🧩 US perso finale

> **En tant qu’utilisateur abonné aux alertes de ma boîte aux lettres connectée, je veux pouvoir choisir quels types de notifications je reçois (courrier, colis, alertes) et définir des heures de silence, afin d’éviter les notifications inutiles ou nocturnes.**

### ✅ Critères d’acceptation (détaillés)

1. **CA1 – Affichage des préférences existantes**

   * Given que je suis abonné avec mon email
   * When j’ouvre la page “Préférences de notification”
   * Then je vois un formulaire pré-rempli avec :

     * Les types activés/désactivés (courrier, colis, alertes)
     * La plage “Ne pas déranger” (active/inactive + heures)

2. **CA2 – Mise à jour des préférences**

   * Given que je modifie les cases à cocher ou les heures
   * When je clique sur “Enregistrer”
   * Then mes préférences sont sauvegardées en base et un message de succès s’affiche.

3. **CA3 – Filtrage par type**

   * Given que j’ai désactivé les notifications “colis”
   * When un événement de type “colis détecté” est enregistré par l’ESP32
   * Then je ne reçois **aucun email** pour cet événement
   * And les autres utilisateurs qui ont activé “colis” continuent de les recevoir.

4. **CA4 – Plage “Ne pas déranger”**

   * Given que j’ai activé “Ne pas déranger” de 22h00 à 07h00
   * When un événement survient à 23h30
   * Then je ne reçois pas de notification email à ce moment-là.

5. **CA5 – Comportement par défaut**

   * Given que je n’ai jamais ouvert la page des préférences
   * When je suis abonné
   * Then je reçois tous les types de notifications, sans plage de silence (comportement actuel).

---

## Impacts techniques détaillés

### 1. Impact Frontend

**Nouvelle page** : `src/pages/NotificationPreferences.jsx`

* Chargée via le routeur (si vous avez un router) ou intégrée via `DashboardContainer`.
* Composants possibles :

  * `Checkbox` pour chaque type de notification.
  * Sélecteurs d’heure (inputs type `time` HTML ou selects HH / mm).
  * Toggle “Activer la plage silencieuse”.

**Exemple de structure de state côté React :**

```js
const [types, setTypes] = useState({
  mail: true,
  package: true,
  alert: true,
});

const [quietHours, setQuietHours] = useState({
  enabled: false,
  from: "22:00",
  to: "07:00",
});
```

**Intégration avec le backend**

* Service `users.api.js` étendu :

```js
export async function getPreferences(email) {
  const res = await API.get(`/users/${encodeURIComponent(email)}/preferences`);
  return res.data;
}

export async function updatePreferences(email, preferences) {
  const res = await API.put(
    `/users/${encodeURIComponent(email)}/preferences`,
    { preferences }
  );
  return res.data;
}
```

* L’email de l’utilisateur peut être :

  * soit saisi une fois (dans un formulaire), puis stocké dans `localStorage`,
  * soit passé via un query param si vous avez un flux d’inscription.

**Modifications UI existantes**

* Ajouter un lien “Préférences” dans le menu (`SideNavigation` / `BottomNavigation`).
* Optionnel : ajouter un bouton “Configurer mes préférences” sur la page `Notifications`.

---

### 2. Impact Backend

**Modèle `User`**

Ajout du champ `preferences` :

```js
const userSchema = new mongoose.Schema(
  {
    email: { 
      type: String, 
      required: true, 
      unique: true,
      lowercase: true,
      trim: true
    },
    active: { type: Boolean, default: true },
    deviceID: { type: String, default: "ESP32-001" },

    preferences: {
      types: {
        mail: { type: Boolean, default: true },
        package: { type: Boolean, default: true },
        alert: { type: Boolean, default: true },
      },
      quietHours: {
        enabled: { type: Boolean, default: false },
        from: { type: String, default: "22:00" },
        to: { type: String, default: "07:00" },
      },
      dailySummary: { type: Boolean, default: false },
    }
  },
  { timestamps: true }
);
```

**Routes**

Dans `userRoutes.js` :

```js
const { subscribe, unsubscribe, getUsers, getPreferences, updatePreferences } = require("../controllers/userController");

router.get("/:email/preferences", getPreferences);
router.put("/:email/preferences", updatePreferences);
```

**Contrôleur (`userController.js`)**

* `getPreferences(req, res)` :

  * Récupère `req.params.email`
  * Cherche l’utilisateur
  * Retourne `user.preferences` ou des valeurs par défaut si `preferences` absent

* `updatePreferences(req, res)` :

  * Valide les valeurs (booléens + format HH:mm)
  * Met à jour `user.preferences`
  * Sauvegarde et renvoie la version mise à jour

**Filtrage lors de l’envoi des emails**

Dans la partie du `notificationController` où tu récupères les `User` pour envoyer les mails (ou dans `mailer.js` si c’est centralisé), ajuster ainsi :

1. Charger les users :

   ```js
   const users = await User.find({ active: true });
   ```

2. Filtrer selon le type d’event → type de notification (`mail`, `package`, `alert`) :

   ```js
   const notifType = mapType(event.type); // déjà existant

   const eligibleUsers = users.filter(u => {
     const prefs = u.preferences || {};
     const types = prefs.types || {};
     const quiet = prefs.quietHours || {};

     const acceptsType = types[notifType] !== false; // par défaut true

     // Vérif plage silencieuse
     let inQuietHours = false;
     if (quiet.enabled) {
       // Ici : logique pour comparer l'heure actuelle avec quiet.from / quiet.to
       // (tu peux implémenter quelque chose de simple au début)
     }

     return acceptsType && !inQuietHours;
   });
   ```

3. Envoyer un email pour chaque `eligibleUser`.

---

### 3. Impact Base de données

* Migration “douce” : les anciens `User` n’ont pas `preferences` → Mongoose appliquera les **defaults**.
* Tu peux prévoir un petit script ou une route admin pour afficher combien d’utilisateurs n’ont pas encore personnalisé leurs préférences (optionnel pour le projet scolaire).

---

Si tu veux, **étape suivante**, on peut :

1. Transformer cette US en partie “Rapport” pour ton projet (texte prêt pour ton wiki / rapport).
2. Dessiner un schéma de flux (du clic utilisateur → backend → DB → envoi mail).
3. Commencer à **détailler les endpoints (swagger-like)** ou même commencer le code contrôleur étape par étape.

Voici **7 nouvelles idées de fonctionnalités potentielles**, toutes compatibles avec ton projet actuel et suffisamment riches pour constituer une **US perso complète (backend + frontend + base de données)**.
Je t’ai préparé des idées variées : orientées utilisateur, orientées analyse, orientées fiabilité, orientées IoT…

À la fin, je te dirai lesquelles sont les **plus pertinentes pédagogiquement**.

---

# ⭐ 1) Système de **rappels intelligents** (si du courrier reste trop longtemps)

### **Idée**

> *En tant qu’utilisateur, je veux être alerté si un courrier ou un colis est resté dans la boîte plus longtemps qu’un seuil configurable (ex. 24h), afin d’éviter d’oublier du courrier important.*

### **Frontend**

* Nouvelle page : `/reminders`
* Paramètres configurables :

  * Durée avant rappel (12h, 24h, 48h…)
  * Types de rappels (email, notification visuelle sur dashboard)
* Indicateur sur le Dashboard : “⚠️ Courrier non récupéré depuis X heures”

### **Backend**

* Nouveau champ dans un modèle `ReminderConfig` (ou ajouté à `User`)
* Cron job interne (node-cron) qui tourne toutes les heures:

  * Vérifie les *derniers events* de type "mail" ou "package"
  * Calcule le temps écoulé
  * Déclenche un email si seuil dépassé

### **BD**

* `reminderEnabled`, `delayHours`, `lastReminderSent`

### **Pourquoi c’est intéressant ?**

* Utilise **analyse d’événements** + **programmation temporelle** + **envoi mail conditionnel**.

---

# ⭐ 2) Page **Statistiques avancées** (mode “analytics”)

Ton dashboard actuel est basique.
Cette feature ajouterait une vraie valeur.

### **Idée**

> *En tant qu’utilisateur, je veux voir des statistiques avancées de ma boîte (jours les plus actifs, temps moyen entre deux ouvertures, évolution de la batterie, qualité du signal réseau), afin de mieux comprendre son fonctionnement.*

### **Frontend**

Page complète `/analytics` avec :

* Histogramme du nombre d’événements par jour
* Graphique de la charge batterie vs temps
* Courbe du RSSI sur 7 jours
* Temps moyen entre deux dépôts

### **Backend**

Endpoints d'agrégation Mongo :

* `/events/stats/daily`
* `/heartbeat/stats/battery`
* `/heartbeat/stats/rssi`

### **BD**

* Requêtes d’agrégation Mongo ($group, $avg, $max, $min)

### **Pourquoi c’est intéressant ?**

* Use-case data-science léger
* Travaille les **pipelines d’agrégation MongoDB**

---

# ⭐ 3) Mode **Sécurité / Anti-intrusion** avec historique et alertes

### **Idée**

> *En tant qu’utilisateur, je veux recevoir une alerte si un comportement suspect est détecté (plusieurs ouvertures rapides, chute brutale du poids, batterie quasi vide), afin de protéger ma boîte.*

### **Frontend**

Page : `/security`

* Affiche les alertes de sécurité
* Bouton “Activer/Désactiver le mode sécurité”
* Messages colorés (rouge/orange)

### **Backend**

Détection temps réel dans eventController :

* Plusieurs ouvertures < 10 secondes → alerte
* Poids < 20 g alors qu’un colis était présent → possible retrait forcé
* Batterie < 5% → "risque d’arrêt imminent"

Génération d’une entrée dans un nouveau modèle `SecurityAlert`.

### **BD**

Modèle :

```js
{
  type: "intrusion" | "lowBattery" | "weirdActivity",
  timestamp,
  metadata: { ... }
}
```

### **Pourquoi c’est intéressant ?**

* Logique métier complexe
* Analyse temps réel d’une série d’événements

---

# ⭐ 4) **Journal d’activité complet** (“audit log”)

### **Idée**

> *En tant qu’administrateur, je veux un journal complet des actions du système (envoi email, réception heartbeat, création event, accès admin), afin d’être capable de diagnostiquer les problèmes.*

### **Frontend**

Page `/admin/logs`

* Liste filtrable (par type, date)
* Recherche texte
* Bouton “Exporter CSV”

### **Backend**

Middleware Express :

* Log automatique de chaque route appelée
* Log des erreurs
* Log des envois email

### **BD**

Nouveau modèle `SystemLog` :

```js
{
  action: "EMAIL_SENT" | "EVENT_RECEIVED" | "LOGIN_ATTEMPT",
  details: { ... },
  timestamp
}
```

### **Pourquoi c’est intéressant ?**

* Ajoute une couche professionnelle au projet
* Parfait pour un étudiant cherchant une feature **full-stack et orientée production**

---

# ⭐ 5) Synchronisation **multi-appareils**

(Plusieurs utilisateurs contrôlent la même boîte)

### **Idée**

> *En tant que famille ou colocation, nous voulons pouvoir partager l’accès à la même boîte, chacun avec son propre compte et ses préférences.*

### **Frontend**

* Page “Gérer les utilisateurs autorisés”
* Ajout d’un membre par email

### **Backend**

* Un `deviceID` peut être associé à plusieurs users
* Ajout d’un modèle `DeviceAccess`
* Filtre les accès selon permissions

### **BD**

```js
{
  userEmail,
  deviceID,
  role: "owner" | "member"
}
```

### **Pourquoi c’est intéressant ?**

* Introduit une forme de **permissions**
* Étend le concept actuel mono-utilisateur

---

# ⭐ 6) Mode **“message vocal” ou “message audio”**

(Enregistrer un message et l'envoyer à la boîte)

### **Idée**

> *En tant qu’utilisateur, je veux enregistrer un message audio court et l’envoyer à ma boîte, pour qu’il soit joué à l’aide d’un module buzzer ou haut-parleur.*

*(Même si ton ESP32 actuel n’a pas de haut-parleur, c’est une US parfaite à décrire et à simuler.)*

### **Frontend**

Page `/audio-message`

* Enregistrement via micro navigateur
* Aperçu + bouton “Envoyer à la boîte”

### **Backend**

* Endpoint upload (multipart)
* Enregistrement du fichier dans `/uploads`
* Stockage metadonnées en Mongo
* Endpoint `GET /api/audio/latest`

### **BD**

Modèle :

```js
{
  filePath,
  duration,
  deviceID,
  timestamp
}
```

### **Pourquoi c’est intéressant ?**

* Manipulation de fichiers (upload)
* Travaille sur un cas IoT avancé

---

# ⭐ 7) Mode **“Simulation / Rejeu d’événements”** (pour tests)

### **Idée**

> *En tant qu’étudiant ou développeur, je veux simuler des événements de la boîte (mail, colis, battery, rssi), pour tester l’interface sans avoir accès à l’ESP32.*

### **Frontend**

Page `/simulator`

* Sélecteur de type d’événement
* Formulaire pour valeurs (poids, RSSI, batterie…)
* Bouton “Simuler”

### **Backend**

Endpoint :

```
POST /api/simulate/event
```

qui :

* crée un faux Event
* crée une Notification
* déclenche le pipeline complet de notifications en emails
* met à jour la timeline

### **BD**

Aucun modèle supplémentaire (optionnel : log des simulations).

### **Pourquoi c’est intéressant ?**

* Parfait pour un projet académique
* Fonction très utile pour l’équipe
* Bonne démonstration de compréhension du backend existant

---

# 🎯 Quels sont les meilleurs candidats pédagogiquement ?

| Idée                  | Complexité | Pertinence projet | Richesse back/front/BD | Note globale                               |
| --------------------- | ---------- | ----------------- | ---------------------- | ------------------------------------------ |
| Rappels intelligents  | ★★★★☆      | ⭐⭐⭐⭐⭐             | ★★★★☆                  | **Excellent choix**                        |
| Statistiques avancées | ★★★☆☆      | ⭐⭐⭐⭐              | ★★★★★                  | Très bon                                   |
| Sécurité / intrusion  | ★★★★☆      | ⭐⭐⭐⭐⭐             | ★★★★☆                  | **Très bon**                               |
| Audit log             | ★★☆☆☆      | ⭐⭐⭐⭐⭐             | ★★★☆☆                  | Solide mais plus “admin”                   |
| Multi-appareils       | ★★★☆☆      | ⭐⭐⭐               | ★★★★☆                  | Moyen                                      |
| Message audio         | ★★★☆☆      | ⭐⭐                | ★★★★☆                  | Original mais moins lié au hardware actuel |
| Simulation            | ★★★★☆      | ⭐⭐⭐⭐⭐             | ★★★☆☆                  | **Idéal pour un projet scolaire**          |

---

# 🏆 Les **3 meilleures idées** selon ton contexte :

1. **Rappels intelligents automatiques (courrier non récupéré)**
2. **Statistiques avancées & analytics**
3. **Détection de comportements suspects (anti-intrusion)**

Si tu veux, je peux maintenant :
➡️ Détailler complètement l’une de ces idées en format **US perso + critères + specs techniques**
ou
➡️ T’aider à choisir celle la plus adaptée à ton niveau / ton groupe / ton évaluation.