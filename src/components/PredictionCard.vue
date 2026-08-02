<script setup>
import { ref, onMounted, onUnmounted } from 'vue' 
import * as tf from '@tensorflow/tfjs'

let donnees= ref("");
let historique = ref([]);

const epochActuelle = ref(0)
const nombreEpochs = 100
const perte = ref(0)

function chargerDonnees() {
    console.log("donnee en cours de chargement...") ;
    donnees.value  = "Chargement des donnees..." ;
     chargePrix();
}

function effacerDonnees() {
  historique.value = []

  console.log('Historique effacé :', historique.value)

  donnees.value = 'Données effacées'
}


async function recupDonneesCrpyto(time) {
    const url = `https://data-api.binance.vision/api/v3/klines?symbol=BTCEUR&interval=1d&limit=${time}`;
    
    try{
        const response = await fetch(url) ;
        if (!response.ok) {
            throw new Error(`Erreur HTTP : ${response.status}`);
        }
        const data =await response.json() ;
      //  console.log(data);
       return  data.map((bougie) => {
    return [
        Number(bougie[1]),
        Number(bougie[2]),
        Number(bougie[3]),
        Number(bougie[4]) ,
        Number(bougie[5])
    ]
});

    }
    catch(error) {
        console.error('Erreur Recuperation prix') ;
    return null ;
  }
}
async function chargePrix() {
  historique.value = await recupDonneesCrpyto(12)

  if (!historique.value) {
    console.log('Erreur récupération des données')
    donnees.value = 'Erreur récupération des données'
    historique.value = []
    return
  }

  console.log(historique.value)
  donnees.value = 'Données chargées'
}

async function lancerPrediction() {
  // Vérifier que les données Binance sont chargées
  if (
    !Array.isArray(historique.value) ||
    historique.value.length < 3
  ) {
    donnees.value = 'Charge les données avant la prédiction'
    return
  }

  donnees.value = 'Préparation de la prédiction...'
  epochActuelle.value = 0
  perte.value = 0

  // Récupérer seulement les prix de fermeture
  const fermetures = historique.value.map((bougie) => {
    return bougie[3]
  })

  // Trouver le prix minimum et maximum
  const prixMinimum = Math.min(...fermetures)
  const prixMaximum = Math.max(...fermetures)
  const difference = prixMaximum - prixMinimum

  if (difference === 0) {
    donnees.value = 'Prédiction impossible : prix identiques'
    return
  }

  // Préparation des entrées :
  // jour 1 pour prédire jour 2
  // jour 2 pour prédire jour 3
  const entrees = fermetures.slice(0, -1).map((prix) => {
    const prixNormalise =
      (prix - prixMinimum) / difference

    return [prixNormalise]
  })

  // Résultats attendus par le modèle
  const resultats = fermetures.slice(1).map((prix) => {
    const prixNormalise =
      (prix - prixMinimum) / difference

    return [prixNormalise]
  })

  // Transformation en tenseurs TensorFlow
  const tenseurEntrees = tf.tensor2d(entrees)
  const tenseurResultats = tf.tensor2d(resultats)

  // Création du modèle
  const modele = tf.sequential()

  modele.add(
    tf.layers.dense({
      units: 8,
      inputShape: [1],
      activation: 'relu'
    })
  )

  modele.add(
    tf.layers.dense({
      units: 1
    })
  )

  // Configuration du modèle
  modele.compile({
    optimizer: tf.train.adam(0.01),
    loss: 'meanSquaredError'
  })

  try {
    // Entraînement du modèle
    await modele.fit(tenseurEntrees, tenseurResultats, {
      epochs: nombreEpochs,
      verbose: 0,

      callbacks: {
        onEpochEnd: async (epoch, logs) => {
          epochActuelle.value = epoch + 1
          perte.value = logs.loss

          donnees.value =
            `Entraînement : epoch ${epoch + 1}/${nombreEpochs}`

          console.log(
            `Epoch ${epoch + 1}/${nombreEpochs}`,
            `Perte : ${logs.loss}`
          )

          // Permet à Vue de mettre l'affichage à jour
          await tf.nextFrame()
        }
      }
    })

    // Récupérer le dernier prix connu
    const dernierPrix =
      fermetures[fermetures.length - 1]

    // Normaliser le dernier prix
    const dernierPrixNormalise =
      (dernierPrix - prixMinimum) / difference

    // Créer le tenseur utilisé pour la prédiction
    const entreePrediction = tf.tensor2d([
      [dernierPrixNormalise]
    ])

    // Effectuer la prédiction
    const resultatPrediction =
      modele.predict(entreePrediction)

    // Récupérer la valeur prédite
    const valeurs = await resultatPrediction.data()
    const valeurNormalisee = valeurs[0]

    // Transformer la valeur normalisée en prix réel
    const prixPredit =
      valeurNormalisee * difference + prixMinimum

    donnees.value =
      `Prochaine clôture estimée : ${prixPredit.toLocaleString(
        'fr-FR',
        {
          style: 'currency',
          currency: 'EUR'
        }
      )}`

    console.log('Dernier prix connu :', dernierPrix)
    console.log('Prix prédit :', prixPredit)

    // Nettoyage des tenseurs de prédiction
    entreePrediction.dispose()
    resultatPrediction.dispose()
  } catch (error) {
    console.error('Erreur TensorFlow :', error)

    donnees.value =
      'Erreur pendant la prédiction'
  } finally {
    // Nettoyage de la mémoire
    tenseurEntrees.dispose()
    tenseurResultats.dispose()
    modele.dispose()
  }
}
function prediction(){
    lancerPrediction() ;
    console.log('prediction')
    //donnees.value('prediction en cours..');
}

