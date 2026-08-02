<script setup>
import { ref, onMounted, onUnmounted } from 'vue' 
import PredictionCard from './components/PredictionCard.vue' 


let intervalPrix ;

const cryptoSelect = ref('BTCEUR') ;

const message = ref('Mon premier projet vue.js');
const prixCrypto = ref('chargement...') ;

function changerMessage() {
  message.value = 'le bouton fonctionne' ;
}


    function afficherCryptoSelectionnee() {
   console.log(cryptoSelect.value);
   prixCrypto.value = 'chargement...' ;
   changerPrix() ;
    }

async function  prixBtc(cryptoSelect) {
  console.log(cryptoSelect.value);
  const valeur = cryptoSelect.value ;
  const url = `https://api.binance.com/api/v3/ticker/24hr?symbol=${valeur}` ;

  try {
    const response = await fetch(url) ;

     if (!response.ok) {
            throw new Error(`Erreur HTTP : ${response.status}`);
        }

    const data = await response.json();
    //console.log(Number(data.lastPrice)) ;
    const recurerationdonnées = data;
    //console.log(recurerationdonnées) ;
    const prixRecupere = Number(data.lastPrice) ;
    //console.log(prixRecupere) ;
    return prixRecupere ;
  }
  catch(error){
    console.error('Erreur Recuperation prix') ;
    return null
  }
}
async function changerPrix() {
  const prix = await prixBtc(cryptoSelect)

  if (prix !== null) {
    prixCrypto.value = prix.toLocaleString('fr-FR', {
      style: 'currency',
      currency: 'EUR',
      minimumFractionDigits: 2,
      maximumFractionDigits: 2,
    })
  } else {
    prixCrypto.value = 'Prix indisponible'
  }
}
onMounted(()=>{
  changerPrix() ;
   intervalPrix =  setInterval(() => {
    //console.log('on cherche un prix') ;
    changerPrix() ;
  }, 3000);
})

onUnmounted(()=> {
      clearInterval(intervalPrix);
    });

</script>

<template>
  <div class="container">
  <main>
    <h1>CryptoPredict</h1>
    <p> {{ message }}</p>

    <button @click="changerMessage">Changer le message</button>

    <div class="field">
                <label for="asset">
                    Actif
                </label>

               <select
                id="asset"
                v-model="cryptoSelect"
                @change="afficherCryptoSelectionnee"
>
                <option value="BTCEUR">
                Bitcoin — BTC/EUR
              </option>

              <option value="ETHEUR">
                Ethereum — ETH/EUR
              </option>

              <option value="SOLEUR">
                Solana — SOL/EUR
              </option>
              </select>
              <p>Prix {{ cryptoSelect }}</p>
              <p> {{ prixCrypto }}</p>
      </div>
      <PredictionCard></PredictionCard>

  </main>

  </div>
</template>
 <style>
</style>