<script setup>
    import { ref, computed } from 'vue';

    const MiMetaAgua = ref(0);

    const TomoAgua = ref(0);

    const MenosAgua = () => {
        if (TomoAgua.value > 0) {
            TomoAgua.value--
        }
    }
</script>

<template>
    <section>
        <div class="title">
            <img src="/src/assets/dripicito.png" alt="Imagen de apoyo">
            <div class="text">
                <h1>¡Toma agüita!</h1>
                <h3>Como dicen los lolos</h3>
            </div>
        </div>
        
        <label>Escribe tu meta:</label>
        <input type="number" v-model.number="MiMetaAgua"/>
        <!--<button>¡A tomar agua!</button>-->
        <h2>Tu meta es: {{ MiMetaAgua }} / Ahora llevas: {{ TomoAgua }}</h2>
        <button @click="TomoAgua++" class="suma">Más Agua</button>
        <button @click="MenosAgua" class="resta">Menos Agua</button>
        <button @click="TomoAgua=0" class="reinicio">Volver a Cero</button>

        <p v-if="MiMetaAgua > TomoAgua" class="falta">Te falta por llegar</p>
        <p v-if="MiMetaAgua == TomoAgua && TomoAgua != 0" class="igual">¡Ya llegaste!</p>
        <p v-if="MiMetaAgua < TomoAgua" class="mas">¡Vaya! ¡Tenías sed!</p>
        <p v-if="MiMetaAgua == 0" class="cero">Ingresa tu meta</p>
    </section>
</template>

<style>
    section {
        width: 80%;
        margin: auto;
        padding: 2%;
        background-color:aqua;
        color: midnightblue;
        border: 2px solid midnightblue;
    }

    input {
        padding: 1%;
        border-radius: 50px;
        border: none;
        margin: 0 1%;
        font-size: 16px;
    }

    button {
        border-radius: 50px;
        margin: 0 1%;
        padding: 1%;
        font-weight: bold;
        border: 1px solid white;
        font-size: 16px;
    }

    button.suma {
        background-color: green;
        color: white;
    }

    button.resta {
        background-color: red;
        color: white;
    }

    button.reinicio {
        background-color: darkslategrey;
        color: white;
    }    

    .title {
        width: 65%;
        padding: 2%;
        display: flex;
        gap: 5px;
        margin: 0 auto;
    }

    .title img {
        width: 30%;
    }

    .title .text {
        width: 66%;
        padding: 2%;
        text-align: left;
    }

    .title h1, .title h3 {
        margin: 0 0 4%;
        text-align: center;
    }

    .title h1 {
        background-color: white;
        padding: 2%;
        border-radius: 50px;
    }

    .falta, .igual, .mas, .cero {
        background-color: white;
        padding: 1%;
        font-weight: bold;
    }

    .falta {
        color: red
    }

    .igual {
        color: green;
    }

    .mas {
        color: blue;
    }

    .cero {
        color: darkslategray;
    }
</style>