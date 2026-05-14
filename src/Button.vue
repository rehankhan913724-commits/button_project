<template>
    <button :title="message" class=btn>
        Button
    </button>
</template>

<script setup>
    import { ref } from "vue";

    const message = ref("Click the button")
</script>