</script>

<template>
  <section class="prediction-card">

            <div class="section-title">
                <div>
                    <p class="eyebrow">Intelligence artificielle</p>
                    <h2>Prédiction du marché</h2>
                </div>

                <span class="ai-badge">
                    IA expérimentale
                </span>
            </div>


            <div class="prediction-options">

                <button
                    type="button"
                    class="prediction-button active"
                    data-duration="1h"
                >
                    <span>1 heure</span>
                    <small>Court terme</small>
                </button>

                <button
                    type="button"
                    class="prediction-button"
                    data-duration="24h"
                >
                    <span>24 heures</span>
                    <small>Journalier</small>
                </button>

                <button
                    type="button"
                    class="prediction-button"
                    data-duration="7d"
                >
                    <span>7 jours</span>
                    <small>Hebdomadaire</small>
                </button>

            </div>

            <button type="button" id="charger-donnees" @click="chargerDonnees">
                <span>✦</span>
                Charger les données 
            </button>
            
            <button type="button"  @click="effacerDonnees">
                <span>✦</span>
                effacer les données 
            </button>

             <p class="prediction-result-label" id="prediction-result">
                {{ donnees }}
                </p>

            <button type="button" @click="prediction" class="main-button">
                <span>✦</span>
                Lancer la prédiction
            </button>


            <div id="prediction-result" class="prediction-result">

               

                <p v-if="epochActuelle > 0" class="prediction-placeholder">
                    Epoch : {{ epochActuelle }} / {{ nombreEpochs }}
                </p>

                <p v-if="epochActuelle > 0" class="prediction-placeholder">
                    Perte : {{ perte.toFixed(6) }}
                </p>

                <p class="prediction-placeholder">
                     {{ donnees }}
                </p>


            </div>

        </section>
</template>

<style scoped>
/* ================================
   CARTE DE PRÉDICTION
================================ */

.prediction-card {
  width: min(100%, 680px);
  margin: 28px auto 0;
  padding: 28px;

  text-align: left;

  background: rgba(42, 59, 91, 0.78);

  border: 1px solid rgba(123, 153, 208, 0.45);
  border-radius: 18px;

  box-shadow:
    0 18px 40px rgba(0, 0, 0, 0.25),
    inset 0 1px 0 rgba(255, 255, 255, 0.05);
}

/* ================================
   TITRE DE LA PRÉDICTION
================================ */

