<!-- Généré par scripts/generate-docs.js — ne pas modifier à la main. -->

[Nederlands](Baseline_WIN_D_Shared_Devices_SharePoint_Team_Sites_3_Libraries.md) · [English](Baseline_WIN_D_Shared_Devices_SharePoint_Team_Sites_3_Libraries.en.md) · **Français**

# [Baseline] - WIN - D - Shared Devices SharePoint Team Sites 3 Libraries

Synchronise automatiquement trois bibliothèques SharePoint du client pour chaque utilisateur des appareils partagés, en fichiers en ligne uniquement, afin que chacun ait les dossiers partagés dans l'Explorateur sans les ajouter lui-même.

| | |
|---|---|
| Platform | Windows |
| Scope | Device (D) — affecter à des groupes d'appareils |
| Type | Settings Catalog |
| Affectation | — |
| Source | Baseline propre — Configure team site libraries to sync automatically (AutoMountTeamSites, Microsoft Learn : Use OneDrive policies to control sync settings). Nom et ID de bibliothèque par bibliothèque depuis les variables CIPP %SharedTeamSiteName%/%SharedTeamSiteLibraryId%, %SharedTeamSite2Name%/%SharedTeamSite2LibraryId%, %SharedTeamSite3Name%/%SharedTeamSite3LibraryId%. |
| Fichier | [`Baseline_WIN_D_Shared_Devices_SharePoint_Team_Sites_3_Libraries.json`](Baseline_WIN_D_Shared_Devices_SharePoint_Team_Sites_3_Libraries.json) |

> Variante de [Baseline] - WIN - D - Shared Devices SharePoint Team Sites pour trois bibliothèques : n'en affectez qu'une seule par appareil à SG-D-UEM-WIN-Shared, car elles définissent le même paramètre et sont en conflit ensemble. Une variable CIPP remplit une seule valeur et ne peut pas ajouter de ligne à la liste, et une variable inexistante arrive littéralement dans le tenant ; d'où une variante fixe par nombre. Variables : %SharedTeamSiteName%/%SharedTeamSiteLibraryId%, %SharedTeamSite2Name%/%SharedTeamSite2LibraryId%, %SharedTeamSite3Name%/%SharedTeamSite3LibraryId%. À affecter à SG-D-UEM-WIN-Shared, avec [Baseline] - WIN - D - Shared Devices OneDrive (Fichiers à la demande est requis). Définissez par tenant dans CIPP les variables %SharedTeamSiteName%, %SharedTeamSite2Name%, %SharedTeamSite3Name% (les noms dans l'Explorateur) et %SharedTeamSiteLibraryId%, %SharedTeamSite2LibraryId%, %SharedTeamSite3LibraryId%. L'ID de bibliothèque se trouve dans SharePoint : ouvrez la bibliothèque, Synchroniser, annulez la demande de OneDrive et choisissez Copier l'ID de bibliothèque. Microsoft le déconseille pour les bibliothèques de plus de 5 000 fichiers ou dossiers et pour plus de 1 000 appareils par bibliothèque. OneDrive monte la bibliothèque dans les huit heures suivant la connexion ; sur un appareil partagé avec des profils toujours nouveaux, un utilisateur peut donc devoir attendre la première fois. Les ID Settings Catalog suivent le modèle des autres paramètres OneDrive et ne figurent littéralement dans aucune source : si CIPP refuse le template, reprenez les ID du Settings Catalog (Configure team site libraries to sync automatically).

## Normes

| Référentiel | Mesures |
|---|---|
| ISO/IEC 27001:2022 | A.8.13 Sauvegarde des informations<br>A.8.12 Prévention de la fuite de données |
| NIS2 art. 21(2) | art. 21(2)(c) continuité des activités et gestion des crises |
| CIS Controls v8.1 | 11.2 Perform Automated Backups |
| NIST CSF 2.0 | PR.DS-11 |

Ce que cela signifie pour chaque norme et ce qui reste nécessaire sur le plan organisationnel : [COMPLIANCE.fr.md](../../../docs/COMPLIANCE.fr.md).

## Paramètres — 8

Les lignes en retrait sont des paramètres enfants : ils ne s'appliquent que si le
paramètre parent a la valeur indiquée.

| Paramètre | Valeur |
|---|---|
| `device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites` | 1 |
| &nbsp;&nbsp;&nbsp;&nbsp;`device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites_automountteamsiteslistbox` | *(3 items)* |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*item 1* | |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites_automountteamsiteslistbox_key` | %SharedTeamSiteName% |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites_automountteamsiteslistbox_value` | %SharedTeamSiteLibraryId% |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*item 2* | |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites_automountteamsiteslistbox_key` | %SharedTeamSite2Name% |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites_automountteamsiteslistbox_value` | %SharedTeamSite2LibraryId% |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*item 3* | |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites_automountteamsiteslistbox_key` | %SharedTeamSite3Name% |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`device_vendor_msft_policy_config_onedrivengscv2~policy~onedrivengsc_automountteamsites_automountteamsiteslistbox_value` | %SharedTeamSite3LibraryId% |

---

Retour à la [vue d'ensemble Windows](../README.fr.md) · [README principal](../../../README.fr.md)
