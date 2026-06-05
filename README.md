# Lab — Bypass SSL Pinning avec Frida Script, Burp Suite et Android

## 1. Avertissement éthique

Ce lab a été réalisé uniquement dans un cadre pédagogique et légal, sur un environnement contrôlé.
L’objectif est de comprendre comment inspecter le trafic HTTPS d’une application Android lors d’un audit de sécurité autorisé.

Le contournement du SSL pinning ne doit jamais être utilisé contre des applications ou systèmes sans autorisation.

---

## 2. Objectif du lab

L’objectif de ce lab est de neutraliser le SSL pinning d’une application Android à l’aide de **Frida** et d’un script JavaScript personnalisé.

Contrairement au lab précédent basé sur Objection, ce lab utilise directement Frida avec un script de bypass.

Les objectifs principaux sont :

* installer et vérifier Frida côté PC ;
* démarrer `frida-server` sur l’émulateur Android ;
* configurer Burp Suite comme proxy ;
* rediriger le trafic Android vers Burp ;
* créer et lancer un script Frida de bypass SSL pinning ;
* neutraliser les vérifications Java liées à `TrustManager`, `Conscrypt`, `OkHttp`, `TrustKit` et `WebView` ;
* valider la capture du trafic HTTPS dans Burp Suite.

---

## 3. Environnement utilisé

L’environnement de test est composé de :

| Élément                 | Description                  |
| ----------------------- | ---------------------------- |
| Système hôte            | Windows avec PowerShell      |
| Appareil Android        | Émulateur Android            |
| Outil d’instrumentation | Frida 17.9.1                 |
| Serveur Frida Android   | `frida-server`               |
| Proxy HTTPS             | Burp Suite                   |
| Application cible       | SSL Pinning Demo             |
| Script utilisé          | `sslpin_bypass_universal.js` |

---

## 4. Démarrage de frida-server et vérification Frida

La première étape consiste à envoyer `frida-server` vers l’émulateur Android, lui donner les droits d’exécution, puis le lancer.

Les commandes utilisées sont :

```powershell
adb root
adb push .\frida-server /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell pkill frida-server
adb shell "/data/local/tmp/frida-server >/dev/null 2>&1 &"
```

Ensuite, la présence du processus Frida est vérifiée avec :

```powershell
adb shell ps -A | findstr frida
```

La commande suivante permet aussi de vérifier que Frida communique correctement avec l’émulateur :

```powershell
frida-ps -Uai
```

Cette commande affiche la liste des applications installées ou en cours d’exécution sur l’appareil Android.

<img width="1127" height="831" alt="image" src="https://github.com/user-attachments/assets/17d3b39d-bd20-43ed-9c53-47a7fa1767da" />


Cette capture montre que :

* `frida-server` a été poussé sur Android ;
* les permissions d’exécution ont été appliquées ;
* le processus `frida-server` est actif ;
* `frida-ps -Uai` affiche correctement les applications Android.

---

## 5. Configuration du proxy Burp Suite

Burp Suite a été configuré pour intercepter le trafic HTTP/HTTPS provenant de l’émulateur.

Dans Burp, le proxy écoute sur :

```text
127.0.0.1:8080
```

<img width="776" height="273" alt="image" src="https://github.com/user-attachments/assets/a6d78615-3313-44b4-8ba2-82552ac722f5" />


Cette capture montre le listener Burp actif sur le port `8080`.

---

## 6. Configuration du proxy Android

Comme le test est réalisé sur un émulateur Android, l’adresse spéciale suivante est utilisée :

```text
10.0.2.2
```

Cette adresse permet à l’émulateur d’accéder au localhost de la machine hôte.

La configuration du proxy Android est effectuée avec :

```powershell
adb shell settings put global http_proxy 10.0.2.2:8080
```

Puis vérifiée avec :

```powershell
adb shell settings get global http_proxy
```

Le résultat attendu est :

```text
10.0.2.2:8080
```

<img width="776" height="212" alt="image" src="https://github.com/user-attachments/assets/27823c25-9472-450f-9c35-a0fe089e24de" />


Cette capture prouve que l’émulateur redirige bien son trafic vers Burp Suite.

---

## 7. Première validation dans Burp Suite

