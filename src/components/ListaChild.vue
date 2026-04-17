<script setup>
defineProps(['id', 'desc', 'status'])
defineEmits(['Editar', 'Excluir'])
import ButtonChild from './ButtonChild.vue';

</script>

<template>
    <li>
        {{ desc }} - {{ status }} 
        <ButtonChild @clique="$emit('Editar', id)">
            Editar
        </ButtonChild>
        <ButtonChild @clique="$emit('Excluir', id)">
            Excluir
        </ButtonChild>

    </li>
</template>

<style scoped>

</style>