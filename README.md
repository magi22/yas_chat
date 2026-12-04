# Assistant service clientèle — Yas Sénégal

Un assistant conversationnel qui répond aux questions des clients d'un opérateur télécom (forfaits, recharge, activation de SIM, agences), uniquement à partir d'une base de connaissances vérifiable.

> Projet réalisé autour du service clientèle de Yas Sénégal. Ce n'est pas un produit officiel de l'opérateur.

![Interface de l'assistant](docs/interface.png)

Démo : [yas-chat.streamlit.app](https://yas-chat.streamlit.app/) (hébergée sur Streamlit Community Cloud ; si l'application est en veille, un bouton permet de la réveiller).

## Ce que fait l'assistant

- Répond en français, en quatre phrases au plus, sur les forfaits, la recharge, l'activation de SIM et les démarches courantes.
- Ne répond qu'à partir des informations retrouvées dans la base : le modèle a pour consigne de ne rien inventer et de ne pas citer d'autres opérateurs.
- Renvoie vers le 1212 (service client) quand le contexte ne suffit pas, et propose de reformuler quand aucune information n'est trouvée.
- Propose quatre questions d'exemple cliquables, garde l'historique de la conversation et permet de la réinitialiser.
- Se lance avec une base SQLite recréée automatiquement à partir de fichiers CSV.

## Comment ça marche

1. **Documents** : deux fichiers CSV, `data/faq.csv` (12 questions-réponses) et `data/offres.csv` (10 forfaits avec prix, validité, description et code d'activation).
2. **Index** : au premier démarrage, `init_db.py` les charge dans une base SQLite (`yas.db`), une table par fichier.
3. **Question** : la question est découpée en mots-clés (les mots vides sont ignorés). Si elle parle de forfaits ou de prix, la table des offres est interrogée en premier ; sinon, ou en l'absence de résultat, on cherche dans la FAQ par correspondance de mots-clés (requêtes SQL `LIKE`). Il n'y a pas de recherche vectorielle.
4. **Réponse** : les lignes retrouvées forment un court contexte, injecté dans un prompt avec la question. La chaîne LangChain appelle le modèle `llama-3.1-8b-instant` via l'API Groq (température 0,2) et affiche la réponse dans Streamlit.

## Outils

- Python 3.11
- [Streamlit](https://streamlit.io) : interface de discussion
- [LangChain](https://python.langchain.com) (`langchain-core`, `langchain-groq`) : prompt et chaîne d'appel au modèle
- [Groq](https://groq.com), modèle `llama-3.1-8b-instant` : génération de la réponse
- SQLite et pandas : base de connaissances

## Lancer le projet

```bash
git clone https://github.com/magi22/yas_chat.git
cd yas_chat
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Une clé d'API Groq est nécessaire pour obtenir des réponses. Elle se fournit dans une variable nommée `GROQ_API_KEY`, soit dans la variable d'environnement du même nom, soit dans le fichier `.streamlit/secrets.toml` (ce fichier est ignoré par git ; `.streamlit/secrets.toml.example` sert de modèle de format). Ne la publiez jamais dans le dépôt.

La base `yas.db` est créée automatiquement au premier lancement ; `python init_db.py` permet de la régénérer à la main. L'interface s'ouvre sur `http://localhost:8501`.

## Structure

```
app.py              interface Streamlit (historique, exemples, réinitialisation)
init_db.py          création de la base SQLite depuis les CSV
requirements.txt    dépendances Python
data/
  faq.csv           questions fréquentes
  offres.csv        forfaits
src/
  config.py         clé, modèle et chemin de la base
  prompts.py        consigne donnée au modèle
  database.py       recherche par mots-clés dans SQLite
  chains.py         choix du contexte et chaîne LangChain
.streamlit/         thème et modèle de secrets
.devcontainer/      configuration de conteneur de développement
```

<details>
<summary>English</summary>

**Customer-service assistant for a Senegalese telecom operator** (a project built around Yas Sénégal's customer service, not an official product). A Streamlit chat answers questions about data plans, top-ups, SIM activation and agencies, strictly from a small knowledge base.

How it works: two CSV files (12 FAQ entries, 10 plans) are loaded into SQLite; the question is reduced to keywords and matched with SQL `LIKE` queries (plans first for price/plan questions, then the FAQ; no vector search); the retrieved rows are injected into a prompt and a LangChain chain calls `llama-3.1-8b-instant` through the Groq API. The model is told to answer only from the context, in four sentences at most, and to point to the 1212 helpline otherwise.

Stack: Python 3.11, Streamlit, LangChain, Groq, SQLite, pandas.

Run: `pip install -r requirements.txt`, provide a Groq API key as `GROQ_API_KEY` (environment variable or `.streamlit/secrets.toml`), then `streamlit run app.py`.

</details>

---

Projet de Mario-Giovani ADUAYI-AKUE (Phlorisse) — [GitHub](https://github.com/magi22) · [LinkedIn](https://www.linkedin.com/in/phlorisse)