Après la configuration du proxy, Burp Suite reçoit des requêtes provenant de l’émulateur Android.

<img width="787" height="126" alt="image" src="https://github.com/user-attachments/assets/f8637348-668f-4957-95f2-72654d0ce274" />


Cette capture montre que Burp reçoit du trafic HTTP depuis l’émulateur.
Cela valide la configuration réseau avant de passer au bypass SSL pinning.

---

## 8. Application cible : SSL Pinning Demo

L’application utilisée pour le test est **SSL Pinning Demo**.

Elle contient plusieurs boutons permettant de générer des requêtes réseau avec différents mécanismes de protection :

* `UNPINNED REQUEST`
* `UNPINNED WEBVIEW REQUEST`
* `UNPINNED HTTP/3 REQUEST`
* `CONFIG-PINNED REQUEST`
* `CONTEXT-PINNED REQUEST`
* `OKHTTP PINNED REQUEST`
* `VOLLEY PINNED REQUEST`

<img width="377" height="381" alt="image" src="https://github.com/user-attachments/assets/a1bc10f3-85df-49f2-b078-46cb2bfa2377" />

Cette capture présente l’application cible utilisée pour générer les requêtes HTTPS.

---

## 9. Création du script Frida de bypass

Un script Frida nommé `sslpin_bypass_universal.js` a été créé.

Ce script permet de neutraliser plusieurs mécanismes de vérification SSL/TLS, notamment :

* `SSLContext.init`
* `X509TrustManager`
* `TrustManagerImpl`
* `OkHttp CertificatePinner`
* `TrustKit`
* `WebViewClient`
* `HostnameVerifier`

Le script injecte un `TrustManager` permissif et remplace certaines méthodes de vérification afin d’accepter les certificats présentés par le proxy.

<img width="786" height="576" alt="image" src="https://github.com/user-attachments/assets/015c5c72-bcbb-4cfd-91a8-f1b586355246" />


Cette capture montre l’édition du script `sslpin_bypass_universal.js`.

---

## 10. Lancement du script Frida

Le script Frida est lancé contre l’application cible afin d’injecter les hooks dès l’exécution de l’application.

La commande utilisée est de la forme :

```powershell
frida -U -f <package_name> -l sslpin_bypass_universal.js --no-pause
```

Dans ce lab, l’application cible est lancée sous Frida, puis le script installe les hooks nécessaires.

La console Frida affiche plusieurs messages importants :

```text
SSLContext.init patched
X509TrustManager patches attempted
com.android.org.conscrypt.TrustManagerImpl patched
OkHttp CertificatePinner patched
TrustKit PinningTrustManager patched
TrustKit OkHostnameVerifier patched
Default HostnameVerifier patched
WebViewClient patched
Universal SSL pinning bypass installed
```

**Photo à insérer ici : Page 3 — Capture du haut**

```md
![Script Frida lancé avec succès](docs/screenshots/07_frida_script_loaded.png)
```

Cette capture est une des plus importantes du rapport, car elle montre que le script Frida est chargé et que les hooks SSL pinning sont installés.

---

## 11. Validation côté application

Après l’installation des hooks Frida, l’application SSL Pinning Demo est utilisée pour relancer les requêtes protégées.

Les boutons `CONFIG-PINNED REQUEST` et `CONTEXT-PINNED REQUEST` deviennent verts, ce qui indique que les requêtes ont réussi après le bypass.

<img width="785" height="445" alt="image" src="https://github.com/user-attachments/assets/60017076-2e87-422e-9af2-6aa7741302b4" />


Cette capture montre que certaines requêtes protégées par SSL pinning passent correctement après l’injection du script Frida.

---

## 12. Validation dans Burp Suite

Après le bypass SSL pinning, Burp Suite affiche plusieurs requêtes HTTPS interceptées.

Les requêtes visibles incluent des domaines de test tels que :

```text
amusing.httptoolkit...
sha256.badssl.com
ecc384.badssl.com
connectivitycheck...
```

Les réponses HTTP retournent des codes `200`, ce qui signifie que les requêtes passent correctement.

<img width="545" height="471" alt="image" src="https://github.com/user-attachments/assets/afaade05-71b9-4071-8282-07c131fd43ba" />

<img width="780" height="133" alt="image" src="https://github.com/user-attachments/assets/e43c3e6e-cace-4fc8-a951-6afc315b25a8" />



