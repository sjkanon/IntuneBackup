<!-- Gegenereerd door scripts/generate-docs.js — niet met de hand bijwerken. -->

**Nederlands** · [English](Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.en.md) · [Français](Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.fr.md)

# [Baseline] - WIN - D - Windows Hello for Business Multi User

Windows Hello for Business voor gedeelde apparaten waar meerdere gebruikers op inloggen. Zelfde eisen als de gewone apparaatpolicy, maar zonder inrichting direct na het aanmelden: op een gedeeld apparaat zou elke gebruiker anders bij de eerste aanmelding door de PIN-inrichting worden geleid.

| | |
|---|---|
| Platform | Windows |
| Scope | Device (D) — toewijzen aan apparaatgroepen |
| Type | Device config |
| Toewijzing | — |
| Bron | OpenIntuneBaseline Windows v3.8 — ES - Windows Hello for Business - D - WHfB Configuration, als OMA-URI en aangevuld met DisablePostLogonProvisioning |
| Bestand | [`Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.json`](Baseline_WIN_D_Windows_Hello_for_Business_Multi_User.json) |

> Bewust zonder toewijzing: hoort op een groep met gedeelde apparaten, of op alle apparaten van een organisatie waar gebruikers Windows Hello zelf mogen instellen (Instellingen, Accounts, Aanmeldingsopties) zonder dat Windows erom vraagt. Custom profiel (OMA-URI): DisablePostLogonProvisioning staat niet in de Settings Catalog, en Intune weigert een catalogus-policy met een onbekende instelling helemaal. Alle vijf de instellingen staan daarom samen in één profiel, zodat Windows Hello nooit aan staat zonder dat de verplichte inrichting uit is. Vraagt Windows 10 2004, Windows 11 21H2 of 22H2 met de updates van april 2024, of nieuwer. CIPP vult %tenantid% in; bij een import buiten CIPP zelf vervangen door de tenant-ID. Niet samen met [Baseline] - WIN - D - Windows Hello for Business op hetzelfde apparaat.

## Normen

| Kader | Controls |
|---|---|
| ISO/IEC 27001:2022 | A.5.17 Authenticatie-informatie<br>A.8.5 Veilige authenticatie |
| NIS2 art. 21(2) | art. 21(2)(i) personeelsbeveiliging, toegangsbeleid en beheer van bedrijfsmiddelen<br>art. 21(2)(j) multifactorauthenticatie en beveiligde communicatie |
| NIST CSF 2.0 | PR.AA-01<br>PR.AA-03 |

Wat dit per norm betekent en wat er organisatorisch naast nodig is: [COMPLIANCE.md](../../../docs/COMPLIANCE.md).

## Conditional Access

Deze Conditional Access-policies uit de CA-Policies-repo leunen op deze policy. Wijzig of verwijder je hem, kijk dan eerst wat dat daar doet.

| CA-policy | State | Wat deze policy ervoor doet |
|---|---|---|
| 2055 - GRANT - Phishing Resistant MFA for Admins | disabled | Richt Windows Hello for Business in: op Windows de gewone manier om aan phishing-resistente MFA te voldoen. Zonder WHfB blijft daar alleen een losse passkey of beveiligingssleutel over. |
| 2120 - GRANT - Phishing Resistant MFA for All Users | enabled | Richt Windows Hello for Business in: op Windows de gewone manier om aan phishing-resistente MFA te voldoen. Zonder WHfB blijft daar alleen een losse passkey of beveiligingssleutel over. |
| 2125 - GRANT - Phishing Resistant MFA for Rollout Groups | enabled | Richt Windows Hello for Business in: op Windows de gewone manier om aan phishing-resistente MFA te voldoen. Zonder WHfB blijft daar alleen een losse passkey of beveiligingssleutel over. |
| 2126 - GRANT - Phishing Resistant MFA for Passkey Campaign | report-only | Richt Windows Hello for Business in: op Windows de gewone manier om aan phishing-resistente MFA te voldoen. Zonder WHfB blijft daar alleen een losse passkey of beveiligingssleutel over. |
| 2155 - GRANT - Virtual Desktop Phishing Resistant MFA | report-only | Richt Windows Hello for Business in: op Windows de gewone manier om aan phishing-resistente MFA te voldoen. Zonder WHfB blijft daar alleen een losse passkey of beveiligingssleutel over. |

## Eigenschappen — 35

Een klassieke device configuration heeft geen settingDefinitionId's maar vaste eigenschappen.

| Eigenschap | Waarde |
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

Terug naar het [Windows-overzicht](../README.md) · [hoofd-README](../../../README.md)
