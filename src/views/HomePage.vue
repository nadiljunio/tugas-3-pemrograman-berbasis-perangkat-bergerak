<template>
    <ion-page>
        <ion-header>
            <ion-toolbar>
                <ion-title> Crypto Price </ion-title>
            </ion-toolbar>
        </ion-header>
        <ion-content class="ion-padding">
            <ion-button expand = "block" @click="getData">
                Refresh
            </ion-button>
            <ion-card v-for="item in cryptos" :key="item.id">
                <ion-card-content>
                    <div style="display: flex; justify-content: space-between;">
                        <b>rank</b>
                        <span>{{ item.rank }}</span>
                    </div>
                    <div style="display: flex; justify-content: space-between;">
                        <b>USD</b>
                        <span>{{ item.name }}</span>
                    </div>
                    <div style="display: flex; justify-content: space-between;">
                        <b>rank</b>
                        <span>{{ item.symbol }}</span>
                        <span>{{ item.price_usd}}</span>
                    </div>
                </ion-card-content>
            </ion-card>
        </ion-content>
    </ion-page>
</template>
</template>

<script>
import axios from 'axios';
import {IonPage, IonHeader,IonToolbar, IonTitle,IonContent,IonButton,IonCard, IonCardContent } from '@ionic/vue';

export default {
name : "HomePage",
components : {IonPage, IonHeader,IonToolbar, IonTitle,IonContent,IonButton,IonCard, IonCardContent
},
data() {
    return {
        cryptos :[] //temoat menyimpan api
    }
},

mounted() {
    this.getData(); // otomatis ambil data saat halaman di buka
},

methods : {
    async getData() {
        try {
            const response = await axios.get("https://api.coinlore.net/api/tickers/")
            this.cryptos = response.data.datasasa;  //isinya
        }
        catch (error) {
            console.log("gagal mengambil data API: ", error);
        }
    }
}
}
</script>

<style>
    ion-card {
        background: #dec2c2;
    }
</style>