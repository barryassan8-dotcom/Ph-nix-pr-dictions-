# Ph-nix-pr-dictions-
app.py
import streamlit as st
import requests
import pandas as pd

# Configuration visuelle de la page (Mode Mobile par défaut)
st.set_page_config(
    page_title="Phoenix Predictor",
    page_icon="⚽",
    layout="centered"
)

# Rentre ta clé API directement ici
API_KEY = "VOTRE_CLE_API_ICI" 
BASE_URL = "https://api.football-data.org/v4"
HEADERS = {"X-Auth-Token": API_KEY}

# --- LOGIQUE ALGORITHMIQUE ---
def obtenir_stats_equipe(team_id):
    url = f"{BASE_URL}/teams/{team_id}/matches?status=FINISHED&limit=5"
    try:
        response = requests.get(url, headers=HEADERS)
        if response.status_code == 200:
            matches = response.json().get("matches", [])
            buts_marques = 0
            buts_encaisses = 0
            for m in matches:
                if m['homeTeam']['id'] == team_id:
                    buts_marques += m['score']['fullTime']['home']
                    buts_encaisses += m['score']['fullTime']['away']
                else:
                    buts_marques += m['score']['fullTime']['away']
                    buts_encaisses += m['score']['fullTime']['home']
            nb_matches = len(matches) if len(matches) > 0 else 1
            return {"attaque": buts_marques / nb_matches, "defense": buts_encaisses / nb_matches}
    except:
        pass
    return {"attaque": 1.2, "defense": 1.2}

def generer_prediction(home_team, away_team, home_stats, away_stats):
    force_domicile = home_stats['attaque'] * away_stats['defense'] * 1.10
    force_exterieur = away_stats['attaque'] * home_stats['defense']
    difference = force_domicile - force_exterieur
    total_estime = force_domicile + force_exterieur
    
    if difference > 0.6:
        resultat, confiance, conseil = f"Victoire de {home_team}", min(int(60 + (difference * 15)), 95), "1"
    elif difference < -0.6:
        resultat, confiance, conseil = f"Victoire de {away_team}", min(int(60 + (abs(difference) * 15)), 95), "2"
    else:
        resultat, confiance, conseil = "Match Équilibré", 52, "1X" if difference >= 0 else "X2"

    conseil_buts = "Plus de 1,5 buts" if total_estime > 2.5 else "Moins de 3,5 buts"
    return {"pronostic": resultat, "confiance": f"{confiance}%", "buts": conseil_buts, "coupon": conseil}

# --- INTERFACE DE L'APPLICATION ---
st.title("⚽ Phoenix Predictor")
st.subheader("Pronostics Football Automatisés")
st.write("L'algorithme analyse la forme récente des équipes et génère les meilleurs choix de coupons.")

# Bouton de mise à jour
if st.button("🔄 Actualiser les matchs du jour", type="primary"):
    with st.spinner("Analyse des statistiques en cours..."):
        url = f"{BASE_URL}/matches"
        response = requests.get(url, headers=HEADERS)
        
        if response.status_code == 200:
            matchs = response.json().get("matches", [])
            
            if not matchs:
                st.info("Aucun match majeur de prévu aujourd'hui.")
            else:
                # On traite les 5 premiers matchs disponibles
                for m in matchs[:5]:
                    home_name = m['homeTeam']['name']
                    away_name = m['awayTeam']['name']
                    
                    st.markdown(f"### 🏟️ {home_name} vs {away_name}")
                    
                    # Récupération automatique des données
                    home_stats = obtenir_stats_equipe(m['homeTeam']['id'])
                    away_stats = obtenir_stats_equipe(m['awayTeam']['id'])
                    
                    # Calcul
                    pred = generer_prediction(home_name, away_name, home_stats, away_stats)
                    
                    # Affichage des résultats sous forme de cartes d'analyse
                    col1, col2 = st.columns(2)
                    with col1:
                        st.metric(label="Pronostic Principal", value=pred['pronostic'])
                        st.metric(label="Indice de Confiance", value=pred['confiance'])
                    with col2:
                        st.metric(label="Option Alternative", value=pred['buts'])
                        st.green(f"💡 Conseil de mise : {pred['coupon']}")
                    st.markdown("---")
        else:
            st.error("Erreur de connexion à l'API. Vérifie ta clé dans le code.")
