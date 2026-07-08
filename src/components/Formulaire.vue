<template>
    <div>
        <form>
            <input type="text" placeholder="Nom" v-model="nom" /> <br />
            <input type="email" placeholder="Email" v-model="email" /> <br />
            <input type="password" placeholder="Password" v-model="password" /> <br />
            <input type="password" placeholder="Confirm Password" v-model="confirmPassword" /> <br />
            <button type="submit" @click="submitForm">S'inscrire</button>
        </form>
    </div>
</template>

<script setup>
import { ref } from 'vue';

var nom = ref('');
var email = ref('');
var password = ref('');
var confirmPassword = ref('');

function submitForm(event) {
    event.preventDefault();
    if (password.value !== confirmPassword.value) {
        alert("Passwords do not match!");
        return;
    }
    console.log("Nom:", nom.value);
    console.log("Email:", email.value);
    console.log("Password:", password.value);
}

</script>

<style scoped></style>