
#  Lab : Root Android & Analyse de Sécurité

##  Objectif

Ce lab a pour objectif de comprendre l’impact du rooting Android sur la sécurité du système et des applications. Il s’agit d’observer comment l’obtention des privilèges root affecte les mécanismes de protection comme le sandboxing, Verified Boot et l’intégrité du système.

---

## Fiche périmètre

* **Application :** MyApplication (Hello World)
* **Support :** Android Virtual Device (AVD)
* **Version Android :** API 33 (Android 13)
* **Objectif :** Comprendre le rooting et ses impacts
* **Données :** Fictives
* **Réseau :** Environnement de test isolé

---

##  Environnement

* Android Studio
* AVD Pixel 4 (Google APIs)
* ADB (Android Debug Bridge)

---

##  Scénarios de test

* **Scénario 1 :** Lancement de l'application
  <img width="434" height="733" alt="Capture d&#39;écran 2026-04-26 200030" src="https://github.com/user-attachments/assets/ca72f18c-40d0-4cf2-84fd-7ec7036df8fd" />

* **Scénario 2 :** Fermeture et relancement
  <img width="331" height="715" alt="image" src="https://github.com/user-attachments/assets/ac139dc7-dabd-45e8-89c8-ff541f9eb7a3" />
  <img width="362" height="711" alt="image" src="https://github.com/user-attachments/assets/070b184e-9656-4aed-9e9f-0daaa5d0082a" />


* **Scénario 3 :** Rotation de l’écran
  <img width="490" height="1036" alt="Capture d&#39;écran 2026-04-26 193836" src="https://github.com/user-attachments/assets/3f1ce4f8-00bf-41fb-b55a-fee46d364c94" />




---

## 🔓 Rooting de l’AVD

### Commandes utilisées

adb devices
adb root
adb remount
adb shell id

### Vérification

Résultat :

uid=0(root)

<img width="1645" height="150" alt="Capture d&#39;écran 2026-04-26 200149" src="https://github.com/user-attachments/assets/981f2b66-6a9a-41ad-8a65-daaf595bb924" />


---

## 🔐 Vérification de la sécurité

Commandes :

adb shell getprop ro.boot.veritymode
adb shell getprop ro.boot.vbmeta.device_state

Résultat :

* verity actif (enforcing)
* accès root confirmé

<img width="1243" height="174" alt="Capture d&#39;écran 2026-04-26 200357" src="https://github.com/user-attachments/assets/6aeec66b-f3ff-48ad-b135-25c0176956ba" />


##  Test de l’application après root

Les scénarios ont été rejoués après l’obtention du root.

### Observations :

* L’application fonctionne normalement
* Aucun bug visible
* Le comportement reste stable

<img width="475" height="557" alt="Capture d&#39;écran 2026-04-26 200455" src="https://github.com/user-attachments/assets/19ecccd5-8ea0-4511-aad8-cf30caabdac9" />
<img width="800" height="844" alt="Capture d&#39;écran 2026-04-26 200520" src="https://github.com/user-attachments/assets/6982ee62-4b51-4cc4-9ca6-527c8cc294b3" />
<img width="763" height="804" alt="Capture d&#39;écran 2026-04-26 200545" src="https://github.com/user-attachments/assets/4a63bcea-139c-4fdb-8a2c-5ddb850ce26d" />
<img width="331" height="715" alt="Capture d&#39;écran 2026-04-26 202106" src="https://github.com/user-attachments/assets/d8377590-5810-45e2-a2ed-63ed6f7b4011" />
<img width="362" height="711" alt="Capture d&#39;écran 2026-04-26 202119" src="https://github.com/user-attachments/assets/0c5253c9-7d02-47b0-9641-b8cb52ea9140" />






## Analyse de sécurité

Le rooting permet d’obtenir un accès complet au système Android. Cela compromet les mécanismes de sécurité comme le sandboxing des applications.

Un attaquant disposant des privilèges root peut :

* Accéder aux données internes des applications
* Modifier les fichiers système
* Contourner les protections de sécurité

---

##  Risques 

* Accès non autorisé aux données
* Fuite d’informations sensibles
* Modification du système
* Perte d’intégrité

---

## Mesures défensives

* Utilisation d’un environnement isolé
* Données fictives uniquement
* AVD dédié aux tests
* Réinitialisation après utilisation

---

##  Références OWASP

### MASVS

* STORAGE-1 : stockage sécurisé des données sensibles
* NETWORK-1 : communications sécurisées (TLS)

### MASTG

* Analyse des fichiers internes
* Analyse des logs avec adb logcat

---

## Réinitialisation de l’environnement

L’AVD a été réinitialisé à la fin du test (Wipe Data).



## Conclusion

Ce laboratoire a permis de comprendre que, même si une application fonctionne normalement, le rooting compromet la sécurité globale du système. L’accès root permet de contourner les protections Android et expose les données à des risques importants.

---

## Checklist finale

* ✔️ Root effectué
* ✔️ Tests réalisés
* ✔️ Analyse effectuée

## Autrice
Ella Vanessa MUGISHA
* ✔️ Preuves ajoutées
* ✔️ Reset effectué
