<!-- Généré par scripts/generate-docs.js — ne pas modifier à la main. -->

[Nederlands](Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.md) · [English](Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.en.md) · **Français**

# [Baseline] - WIN - D - Windows Hello for Business Multi User

Windows Hello for Business pour les appareils partagés sur lesquels plusieurs utilisateurs se connectent. Mêmes exigences que la policy appareil ordinaire, mais sans configuration immédiatement après la connexion : sur un appareil partagé, chaque utilisateur serait sinon guidé dans la configuration du PIN à sa première connexion.

| | |
|---|---|
| Platform | Windows |
| Scope | Device (D) — affecter à des groupes d'appareils |
| Type | Device config |
| Affectation | — |
| Source | OpenIntuneBaseline Windows v3.8 — ES - Windows Hello for Business - D - WHfB Configuration, en OMA-URI et complétée par DisablePostLogonProvisioning |
| Fichier | [`Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.json`](Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.json) |

> Volontairement sans affectation : elle doit être affectée à un groupe d'appareils partagés, ou à tous les appareils d'une organisation où les utilisateurs peuvent configurer eux-mêmes Windows Hello (Paramètres, Comptes, Options de connexion) sans que Windows le demande. Profil personnalisé (OMA-URI) : DisablePostLogonProvisioning ne figure pas dans le Settings Catalog, et Intune refuse entièrement une policy de catalogue contenant un paramètre inconnu. Les cinq paramètres sont donc réunis dans un seul profil, afin que Windows Hello ne soit jamais activé sans que la configuration forcée soit désactivée. Nécessite Windows 10 2004, Windows 11 21H2 ou 22H2 avec les mises à jour d'avril 2024, ou une version ultérieure. CIPP renseigne %tenantid% ; pour un import hors CIPP, remplacez-le vous-même par l'ID du tenant. À ne pas combiner avec [Baseline] - WIN - D - Windows Hello for Business sur le même appareil.

## Normes

| Référentiel | Mesures |
|---|---|
| ISO/IEC 27001:2022 | A.5.17 Informations d'authentification<br>A.8.5 Authentification sécurisée |
| NIS2 art. 21(2) | art. 21(2)(i) sécurité des ressources humaines, politiques de contrôle d'accès et gestion des actifs<br>art. 21(2)(j) authentification à plusieurs facteurs et communications sécurisées |
| NIST CSF 2.0 | PR.AA-01<br>PR.AA-03 |

Ce que cela signifie pour chaque norme et ce qui reste nécessaire sur le plan organisationnel : [COMPLIANCE.fr.md](../../../docs/COMPLIANCE.fr.md).

## Conditional Access

Ces stratégies Conditional Access du dépôt CA-Policies s'appuient sur cette policy. Avant de la modifier ou de la supprimer, vérifiez l'effet là-bas.

| Stratégie CA | State | Ce que cette policy fait pour elle |
|---|---|---|
| 2055 - GRANT - Phishing Resistant MFA for Admins | disabled | Configure Windows Hello for Business : sous Windows, la manière habituelle de satisfaire à une MFA résistante au phishing. Sans WHfB, il ne reste qu'une passkey séparée ou une clé de sécurité. |
| 2120 - GRANT - Phishing Resistant MFA for All Users | enabled | Configure Windows Hello for Business : sous Windows, la manière habituelle de satisfaire à une MFA résistante au phishing. Sans WHfB, il ne reste qu'une passkey séparée ou une clé de sécurité. |
| 2125 - GRANT - Phishing Resistant MFA for Rollout Groups | enabled | Configure Windows Hello for Business : sous Windows, la manière habituelle de satisfaire à une MFA résistante au phishing. Sans WHfB, il ne reste qu'une passkey séparée ou une clé de sécurité. |
| 2126 - GRANT - Phishing Resistant MFA for Passkey Campaign | report-only | Configure Windows Hello for Business : sous Windows, la manière habituelle de satisfaire à une MFA résistante au phishing. Sans WHfB, il ne reste qu'une passkey séparée ou une clé de sécurité. |
| 2155 - GRANT - Virtual Desktop Phishing Resistant MFA | report-only | Configure Windows Hello for Business : sous Windows, la manière habituelle de satisfaire à une MFA résistante au phishing. Sans WHfB, il ne reste qu'une passkey séparée ou une clé de sécurité. |

## Propriétés — 35

Une configuration d'appareil classique n'a pas de settingDefinitionId mais des propriétés fixes.

| Propriété | Valeur |
|---|---|
| `omaSettings[0].@odata.type` | #microsoft.graph.omaSettingBoolean |
| `omaSettings[0].displayName` | Do not start setup after sign-in |
| `omaSettings[0].description` | — |
| `omaSettings[0].omaUri` | ./Device/Vendor/MSFT/PassportForWork/%tenantid%/Policies/DisablePostLogonProvisioning |
| `omaSettings[0].isEncrypted` | false |
| `omaSettings[0].value` | true |
| `omaSettings[0].isReadOnly` | false |
| `omaSettings[1].@odata.type` | #microsoft.graph.omaSettingBoolean |
| `omaSettings[1].displayName` | Use Windows Hello for Business |
| `omaSettings[1].description` | — |
| `omaSettings[1].omaUri` | ./Device/Vendor/MSFT/PassportForWork/%tenantid%/Policies/UsePassportForWork |
| `omaSettings[1].isEncrypted` | false |
| `omaSettings[1].value` | true |
| `omaSettings[1].isReadOnly` | false |
| `omaSettings[2].@odata.type` | #microsoft.graph.omaSettingBoolean |
| `omaSettings[2].displayName` | Require a TPM |
| `omaSettings[2].description` | — |
| `omaSettings[2].omaUri` | ./Device/Vendor/MSFT/PassportForWork/%tenantid%/Policies/RequireSecurityDevice |
| `omaSettings[2].isEncrypted` | false |
| `omaSettings[2].value` | true |
| `omaSettings[2].isReadOnly` | false |
| `omaSettings[3].@odata.type` | #microsoft.graph.omaSettingInteger |
| `omaSettings[3].displayName` | Minimum PIN length |
| `omaSettings[3].description` | — |
| `omaSettings[3].omaUri` | ./Device/Vendor/MSFT/PassportForWork/%tenantid%/Policies/PINComplexity/MinimumPINLength |
| `omaSettings[3].isEncrypted` | false |
| `omaSettings[3].value` | 6 |
| `omaSettings[3].isReadOnly` | false |
| `omaSettings[4].@odata.type` | #microsoft.graph.omaSettingBoolean |
| `omaSettings[4].displayName` | PIN recovery |
| `omaSettings[4].description` | — |
| `omaSettings[4].omaUri` | ./Device/Vendor/MSFT/PassportForWork/%tenantid%/Policies/EnablePinRecovery |
| `omaSettings[4].isEncrypted` | false |
| `omaSettings[4].value` | true |
| `omaSettings[4].isReadOnly` | false |

---

Retour à la [vue d'ensemble Windows](../README.fr.md) · [README principal](../../../README.fr.md)