Cette capture valide le résultat principal du lab : le trafic HTTPS de l’application est visible dans Burp Suite.

---

## 13. Complément : hooks Java et natifs

La dernière capture montre que le script Frida installe aussi des hooks supplémentaires, notamment :

```text
SSLContext.init patched
X509TrustManager patches attempted
TrustManagerImpl patched
Universal SSL pinning bypass installed
Hooked SSL_get_verify_result
Hooked X509_verify_cert
```

Cela indique que le bypass couvre à la fois :

* des vérifications SSL côté Java ;
* des vérifications plus basses liées aux bibliothèques natives SSL.

<img width="782" height="381" alt="image" src="https://github.com/user-attachments/assets/b7fa2723-3332-4d79-810b-96b94cb71761" />

Cette capture montre que Frida a installé des hooks sur des fonctions liées à la vérification SSL/TLS.

---

## 14. Résultat obtenu

À la fin du lab, les résultats suivants ont été obtenus :

| Étape                                       | Résultat |
| ------------------------------------------- | -------- |
| ADB détecte l’émulateur                     | Réussi   |
| frida-server lancé sur Android              | Réussi   |
| `frida-ps -Uai` affiche les applications    | Réussi   |
| Proxy Burp configuré                        | Réussi   |
| Proxy Android configuré sur `10.0.2.2:8080` | Réussi   |
| Application SSL Pinning Demo lancée         | Réussi   |
| Script `sslpin_bypass_universal.js` chargé  | Réussi   |
| Hooks SSL installés                         | Réussi   |
| Requêtes HTTPS visibles dans Burp           | Réussi   |

---

## 15. Captures utilisées

| Figure    | Capture                                      | Emplacement dans le rapport |
| --------- | -------------------------------------------- | --------------------------- |
| Figure 1  | Frida-server lancé et `frida-ps -Uai`        | Section 4                   |
| Figure 2  | Burp Proxy Listener                          | Section 5                   |
| Figure 3  | Proxy Android `10.0.2.2:8080`                | Section 6                   |
| Figure 4  | Première requête Burp                        | Section 7                   |
| Figure 5  | SSL Pinning Demo                             | Section 8                   |
| Figure 6  | Script Frida `sslpin_bypass_universal.js`    | Section 9                   |
| Figure 7  | Script Frida lancé et hooks installés        | Section 10                  |
| Figure 8  | Requêtes pinning réussies dans l’application | Section 11                  |
| Figure 9  | Trafic HTTPS capturé dans Burp               | Section 12                  |
| Figure 10 | Hooks Java et natifs Frida                   | Section 13                  |

---

## 16. Problèmes rencontrés

### Problème 1 — Architecture de frida-server

L’émulateur utilisé est en architecture `x86_64`, mais un binaire Frida `x86` a d’abord été utilisé.

Après test, `frida-server` a tout de même pu être lancé correctement, et la commande suivante a confirmé la communication avec l’émulateur :

```powershell
frida-ps -Uai
```

### Problème 2 — Configuration du proxy

Le proxy Android devait être configuré avec :

```text
10.0.2.2:8080
```

car l’environnement utilisé est un émulateur Android.

### Problème 3 — SSL pinning

Avant le bypass, certaines requêtes protégées par pinning pouvaient échouer.
Après injection du script Frida, plusieurs hooks ont été installés, ce qui a permis de capturer le trafic HTTPS dans Burp Suite.

---

## 17. Conclusion

Ce lab a permis de réaliser un contournement du SSL pinning à l’aide de Frida et d’un script JavaScript personnalisé.

Le script a permis de patcher plusieurs mécanismes de vérification SSL/TLS, notamment `SSLContext`, `TrustManager`, `Conscrypt`, `OkHttp`, `TrustKit` et `WebView`.

La validation finale a été réalisée dans Burp Suite, où plusieurs requêtes HTTPS de l’application ont été capturées avec succès.

Ce lab montre l’importance de comprendre les mécanismes de pinning SSL dans les applications Android et les limites des protections lorsqu’un attaquant dispose d’un environnement d’analyse dynamique.

Toutes les manipulations doivent rester limitées à un cadre légal, pédagogique ou professionnel autorisé.
