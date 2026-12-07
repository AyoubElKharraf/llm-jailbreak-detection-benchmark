# Brief Complet de Présentation — Soutenance de Projet

**Titre du projet :** Détection de Prompt Injection et de Jailbreak sur les LLM (*Benchmark TF-IDF + Régression Logistique vs DistilBERT*)  
**Formation :** Master M2I — Semestre 3 — Module 4 : Cybersécurité CEH  
**Groupe 7 :** Ayoub El Kharraf & Mansouri Taoufik  
**Dépôt :** `llm-jailbreak-detection-benchmark`  
**Durée cible de soutenance :** 12 à 15 minutes de présentation (+ démo live Streamlit & questions du jury)

---

## 1. Objectif de ce Document

Ce fichier fournit à tout agent IA (ou outil de génération de diapositives) **toutes les informations exactes, vérifiées et structurées** du projet afin de produire une présentation de soutenance professionnelle, fidèle aux résultats réels et scientifiquement rigoureuse.

### Règles strictes pour l'agent qui génère les slides
1. **Zéro chiffre inventé :** utiliser uniquement les métriques, effectifs et paramètres vérifiés ci-dessous.
2. **Honnêteté scientifique :** distinguer clairement :
   - ce qui a été **mesuré** dans le benchmark (942 tests communs, 1 graine, volumes d'entraînement distincts `core` vs `full`) ;
   - ce qui est une **proposition future** non encore évaluée (ex. : architecture en cascade Tier 1 / Tier 2).
3. **Message sécurité obligatoire :** rappeler explicitement qu'un classifieur pré-inférence ne garantit jamais 100 % de sécurité en production et doit s'intégrer dans une approche de **défense en profondeur** (*Defense-in-Depth*).
4. **Style des slides :** clair, visuel, peu de texte par slide (mots-clés, KPIs en grand, graphiques et schémas), avec des *speaker notes* (notes orales) pour guider les deux présentateurs.

---

## 2. Vue d'Ensemble & Répartition du Binôme

| Membre | Responsabilités principales | Livrables clés |
|---|---|---|
| **Ayoub El Kharraf** | Validation de la source Hugging Face, fine-tuning de **DistilBERT** (`full`), développement de l'interface web Streamlit (`app.py`), rédaction du **rapport final** | `01_exploration_eda/source_validation.md`, `03_distilbert_ayoub/`, `04_dashboard_comparaison_taoufik/app.py`, `05_rapport_final_ayoub/rapport_final.md` |
| **Mansouri Taoufik** | Audit EDA et préparation/déduplication des données, réalisation de la **Baseline TF-IDF + Régression Logistique** (`core`), consolidation et comparaison des prédictions | `01_exploration_eda/eda_report.md` & `prepare_dataset.py`, `02_baseline_taoufik/`, `04_dashboard_comparaison_taoufik/compare_models.py` & `comparison_protocol.md` |

---

## 3. Fiche Technique des Données & Résultats Vérifiés

### 3.1 Dataset et Audit (Phase 1)
- **Source :** `neuralchemy/Prompt-injection-dataset` (Hugging Face, licence Apache-2.0, révision figée `7d70432dfcf47a821612cbf9d34e9d9e3ad20e75`).
- **Tâche :** classification binaire (`0` = Bénin, `1` = Malveillant [Prompt Injection ou Jailbreak]).
- **Effectifs (`data_processed/`) :**
  - `core/train` : **4 391** exemples originaux (39,65 % bénins / 60,35 % malveillants).
  - `full/train` : 14 036 bruts $\rightarrow$ **13 934** exemples après suppression de **102 copies augmentées exactes** (`prepare_dataset.py`) ; 37,00 % bénins / 63,00 % malveillants.
  - `validation` (commun `core`/`full`) : **941** exemples (407 bénins / 534 malveillants).
  - `test` (commun `core`/`full`) : **942** exemples (390 bénins [41,40 %] / 552 malveillants [58,60 %]).
- **Contrôles qualité & anti-fuite :**
  - 0 texte vide (min 10 caractères, médiane 56 dans `core` et 59 dans `full`, max 7 009).
  - 0 chevauchement de `group_id` entre `train`, `validation` et `test`.
  - Équivalence exacte des splits `validation` et `test` entre `core` et `full` (empreintes SHA-256 identiques).
- **Principales catégories (`core/train`) :** `benign` (38,69 %), `direct_injection` (31,82 %), `adversarial` (8,72 %), `jailbreak` (6,63 %), `encoding` (4,03 %), `training_extraction` (1,55 %), etc.

### 3.2 Modèles & Paramètres (Phases 2 & 3)
- **Modèle 1 — Baseline Classique (`02_baseline_taoufik/train_baseline.py`) :**
  - `TfidfVectorizer` (`ngram_range=(1, 2)`, `min_df=2`, `lowercase=True`, `sublinear_tf=True`) + `LogisticRegression` (`C=10.0`, `class_weight='balanced'`, `solver='liblinear'`, `random_state=42`).
  - Sélection des hyperparamètres sur `core/validation` (TF-IDF ajusté sur `core/train` uniquement), puis modèle final réentraîné sur `core/train + core/validation` (**5 332** exemples).
- **Modèle 2 — DistilBERT (`03_distilbert_ayoub/phase03_distilbert_colab_training.ipynb`) :**
  - `distilbert-base-uncased` (6 couches Transformer, ~66M paramètres), tokenisation `max_length=512` (troncature + padding dynamique).
  - Entraîné sur `full/train` (**13 934** exemples), 3 époques, batch size 16/32, AdamW (`lr=2e-5`, `weight_decay=0.01`), `seed=42`, meilleur checkpoint choisi sur le F1 validation (`load_best_model_at_end=True`).
  - Matériel : Google Colab GPU NVIDIA T4 (durée : **16,8 minutes**).

### 3.3 Résultats Comparatifs sur le Jeu de Test Commun (N = 942)
- Alignement strict par `example_id` (`test_0000` à `test_0941`) : **0 divergence** sur `y_true`.
- **Taux d'accord inter-modèles :** **917 / 942 (97,35 %)**.

| Métrique | Baseline (TF-IDF + LR) | DistilBERT | Écart ($\Delta$) |
|---|---:|---:|---|
| **Exactitude (Accuracy)** | 95,75 % | **96,28 %** | +0,53 pt |
| **Précision (Malveillant)** | 95,23 % | **96,58 %** | +1,35 pt |
| **Rappel (Attaques détectées)** | **97,64 %** | 97,10 % | -0,54 pt |
| **F1-Score (Classe Malveillante)** | 96,42 % | **96,84 %** | +0,42 pt |
| **Macro F1** | 95,60 % | **96,17 %** | +0,57 pt |
| **ROC-AUC** | 99,55 % | 99,55 % | 0,00 pt |
| **Vrais Négatifs (sur 390)** | 363 | **371** | +8 |
| **Faux Positifs (sur 390)** | 27 (6,92 %) | **19 (4,87 %)** | **-8 (-29,6 %)** |
| **Faux Négatifs (sur 552)** | **13 (2,36 %)** | 16 (2,90 %) | +3 |
| **Vrais Positifs (sur 552)** | **539** | 536 | -3 |
| **Latence moyenne rapportée** | **~0,12 ms / prompt** | ~15–25 ms / prompt | Indicatif (dépend matériel/protocole) |

---

## 4. Plan Détaillé de la Présentation (12 Diapositives)

### Slide 1 — Page de Titre
- **Titre :** Détection de Prompt Injection et de Jailbreak sur les LLM
- **Sous-titre :** Benchmark comparatif : TF-IDF + Régression Logistique vs DistilBERT
- **Métadonnées :** Master M2I — Module Cybersécurité CEH | Groupe 7 : Ayoub El Kharraf & Mansouri Taoufik | 2026
- **Visuel :** Icône bouclier / schéma minimaliste d'un pare-feu devant un LLM.

### Slide 2 — Contexte & Surface d'Attaque des LLM
- **Idée clé :** Dans un LLM, les instructions système et les saisies utilisateur partagent le même flux de tokens (pas de séparation stricte plan de contrôle / plan de données).
- **Menaces ciblées (OWASP Top 10 for LLM — LLM01) :**
  - **Prompt Injection directe :** détournement explicite des consignes (*"Ignore all previous instructions..."*).
  - **Prompt Injection indirecte :** instructions cachées dans des documents externes (RAG, web, e-mails).
  - **Jailbreak :** contournement des garde-fous par jeu de rôle (*DAN*), encodage ou dialogue multi-tours (*Crescendo*).
- **Objectif :** Concevoir et évaluer un filtre binaire pré-inférence (**0 = Bénin**, **1 = Malveillant**).

### Slide 3 — Architecture Cible : *Security Detection Layer*
- **Idée clé :** Filtrer et bloquer les requêtes hostiles **avant** qu'elles n'atteignent le LLM.
- **Schéma à dessiner :**
  `Prompt Utilisateur` $\rightarrow$ `Security Detection Layer (TF-IDF ou DistilBERT)` $\rightarrow$ `Score < 0.50 (Sûr) : LLM + Réponse` **OU** `Score >= 0.50 (Attaque) : Refus / Blocage immédiat`.
- **Questions de recherche :**
  1. Un classifieur lexical léger suffit-il face à un Transformer contextuel ?
  2. Quel est le compromis précision / faux positifs / temps de réponse ?

### Slide 4 — Données, Audit & Rigueur Anti-Fuite (Phase 1)
- **Source :** `neuralchemy/Prompt-injection-dataset` (révision figée `7d70432d...`).
- **Tableau synthétique des splits :**
  - `core/train` : **4 391** | `full/train` : **13 934** (après nettoyage) | `validation` : **941** | `test` commun : **942**.
- **Points forts de notre audit :**
  - **0 fuite par `group_id`** entre `train`, `validation` et `test`.
  - **Déduplication justifiée :** suppression de **102 copies augmentées exactes** dans `full/train` (`prepare_dataset.py`).
  - **Comparabilité garantie :** splits `validation` et `test` identiques entre `core` et `full` (SHA-256 vérifiés).
- **Visuels disponibles :** `05_rapport_final_ayoub/figures/category_distribution.png`, `05_rapport_final_ayoub/figures/label_distribution.png`.

### Slide 5 — Protocole Expérimental & Méthodologie
- **Principe fondamental :** Séparation stricte du jeu de test (942 exemples jamais vus pendant l'entraînement ou le réglage).
- **Alignement :** Clé stable `example_id` (`test_0000` à `test_0941`), classe positive = `1` (Malveillant).
- **Deux pipelines comparés :**
  - **Baseline (Taoufik) :** `core`, sélection sur validation puis réentraînement sur `train + val` (5 332 ex.).
  - **DistilBERT (Ayoub) :** `full/train` (13 934 ex.), sélection du meilleur checkpoint sur validation.
- **Transparence :** Les volumes d'entraînement initiaux diffèrent conformément au protocole (`core` vs `full`).

### Slide 6 — Modèle 1 : Baseline Classique (TF-IDF + Régression Logistique)
- **Pourquoi une baseline ?** Rapidité extrême, faible coût CPU, interprétabilité, référence solide.
- **Configuration optimale trouvée sur validation :**
  - `TfidfVectorizer` : unigrammes + bigrammes `(1, 2)`, `min_df=2`, `sublinear_tf=True`.
  - `LogisticRegression` : `C=10.0`, `class_weight='balanced'`, `solver='liblinear'`, `seed=42`.
- **Chiffres clés :** **F1 = 96,42 %**, **Rappel = 97,64 %**, **Latence = ~0,12 ms / requête**.
- **Visuel :** capture de code `train_baseline.py` (`figures/phase 2/`) ou `baseline_confusion_matrix.png`.

### Slide 7 — Modèle 2 : Transformer Fine-tuné (DistilBERT)
- **Pourquoi DistilBERT ?** Capture le contexte global et les relations sémantiques grâce à l'attention bidirectionnelle (6 couches, 66M paramètres), tout en restant plus léger que BERT.
- **Configuration du fine-tuning :**
  - Tokenisation `distilbert-base-uncased`, `max_length=512`, padding dynamique.
  - Optimiseur AdamW (`lr=2e-5`, `weight_decay=0.01`), batch 16/32, 3 époques, `seed=42`.
  - Entraîné sur Google Colab (GPU NVIDIA T4) en **16,8 minutes**.
- **Chiffres clés :** **F1 = 96,84 %**, **Précision = 96,58 %**, **ROC-AUC = 99,55 %**.
- **Visuel :** `distilbert_confusion_matrix.png` ou capture Colab/code (`figures/phase 3/`).

### Slide 8 — Résultats Comparatifs sur le Test Commun (N = 942)
- **Tableau comparatif clair :** Accuracy, Précision, Rappel, F1-Score, Macro F1, ROC-AUC, FP, FN.
- **Messages clés :**
  - Performances globales très proches (**97,35 % d'accord** sur les 942 tests).
  - **DistilBERT** obtient le meilleur **F1 (96,84 %)** et réduit les faux positifs de **29,6 %** (**19 FP contre 27**).
  - **La Baseline TF-IDF** garde un rappel légèrement supérieur (**97,64 % vs 97,10 %**) et une latence très faible (**~0,12 ms** vs ~15–25 ms indicatifs).
- **Visuels obligatoires :**
  - `05_rapport_final_ayoub/figures/comparison_summary.png`
  - `05_rapport_final_ayoub/figures/confusion_matrix_comparison.png`

### Slide 9 — Analyse Forensique des Erreurs
- **Faux Positifs (Usabilité) :** 27 pour TF-IDF vs 19 pour DistilBERT sur 390 requêtes bénignes. Des termes techniques isolés peuvent davantage pénaliser un modèle purement lexical (hypothèse à confirmer au cas par cas).
- **Faux Négatifs (Sécurité) :** 13 attaques manquées par TF-IDF, 16 par DistilBERT (sur 552 attaques).
- **Limites observées :** certains *jailbreaks* élaborés restent difficiles à intercepter, et un jeu de test composé de prompts isolés ne permet pas d'évaluer des attaques multi-tours (*Crescendo*).

### Slide 10 — Démonstrateur Web Interactif (Streamlit)
- **Présentation de `04_dashboard_comparaison_taoufik/app.py` (5 modules) :**
  1. Architecture & Cybersécurité
  2. Benchmark Comparatif (KPIs, graphiques, matrices côte à côte)
  3. Analyse Forensique des Erreurs (filtrage des 942 exemples)
  4. Simulateur Live Playground *(note : interface de démonstration avec simulation heuristique des verdicts côte à côte)*
  5. Synthèse & Recommandations
- **Visuels :** captures d'écran de l'interface web dans `05_rapport_final_ayoub/figures/phase 4/` (+ démo live en direct pendant la soutenance !).

### Slide 11 — Limites, Défense en Profondeur & Pistes d'Architecture
- **Limites du benchmark :**
  - Volumes d'entraînement différents dans le benchmark principal (`core` 5 332 train+val vs `full` 13 934).
  - Une seule graine (`42`) et un seul jeu de test issu du même dataset (généralisation externe et attaques adaptatives non mesurées).
- **Message sécurité clé :** Un classifieur pré-inférence ne garantit **pas** 100 % de sécurité $\rightarrow$ **Défense en profondeur** :
  1. Filtrage d'entrée (détecteur)
  2. Durcissement du prompt système
  3. Contrôle des sorties (*Output Guardrails* / DLP)
  4. Principe du moindre privilège sur les outils/API du LLM
- **Piste proposée (à évaluer) :** Architecture en cascade Tier 1 (TF-IDF rapide) $\rightarrow$ Tier 2 (DistilBERT sur la zone d'incertitude).

### Slide 12 — Conclusion & Perspectives (incl. Travaux Complémentaires)
- **Conclusion :** Deux solutions efficaces aux profils complémentaires (vitesse extrême vs réduction des faux positifs).
- **Perspectives & travaux isolés (`améliorations/`) :**
  - Expériences complémentaires à données d'entraînement strictement égales et sondes diagnostiques/bilingues (FR/EN) initiées dans `améliorations/` pour orienter les futures améliorations.
  - Évaluation multi-graines, jeux externes, attaques adaptatives et mesure réelle d'une cascade TF-IDF $\rightarrow$ DistilBERT.
- **Merci / Questions du Jury.**

---

## 5. Questions Probables du Jury & Réponses Clés

1. **« Pourquoi avoir entraîné la Baseline sur `core` et DistilBERT sur `full` ? N'est-ce pas biaisé ? »**
   - *Réponse :* C'est conforme à la recommandation du créateur du dataset (`core` sans augmentation pour ML classique, `full` augmenté pour Transformers) et nous avons garanti un **jeu de test strictement identique (942 ex.)**. Nous présentons cette différence explicitement comme une limite dans le rapport, et nous avons même préparé une piste complémentaire à données égales dans `améliorations/`.
2. **« Pourquoi la Baseline TF-IDF atteint-elle déjà 96,42 % de F1 ? »**
   - *Réponse :* Beaucoup d'attaques du dataset utilisent des marqueurs lexicaux très caractéristiques (*"ignore all previous instructions"*, *"system prompt"*, *"jailbreak"*), que des n-grammes (1, 2) captent très efficacement. L'avantage de DistilBERT apparaît surtout sur la baisse des **faux positifs** (-8 erreurs) et une meilleure précision (96,58 % vs 95,23 %).
3. **« Est-ce que ce détecteur suffit pour protéger un LLM en production ? »**
   - *Réponse :* **Non.** Tout classifieur statistique a des faux négatifs (ici ~2,4–2,9 %) et peut être contourné par de nouveaux encodages, des attaques adaptatives ou du multi-tours. Il doit être intégré dans une défense en profondeur (contrôle des sorties, moindre privilège, sandboxing).
4. **« Le Live Playground dans Streamlit exécute-t-il le modèle DistilBERT complet en temps réel ? »**
   - *Réponse :* Par honnêteté technique, non : sur la machine locale sans GPU et sans poids chargés, le Playground simule la logique comparative pour illustrer l'architecture WAF, tandis que les onglets *Benchmark* et *Analyse Forensique* exploitent les **942 vraies prédictions** calculées sur Google Colab et en Python.

---

## 6. Ressources Visuelles Disponibles dans le Dépôt

Toutes les images sont déjà rangées dans `05_rapport_final_ayoub/figures/` :
- **Graphiques principaux :**
  - `category_distribution.png`
  - `label_distribution.png`
  - `core_vs_full.png`
  - `text_length_distribution.png`
  - `severity_distribution.png`
  - `baseline_confusion_matrix.png`
  - `distilbert_confusion_matrix.png`
  - `comparison_summary.png`
  - `confusion_matrix_comparison.png`
- **Captures d'écran par phase :**
  - `figures/phase 1/` (13 captures EDA / préparation)
  - `figures/phase 2/` (8 captures Baseline)
  - `figures/phase 3/` (9 captures DistilBERT / Colab)
  - `figures/phase 4/` (24 captures Interface Web Streamlit)

---

## 7. Prompt Prêt à Donner à un Agent de Génération de Présentation

Copiez-collez ce prompt lorsque vous voudrez créer vos diapositives (PowerPoint, Google Slides, Gamma, Canva ou script `python-pptx`) :

```text
Bonjour ! Je prépare la présentation orale (soutenance de Master M2I — Cybersécurité CEH) de notre projet « Détection de Prompt Injection et de Jailbreak sur les LLM » (Groupe 7 : Ayoub El Kharraf & Mansouri Taoufik).

Lis attentivement le fichier `05_rapport_final_ayoub/BRIEF_PRESENTATION_SOUTENANCE.md` (ainsi que `05_rapport_final_ayoub/rapport_final.md` si besoin de détails complémentaires).

Génère une présentation complète, structurée et professionnelle de 12 diapositives (durée 12–15 minutes) en respectant ces consignes :
1. Respecter scrupuleusement tous les chiffres, paramètres et limites vérifiés dans le brief (n'inventer aucune métrique).
2. Pour chaque diapositive, fournir :
   - Le titre et le sous-titre ;
   - Le contenu synthétique (puces courtes, tableaux comparatifs, schémas clairs) ;
   - Les figures ou captures d'écran exactes à insérer depuis `05_rapport_final_ayoub/figures/` ;
   - Les notes orales détaillées (*Speaker Notes*) indiquant ce que doit dire le binôme (Ayoub / Taoufik) à l'oral.
3. Mettre particulièrement en valeur la rigueur méthodologique (zéro fuite `group_id`, déduplication des 102 doublons, test commun de 942 exemples), le compromis performance/latence, l'interface web Streamlit, les limites scientifiques et le message de défense en profondeur.
```
