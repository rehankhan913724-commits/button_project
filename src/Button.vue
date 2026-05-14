<template>
    <button :title="message">
        Button
    </button>
</template>

<script setup>
    import { ref } from "vue";
    const message = ref("Click the button")
</script>