# calibbadge# Plugin GLPI « Calibration badge » (Pastille d'étalonnage)

Pour GLPI 11 et les **Actifs personnalisés** possédant un champ date d'étalonnage.

| Couleur | Signification |
|---------|---------------|
| Rouge   | Échéance dépassée |
| Jaune   | Échéance dans les N prochains jours, aujourd'hui inclus (30 par défaut) |
| Vert    | Échéance à plus de N jours |
| Gris    | Date non renseignée |

## Fonctionnalités

1. **Pastille sur la fiche** de chaque actif personnalisé.
2. **Coloration dans les listes** : la colonne « prochain étalonnage » est colorée (rouge / jaune / vert).
3. **Alertes e-mail** : tâche automatique `CalibAlert` (1 fois par jour) qui envoie la liste des équipements expirés ou à échéance proche aux adresses configurées et, en option, à chaque technicien responsable pour ses propres équipements.
4. **Tableau de bord** : un widget **« Étalonnage : vue des statuts »** (tuiles rouge / jaune / vert avec les compteurs, barre de répartition, les 5 équipements les plus urgents), plus 4 cartes simples (expirés, échéance proche, à jour, vue d'ensemble) et une page de suivi filtrable (lien dans la configuration).
5. **Boutons de filtre** (option désactivée par défaut, case à cocher dans la configuration) dans les listes, à côté de « Trier » : **Valide** (vert), **Très proches** (jaune), **Dépassés** (rouge). Ils appliquent un filtre de recherche GLPI sur le champ date (donc sur toute la liste, pas seulement la page affichée) ; un second clic sur le bouton actif retire le filtre.
6. **Export** des objets en **CSV, Excel et PDF** (menu Outils > Export des actifs personnalisés, ou bouton de la page de suivi) : tous les types ou un seul, filtre par état. Colonnes standard, champs personnalisés et étalonnage ; le CSV réunit tous les types dans un tableau, Excel crée une feuille par type, le PDF (A4 paysage) une section par type. Seuls les objets et champs visibles par le profil actif sont exportés ; corbeille et gabarits exclus. Réservé à l'interface standard (centrale). En **Excel et PDF**, la date d'étalonnage, l'échéance et l'état sont colorés comme dans les listes (le CSV ne gère pas les couleurs). La page de suivi et le tableau de bord ne montrent que les actifs que le profil a le droit de lire. Des boutons **CSV / Excel / PDF** figurent aussi dans chaque liste d'actifs personnalisés : ils exportent tous les objets de ce type, sans tenir compte des filtres de recherche.
7. **Traduction** : anglais (langue source) et français (`locales/fr_FR.po`).

## Coloriage des statuts

Sur la fiche et dans la liste des actifs :

| Champ (nom système par défaut) | Vert | Jaune | Orange | Rouge | Bleu |
|---|---|---|---|---|---|
| `custom_etat_physique` | Fonctionnel | En panne | | Hors service | Perdu |
| `custom_statut_metrologiques` | Etalonné | En étalonnage | En dérogation | Non étalonné | |

Noms des champs et valeurs réglables dans la configuration du plugin (plusieurs valeurs séparées par `;`, casse et accents ignorés). Un réglage laissé vide reprend sa valeur par défaut.

## Disponibilité

Sur la fiche d'un équipement dont la réservation est autorisée : pastille **Réservé** (rouge, date de fin au survol) si une réservation est en cours, sinon **Disponible** (vert). Les réservations à venir ne comptent pas.

## Code unique

Le champ `custom_code_aes` (nom système réglable dans la configuration) doit être unique entre tous les types d'actifs personnalisés qui le possèdent : l'ajout ou la modification avec un code déjà utilisé est refusé (casse et espaces en début/fin ignorés). Les objets de la corbeille gardent leur code, les gabarits sont ignorés. Les doublons existants sont listés dans la configuration. Après la création d'un nouveau type d'actif, le contrôle s'y applique dès la page suivante.

## Prochaine intervention

À l'enregistrement : prochaine intervention = dernière intervention + fréquence en mois (31/01 + 1 mois = 28 ou 29/02). Recalculée à chaque enregistrement de la fiche quand les deux valeurs sont renseignées ; sinon un message en donne la raison. Noms système réglables (défauts : `custom_derniere_intervention`, `custom_prochaine_intervention`, `custom_frequencce_mois`). Le champ calculé ne doit pas être en lecture seule pour le profil.

La date est aussi remplie pendant la saisie sur la fiche (`public/js/intervention.js`).

## Installation / mise à jour

1. Copier (ou remplacer) le dossier `calibbadge` dans `<glpi>/plugins/`
2. Configuration > Plugins > **Installer** (ou **Mettre à jour**) puis **Activer**
3. Ouvrir la configuration du plugin :
   - **champ date** : ID (ex. `45001`) ou nom système
   - **contenu du champ** : date d'échéance, ou date du dernier étalonnage (+ périodicité en mois)
   - **seuil jaune** : nombre de jours avant l'échéance
   - **en-tête de colonne** à colorer dans les listes (par défaut `prochain étalonnage`)
   - **destinataires** des alertes e-mail et option « prévenir le technicien responsable »
4. Vérifier que les notifications e-mail sont activées dans GLPI (Configuration > Notifications) et que la tâche `CalibAlert` est active (Configuration > Actions automatiques).
5. Tableau de bord : mode édition > ajouter une carte > groupe **Étalonnage** > **Étalonnage : vue des statuts**. Si GLPI propose un choix de type de widget, prendre « État des étalonnages » ; les cartes simples du même groupe restent disponibles en secours.

## Structure

```
calibbadge/
├── setup.php               déclaration du plugin et des hooks
├── hook.php                install / mise à jour / désinstall (config par défaut, tâche cron)
├── src/Badge.php           calcul de l'état, rendu de la pastille, lecture du champ
├── src/Scanner.php         parcours des actifs (cron, tableau de bord, page de suivi)
├── src/Cron.php            alertes e-mail
├── src/Dashboard.php       cartes de tableau de bord
├── src/Exporter.php        export CSV / Excel / PDF
├── src/Menu.php            entrée de menu Outils
├── front/export.php        page d'export
├── front/config.form.php   page de configuration
├── front/list.php          page de suivi
├── ajax/config.php         configuration envoyée au script de coloration des listes
├── public/js/export.js       boutons d'export dans les listes
├── public/js/headers.js      masque « Champs personnalisés - » dans les en-têtes
├── public/js/calibbadge.js   coloration de la colonne dans les listes (servi par GLPI 11)
├── public/css/calibbadge.css style complémentaire
└── locales/                calibbadge.pot, fr_FR.po, fr_FR.mo
```

## Boutons de filtre : conditions

- le champ de la configuration doit être son **numéro** (ex. `45001`, le même que dans les critères de recherche de GLPI) ; avec un nom système, les boutons sont masqués ;
- les boutons apparaissent quand la liste contient la colonne d'étalonnage, ou quand un filtre sur ce champ est actif (pour rester visibles si le filtre ne renvoie aucun résultat) ;
- règles : *Dépassés* = échéance avant aujourd'hui ; *Très proches* = d'aujourd'hui à N jours ; *Valide* = au-delà de N jours (N = seuil jaune de la configuration).

## Diagnostic : le tableau de bord ou la page de suivi affichent 0

Ouvrir `http://<serveur>/plugins/calibbadge/front/list.php?debug=1` (administrateurs seulement). La page montre le nombre d'actifs
trouvés, et pour les 3 premiers : le contenu brut de la colonne `custom_fields`, les clés de l'objet GLPI chargé et la valeur lue.
Si `value_from_object` est vide, le nom/ID du champ dans la configuration du plugin ne correspond à aucune de ces clés.

## Diagnostic : une liste n'est pas colorée

Ajouter `&calibdebug=1` à l'adresse de la liste (ou `?calibdebug=1` s'il n'y a pas encore de paramètre),
puis recharger avec Ctrl+F5. Un **panneau noir apparaît en bas de la page** et indique si le script est chargé,
si sa configuration est reçue, et la liste des en-têtes de colonnes vus dans la page.
Si le panneau n'apparaît pas, le script n'est pas chargé : vérifier que
`http://<serveur>/plugins/calibbadge/js/calibbadge.js` s'ouvre dans le navigateur
(GLPI 11 ne sert les fichiers JS/CSS que depuis le dossier `public/` du plugin).

## Notes

- Les couleurs sont dans `Badge::COLORS` (PHP) ; le script des listes les reçoit de `ajax/config.php`.
- Pour ajouter une langue : copier `locales/calibbadge.pot` en `locales/<code>.po`, traduire, puis compiler en `.mo` (`msgfmt`).
- Mode « dernier étalonnage » : 31 janvier + 1 mois donne le 28 (ou 29) février, pas le 3 mars.