.section-title {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 20px;

  margin-bottom: 24px;
}

.eyebrow {
  margin: 0 0 6px;

  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1.2px;

  color: #7ea4ff;
}

.section-title h2 {
  margin: 0;

  font-size: 26px;
  color: #f4f7ff;
}

/* ================================
   BADGE IA
================================ */

.ai-badge {
  padding: 8px 12px;

  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;

  color: #8cabff;
  background: rgba(92, 134, 255, 0.12);

  border: 1px solid rgba(92, 134, 255, 0.35);
  border-radius: 999px;
}

/* ================================
   CHOIX DE LA PÉRIODE
================================ */

.prediction-options {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;

  margin-bottom: 20px;
}

/*
  Ces règles remplacent le style global de button
  défini dans base.css.
*/

.prediction-button {
  width: 100%;
  min-height: 82px;
  margin: 0;
  padding: 15px;

  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 5px;

  text-align: left;

  color: #f4f7ff;
  background: #162238;

  border: 1px solid #62759b;
  border-radius: 11px;

  box-shadow: none;

  cursor: pointer;

  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    background-color 0.2s ease,
    box-shadow 0.2s ease;
}

.prediction-button:hover {
  color: #ffffff;
  background: #1d2c47;

  border-color: #8ba0cb;

  transform: translateY(-2px);

  box-shadow: 0 8px 18px rgba(0, 0, 0, 0.2);
}

.prediction-button:active {
  transform: translateY(0);
}

.prediction-button span {
  font-size: 16px;
  font-weight: 700;
}

.prediction-button small {
  font-size: 12px;
  color: #aeb8ce;
}

/* Bouton de période sélectionné */

.prediction-button.active {
  color: #0b1720;
  background: #51e6ad;

  border-color: #51e6ad;

  box-shadow: 0 8px 20px rgba(81, 230, 173, 0.2);
}

.prediction-button.active:hover {
  color: #0b1720;
  background: #79f1c5;

  border-color: #79f1c5;
}

.prediction-button.active small {
  color: #19352c;
}

/* ================================
   BOUTON LANCER LA PRÉDICTION
================================ */

.main-button {
  width: 100%;
  min-height: 54px;
  margin: 0;
  padding: 14px 22px;

  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;

  font-size: 16px;
  font-weight: 700;

  color: #0b1720;
  background: #51e6ad;

  border: none;
  border-radius: 11px;

  cursor: pointer;

  box-shadow: 0 8px 20px rgba(81, 230, 173, 0.2);

  transition:
    transform 0.2s ease,
    background-color 0.2s ease,
    box-shadow 0.2s ease;
}

.main-button:hover {
  color: #0b1720;
  background: #79f1c5;

  transform: translateY(-2px);

  box-shadow: 0 12px 25px rgba(81, 230, 173, 0.3);
}

.main-button:active {
  transform: translateY(0);
}

/* ================================
   RÉSULTAT DE LA PRÉDICTION
================================ */

.prediction-result {
  margin-top: 20px;
  padding: 20px;

  text-align: center;

  background: #172238;

  border: 1px dashed rgba(127, 155, 205, 0.55);
  border-radius: 13px;
}

.prediction-result-label {
  margin: 0 0 9px;

  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;

  color: #51e6ad;
}

.prediction-placeholder {
  margin: 0;

  font-size: 15px;
  line-height: 1.6;

  color: #c4cce0;
}

/* ================================
   VERSION MOBILE
================================ */

@media (max-width: 600px) {
  .prediction-card {
    width: 100%;
    margin-top: 20px;
    padding: 18px 14px;

    border-radius: 15px;
  }

  .section-title {
    flex-direction: column;
    gap: 12px;
  }

  .section-title h2 {
    font-size: 22px;
  }

  .prediction-options {
    grid-template-columns: 1fr;
  }

  .prediction-button {
    min-height: 72px;
  }

  .main-button {
    width: 100%;
    margin: 0;
  }

  .prediction-result {
    padding: 17px 13px;
  }
}
</style>